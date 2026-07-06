# Workflow System Architecture

이 문서는 워크플로 엔진의 내부 아키텍처 — 정의가 어떻게 파싱되고, 단계가 어떻게
디스패치되며, 상태가 어떻게 유지되고, 카탈로그가 어떻게 해석되는지 — 를 설명합니다.

사용법에 대해서는 [README.md](README.md)를 참고하십시오.

## 실행 모델 (Execution Model)

`specify workflow run`이 호출되면, 엔진은 YAML 정의를 로드하고, 입력을 해석한 뒤,
스텝 레지스트리를 통해 단계를 순차적으로 디스패치합니다.

```mermaid
flowchart TD
    A["specify workflow run my-workflow"] --> B["WorkflowEngine.load_workflow()"]
    B --> C["WorkflowDefinition.from_yaml()"]
    C --> D["_resolve_inputs()"]
    D --> E["validate_workflow()"]
    E --> F["RunState.create()"]
    F --> G["_execute_steps()"]
    G --> H{Step type?}
    H -- command --> I["CommandStep.execute()"]
    H -- shell --> J["ShellStep.execute()"]
    H -- gate --> K["GateStep.execute()"]
    H -- "if" --> L["IfThenStep.execute()"]
    H -- switch --> M["SwitchStep.execute()"]
    H -- "while/do-while" --> N["Loop steps"]
    H -- "fan-out/fan-in" --> O["Fan-out/fan-in"]

    I --> P{Result status?}
    J --> P
    K --> P
    L --> P
    M --> P
    N --> P
    O --> P
    P -- COMPLETED --> Q{Has next_steps?}
    P -- PAUSED --> R["Save state → exit"]
    P -- FAILED --> S["Log error → exit"]
    Q -- Yes --> G
    Q -- No --> T{More steps?}
    T -- Yes --> G
    T -- No --> U["Status = COMPLETED"]

    style R fill:#ff9800,color:#fff
    style S fill:#f44336,color:#fff
    style U fill:#4caf50,color:#fff
```

### 순차 실행 (Sequential Execution)

단계는 순차적으로 실행됩니다. 각 단계는 해석된 입력, 누적된 단계 결과, 워크플로
수준의 기본값을 담은 `StepContext`를 전달받습니다. 실행 후, 단계의 출력은
`context.steps[step_id]`에 저장되며, `{{ steps.specify.output.file }}`과 같은
표현식을 통해 이후 단계에서 사용할 수 있게 됩니다.

### 중첩 단계 (제어 흐름)

`if`, `switch`, `while`, `do-while`과 같은 단계는 `next_steps` — 엔진이
`_execute_steps()`를 통해 재귀적으로 실행하는 인라인 단계 정의 — 를 반환합니다.
중첩된 단계는 동일한 `StepContext`와 `RunState`를 공유하므로, 그 출력은 이후의
최상위 단계에서도 볼 수 있습니다.

### 상태 유지와 재개 (State Persistence and Resume)

엔진은 각 단계 이후 `RunState`를 디스크에 저장하여, 중단된 정확한 지점에서
재개할 수 있게 합니다.

```mermaid
flowchart LR
    A["CREATED"] --> B["RUNNING"]
    B --> C["COMPLETED"]
    B --> D["PAUSED"]
    B --> E["FAILED"]
    B --> F["ABORTED"]
    D -- "resume()" --> B
    E -- "resume()" --> B
```

`gate` 단계가 실행을 일시 중지하면, 엔진은 `current_step_index`와 누적된 모든
`step_results`를 유지합니다. `specify workflow resume <run_id>`가 호출되면,
엔진은 컨텍스트를 복원하고 일시 중지된 단계부터 계속합니다.

> **참고:** 재개 추적은 최상위 단계 인덱스에서만 이루어집니다. 중첩된
> 단계(`if`/`switch`/`while` 내부)가 일시 중지되면, 재개는 부모 제어 흐름 단계와
> 그 중첩 본문을 다시 실행합니다. 정확한 재개를 위한 중첩 단계 경로 스택은
> 향후 계획된 개선 사항입니다.

## 단계 유형 (Step Types)

엔진에는 11개의 내장 단계 유형이 있으며, 각각 `src/specify_cli/workflows/steps/`
아래에 자체 서브패키지로 구성되어 있습니다.

| Type Key | Class | 목적 | `next_steps` 반환 여부 |
|----------|-------|---------|-----------------------|
| `command` | `CommandStep` | 통합 CLI를 통해 설치된 Spec Kit 명령어를 호출합니다 | No |
| `prompt` | `PromptStep` | 통합 CLI로 임의의 인라인 프롬프트를 전송합니다 | No |
| `shell` | `ShellStep` | 셸 명령어를 실행하고 출력을 캡처합니다 | No |
| `init` | `InitStep` | 프로젝트를 부트스트랩합니다(`specify init`과 동등) | No |
| `gate` | `GateStep` | 대화형 사람 검토/승인 | No (CI에서는 일시 중지) |
| `if` | `IfThenStep` | 조건 분기(then/else) | Yes |
| `switch` | `SwitchStep` | 표현식에 따른 다중 분기 디스패치 | Yes |
| `while` | `WhileStep` | 조건이 참인 동안 반복 | Yes (참일 때) |
| `do-while` | `DoWhileStep` | 반복하되, 본문을 최소 한 번은 항상 실행 | Yes (항상) |
| `fan-out` | `FanOutStep` | 컬렉션의 각 항목에 대해 디스패치 | No (엔진이 확장) |
| `fan-in` | `FanInStep` | fan-out의 결과를 집계 | No |

## 스텝 레지스트리 (Step Registry)

모든 단계 유형은 `src/specify_cli/workflows/__init__.py`의
`_register_builtin_steps()`를 통해 `STEP_REGISTRY`에 등록됩니다. 이 레지스트리는
`type_key` 문자열을 단계 인스턴스로 매핑합니다.

```python
STEP_REGISTRY: dict[str, StepBase]  # e.g., {"command": CommandStep(), "gate": GateStep(), ...}
```

등록은 명시적입니다 — 각 단계 클래스는 임포트되고 인스턴스화됩니다. 새로운 단계
유형도 동일한 패턴을 따릅니다: `StepBase`를 서브클래싱하고, `type_key`를 설정하며,
`execute()`를 구현하고 선택적으로 `validate()`를 구현합니다.

## 표현식 엔진 (Expression Engine)

워크플로 정의는 동적 값을 위해 Jinja2와 유사한 `{{ expression }}` 문법을 사용합니다.
`src/specify_cli/workflows/expressions.py`의 표현식 엔진은 다음을 지원합니다.

| Feature | Syntax | Example |
|---------|--------|---------|
| 변수 접근 | `{{ inputs.name }}` | 컨텍스트 내 점 경로 탐색 |
| 단계 출력 | `{{ steps.plan.output.file }}` | 이전 단계 결과 접근 |
| 비교 | `==`, `!=`, `>`, `<`, `>=`, `<=` | `{{ count > 5 }}` |
| 불리언 로직 | `and`, `or`, `not` | `{{ items and status == 'ok' }}` |
| 멤버십 | `in`, `not in` | `{{ 'error' not in status }}` |
| 리터럴 | 문자열, 숫자, 불리언, 리스트 | `{{ true }}`, `{{ [1, 2] }}` |
| 필터: `default` | `{{ val \| default('fallback') }}` | None/빈 값에 대한 대체값 |
| 필터: `join` | `{{ list \| join(', ') }}` | 리스트 요소 결합 |
| 필터: `contains` | `{{ text \| contains('sub') }}` | 부분 문자열/멤버십 검사 |
| 필터: `map` | `{{ list \| map('attr') }}` | 각 항목에서 속성을 추출 |
| 필터: `from_json` | `{{ steps.emit.output.stdout \| from_json }}` | JSON 문자열을 타입이 지정된 값으로 파싱합니다(유효하지 않은 JSON이면 예외 발생) |

**단일 표현식**(`{{ expr }}`만 있는 경우)은 타입이 지정된 값을 반환합니다.
**혼합 템플릿**(`"text {{ expr }} more"`)은 보간된 문자열을 반환합니다.

### 네임스페이스 (Namespace)

표현식 평가기는 `StepContext`로부터 네임스페이스를 구성합니다.

| Key | Source | 사용 가능 시점 |
|-----|--------|----------------|
| `inputs` | 해석된 워크플로 입력 | 항상 |
| `steps` | 누적된 단계 결과 | 첫 단계 이후 |
| `item` | 현재 반복 항목 | fan-out 내부 |
| `fan_in` | 집계된 결과 | fan-in 내부 |

## 입력 해석 (Input Resolution)

워크플로가 실행되면, `_resolve_inputs()`는 제공된 값을 `inputs:` 스키마에 따라
검증하고 강제 변환합니다.

| 선언된 타입 | 강제 변환 | Example |
|---------------|----------|---------|
| `string` | 없음(그대로 통과) | `"my-feature"` |
| `number` | `float()` → 정수이면 `int()` | `"42"` → `42` |
| `boolean` | `"true"/"1"/"yes"` → `True` | `"false"` → `False` |
| `enum` | 허용된 값에 대해 검증 | `["full", "backend-only"]` |

필수 입력이 누락되면 `ValueError`가 발생합니다. `default` 값이 있는 입력은
제공되지 않은 경우 기본값을 사용합니다.

## 카탈로그 시스템 (Catalog System)

```mermaid
flowchart TD
    A["specify workflow search"] --> B["WorkflowCatalog.get_active_catalogs()"]
    B --> C{SPECKIT_WORKFLOW_CATALOG_URL set?}
    C -- Yes --> D["Single custom catalog"]
    C -- No --> E{.specify/workflow-catalogs.yml exists?}
    E -- Yes --> F["Project-level catalog stack"]
    E -- No --> G{"~/.specify/workflow-catalogs.yml exists?"}
    G -- Yes --> H["User-level catalog stack"]
    G -- No --> I["Built-in defaults"]
    I --> J["default (install allowed)"]
    I --> K["community (discovery only)"]

    style D fill:#ff9800,color:#fff
    style F fill:#2196f3,color:#fff
    style H fill:#2196f3,color:#fff
    style J fill:#4caf50,color:#fff
    style K fill:#9e9e9e,color:#fff
```

카탈로그는 1시간 캐시(URL별로 SHA256 해시된 캐시 파일, `.specify/workflows/.cache/`
에 저장)로 가져옵니다. 각 카탈로그 항목에는 (병합 순서를 위한) `priority`와
`install_allowed` 플래그가 있습니다.

`specify workflow add <id>`가 카탈로그로부터 설치할 때, 카탈로그 항목의 `url`
필드로부터 워크플로 YAML을 `.specify/workflows/<id>/workflow.yml`로 다운로드합니다.

## 상태 및 설정 위치 (State and Configuration Locations)

| Component | Location | Format | Purpose |
|-----------|----------|--------|---------|
| 워크플로 정의 | `.specify/workflows/{id}/workflow.yml` | YAML | 설치된 워크플로 정의 |
| 워크플로 레지스트리 | `.specify/workflows/workflow-registry.json` | JSON | 설치된 워크플로 메타데이터 |
| 실행 상태 | `.specify/workflows/runs/{run_id}/state.json` | JSON | 유지되는 실행 상태 |
| 실행 입력 | `.specify/workflows/runs/{run_id}/inputs.json` | JSON | 해석된 입력 값 |
| 실행 로그 | `.specify/workflows/runs/{run_id}/log.jsonl` | JSONL | 추가 전용 이벤트 로그 |
| 카탈로그 캐시 | `.specify/workflows/.cache/*.json` | JSON | 캐시된 카탈로그 항목(1시간 TTL) |
| 프로젝트 카탈로그 | `.specify/workflow-catalogs.yml` | YAML | 프로젝트 수준 카탈로그 소스 |
| 사용자 카탈로그 | `~/.specify/workflow-catalogs.yml` | YAML | 사용자 수준 카탈로그 소스 |

## 모듈 구조 (Module Structure)

```
src/specify_cli/
├── workflows/
│   ├── __init__.py          # STEP_REGISTRY + _register_builtin_steps()
│   ├── base.py              # StepBase, StepContext, StepResult, StepStatus, RunStatus
│   ├── catalog.py           # WorkflowCatalog, WorkflowCatalogEntry, WorkflowRegistry
│   ├── engine.py            # WorkflowDefinition, WorkflowEngine, RunState, validate_workflow()
│   ├── expressions.py       # evaluate_expression(), evaluate_condition(), filters
│   └── steps/
│       ├── command/         # Dispatch command to AI integration
│       ├── shell/           # Run shell command
│       ├── init/            # Bootstrap a project (specify init)
│       ├── gate/            # Human review checkpoint
│       ├── if_then/         # Conditional branching
│       ├── prompt/          # Arbitrary inline prompts
│       ├── switch/          # Multi-branch dispatch
│       ├── while_loop/      # While loop
│       ├── do_while/        # Do-while loop
│       ├── fan_out/         # Sequential per-item dispatch
│       └── fan_in/          # Result aggregation
└── __init__.py              # CLI commands: specify workflow run/resume/status/
                             #   list/add/remove/search/info,
                             #   specify workflow catalog list/add/remove
```
