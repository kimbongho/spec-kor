# Workflows

Workflows는 YAML로 정의된, 재개 가능한 다단계 자동화 파이프라인입니다. 이는
통합(integration) 전반에 걸쳐 Spec Kit 명령어를 오케스트레이션하고, 제어 흐름을
평가하며, 사람의 검토를 위한 게이트에서 일시 중지합니다 — 수동으로 단계별 호출을
하지 않고도 엔드투엔드 Spec-Driven Development 사이클을 가능하게 합니다.

## 동작 방식

워크플로 정의는 일련의 단계를 선언합니다. 엔진은 이를 순서대로 실행하며, AI
통합에 명령어를 디스패치하고, 셸 명령어를 실행하며, 분기를 위한 조건을 평가하고,
사람의 검토를 위해 게이트에서 일시 중지합니다. 상태는 각 단계 이후 유지되므로,
중단 후에도 워크플로를 재개할 수 있습니다.

```yaml
steps:
  - id: specify
    command: speckit.specify
    input:
      args: "{{ inputs.spec }}"

  - id: review
    type: gate
    message: "Review the spec before planning."
    options: [approve, reject]
    on_reject: abort

  - id: plan
    command: speckit.plan
```

자세한 아키텍처와 내부 구조는 [ARCHITECTURE.md](ARCHITECTURE.md)를 참고하십시오.

## 빠른 시작

```bash
# Search available workflows
specify workflow search

# Install the built-in SDD workflow
specify workflow add speckit

# Or run directly from a local YAML file
specify workflow run ./workflow.yml --input spec="Build a user authentication system with OAuth support"

# Run an installed workflow with inputs
specify workflow run speckit --input spec="Build a user authentication system with OAuth support"

# Check run status
specify workflow status

# Resume after a gate pause
specify workflow resume <run_id>

# Get detailed workflow info
specify workflow info speckit

# Remove a workflow
specify workflow remove speckit
```

## 워크플로 실행하기

### 설치된 워크플로로부터

```bash
specify workflow add speckit
specify workflow run speckit --input spec="Build a user authentication system with OAuth support"
```

### 로컬 YAML 파일로부터

```bash
specify workflow run ./my-workflow.yml --input spec="Build a user authentication system with OAuth support"
```

### 다중 입력

```bash
specify workflow run speckit \
  --input spec="Build a user authentication system with OAuth support" \
  --input scope="backend-only"
```

## 단계 유형

Workflows는 11개의 내장 단계 유형을 지원합니다.

### Command Steps (기본값)

이름으로 설치된 Spec Kit 명령어를 통합 CLI를 통해 호출합니다.

```yaml
- id: specify
  command: speckit.specify
  input:
    args: "{{ inputs.spec }}"
  integration: claude        # Optional: override workflow default
  model: "claude-sonnet-4-20250514"   # Optional: override model
```

### Prompt Steps

명령어 파일 없이 통합 CLI에 임의의 인라인 프롬프트를 전송합니다.

```yaml
- id: security-review
  type: prompt
  prompt: "Review {{ inputs.file }} for security vulnerabilities"
  integration: claude
```

### Shell Steps

셸 명령어를 실행하고 출력을 캡처합니다.

```yaml
- id: run-tests
  type: shell
  run: "cd {{ inputs.project_dir }} && npm test"
```

### Init Steps

`specify init`과 동일한 방식으로 프로젝트를 부트스트랩합니다 — 템플릿, 스크립트,
공유 인프라, 선택한 코딩 에이전트 통합을 스캐폴딩합니다. 비대화형으로 실행되며
(기본값은 `--ignore-agent-tools`), 단계 설정이나 워크플로 기본값으로부터 통합을
해석합니다.

```yaml
- id: bootstrap
  type: init
  here: true                 # or: project: my-project
  integration: copilot       # Optional: defaults to workflow integration
  integration_options: "--skills"  # Optional: extra options for the integration
  script: sh                 # Optional: sh or ps
  force: true                # Optional: required when target directory already exists
  preset: healthcare-compliance   # Optional preset ID
```

### Gate Steps

사람의 검토를 위해 일시 중지합니다. `specify workflow resume`가 호출되면
워크플로가 재개됩니다.

```yaml
- id: review-spec
  type: gate
  message: "Review the generated spec before planning."
  options: [approve, edit, reject]
  on_reject: abort
```

### If/Then/Else Steps

표현식을 기반으로 한 조건 분기입니다.

```yaml
- id: check-scope
  type: if
  condition: "{{ inputs.scope == 'full' }}"
  then:
    - id: full-plan
      command: speckit.plan
  else:
    - id: quick-plan
      command: speckit.plan
      options:
        quick: true
```

### Switch Steps

표현식 값에 따른 다중 분기 디스패치입니다.

```yaml
- id: route
  type: switch
  expression: "{{ steps.review.output.choice }}"
  cases:
    approve:
      - id: plan
        command: speckit.plan
    reject:
      - id: log
        type: shell
        run: "echo 'Rejected'"
  default:
    - id: fallback
      type: gate
      message: "Unexpected choice"
```

### While Loop Steps

조건이 참인 동안 단계를 반복합니다.

```yaml
- id: retry
  type: while
  condition: "{{ steps.run-tests.output.exit_code != 0 }}"
  max_iterations: 5
  steps:
    - id: fix
      command: speckit.implement
```

### Do-While Loop Steps

단계를 최소 한 번 실행한 후, 조건이 유지되는 동안 반복합니다.

```yaml
- id: refine
  type: do-while
  condition: "{{ steps.review.output.choice == 'edit' }}"
  max_iterations: 3
  steps:
    - id: revise
      command: speckit.specify
```

### Fan-Out Steps

컬렉션의 각 항목에 대해 단계 템플릿을 디스패치합니다(순차적).

```yaml
- id: parallel-impl
  type: fan-out
  items: "{{ steps.tasks.output.task_list }}"
  max_concurrency: 3
  step:
    id: impl
    command: speckit.implement
```

### Fan-In Steps

fan-out 단계들의 결과를 집계합니다.

```yaml
- id: collect
  type: fan-in
  wait_for: [parallel-impl]
  output: {}
```

## 오류 처리 (Error Handling)

기본적으로, 런타임에 `StepResult(status=StepStatus.FAILED, ...)`를 반환하는
모든 단계는 전체 실행을 중단시킵니다 — 가장 흔한 경우는 `shell` 또는 `command`
단계가 0이 아닌 값으로 종료되는 것입니다. 단계에 `continue_on_error: true`를
설정하면, 결과를 기록하고 중단하는 대신 다음 형제 단계로 진행합니다. 실패가
0이 아닌 종료 코드였던 경우, 해당 종료 코드는 `steps.<id>.output.exit_code`에
계속 남아 있으므로 이후의 `if`나 `switch`가 이를 기준으로 분기하거나(또는
`gate`가 `message`에서 `{{ }}` 보간을 통해 이를 오퍼레이터에게 표시할 수
있습니다).

```yaml
- id: heavy-thing
  type: command
  integration: claude
  command: speckit.heavy-thing
  continue_on_error: true

- id: check-result
  type: if
  condition: "{{ steps.heavy-thing.output.exit_code != 0 }}"
  then:
    - id: review
      type: gate
      message: "Step failed (exit {{ steps.heavy-thing.output.exit_code }}). Approve to run the recovery path, or reject to leave the failure recorded and move on."
      on_reject: skip
    - id: recover
      type: if
      condition: "{{ steps.review.output.choice == 'approve' }}"
      then:
        - id: rerun
          command: speckit.recovery
  else:
    - id: next-thing
      command: speckit.next-thing
```

위 예시에 대해 알아둘 만한 몇 가지 사항:

- 두 게이트 옵션(`approve`, `reject`) 모두 `StepStatus.COMPLETED`를 반환합니다;
  `on_reject: skip`은 reject 시 엔진이 중단할지 여부만 제어할 뿐(`skip`에서는
  중단하지 않음) — `then:` 목록에 있는 이후 형제 단계를 자동으로 건너뛰게 하지는
  **않습니다**. 다운스트림 분기는 워크플로 작성자의 책임입니다: 위의 `recover`
  단계처럼, 후속 `if`, `switch`, 또는 표현식에서
  `{{ steps.<gate-id>.output.choice }}`를 읽으십시오.
- `on_reject`에는 세 가지 값이 있습니다: `abort`(기본값 — reject 시
  `StepStatus.FAILED`가 되며 `output.aborted = True`, 실행을 중단), `skip`(reject
  시 `StepStatus.COMPLETED`가 되며 작성자가 위와 같이 분기를 처리), `retry`(reject
  시 `StepStatus.PAUSED`가 되어 다음 `specify workflow resume`이 게이트를 다시
  실행).
- 게이트는 실패한 단계를 자동으로 재실행하지 않습니다. 재시도 경로를 표현하려면,
  커스텀 게이트 옵션을 정의하고 그 선택값에 따라 다운스트림에서 분기하거나,
  실패하는 단계를 직접 만든 루프로 감싸야 합니다.

**참고 사항:**

- 이 필드는 리터럴 불리언(`true` / `false`)이어야 합니다; `"true"`와 같이
  강제 변환된 문자열은 검증 시점에 거부됩니다.
- **범위: 반환된 실패에만 적용됩니다.** 이 플래그는 `status=StepStatus.FAILED`인
  단계 결과에 적용됩니다. 단계의 `execute()` 메서드에서 발생한 처리되지 않은
  예외는 한 단계 위의 `WorkflowEngine.execute()`에서 포착되어 `workflow_failed`로
  기록되며, `continue_on_error`와 무관하게 실행을 중단시킵니다. 단계 작성자가
  이 플래그로 예외적인 경로를 포괄하고자 한다면, 단계가 내부적으로 예외를
  포착하여 실패를 `output`(예: `exit_code`, `stderr`, 또는 커스텀 필드)에
  인코딩한 `StepResult(status=StepStatus.FAILED, ...)`를 반환해야 합니다.
- 게이트 중단(오퍼레이터가 선택한 `on_reject: abort`)은 항상 실행을 중단시킵니다
  — `continue_on_error`는 이를 무시하지 않습니다. 이 플래그는 일시적/예상된
  단계 실패를 위한 것이며, 의도적인 오퍼레이터의 결정을 무시하기 위한 것이
  아닙니다.
- 구조적 검증은 사전에 실행됩니다: `specify workflow run`은 실행이 생성되기
  전에 유효하지 않은 워크플로 정의를 거부하므로, 검증 실패는 이 코드 경로에
  도달하지 않습니다.
- 이 플래그가 생략된 경우, 동작은 이 기능이 추가되기 이전과 바이트 단위로
  동일합니다.

## 표현식 (Expressions)

워크플로 정의는 동적 값을 위해 `{{ expression }}` 문법을 사용합니다.

```yaml
# Access inputs
args: "{{ inputs.spec }}"

# Access previous step outputs
args: "{{ steps.specify.output.file }}"

# Comparisons
condition: "{{ steps.run-tests.output.exit_code != 0 }}"

# Filters
message: "{{ status | default('pending') }}"
```

지원되는 필터: `default`, `join`, `contains`, `map`, `from_json`.

### 런타임 컨텍스트 (Runtime Context)

`{{ context.* }}`는 현재 실행에 대한 엔진 관리 런타임 메타데이터를 노출합니다.

| Variable | Description |
|----------|-------------|
| `context.run_id` | 현재 워크플로 실행 ID (Spec Kit이 `workflow run`의 마지막에
  `Run ID:`로 출력하는 값과 동일). 자동 생성된 실행은 `uuid4`로부터 생성된
  8자리 16진수이며; 오퍼레이터가 지정한 ID는 하이픈이나 언더스코어를 포함한
  임의의 영숫자 문자열일 수 있습니다. 실행 컨텍스트 밖에서는 빈 문자열입니다. |

```yaml
# Stamp telemetry events with the run id for cross-system join.
- id: emit-event
  type: shell
  run: 'echo "{\"run_id\":\"{{ context.run_id }}\",\"event\":\"started\"}" >> events.jsonl'

# Per-run scratch directory.
- id: prep-scratch
  type: shell
  run: 'mkdir -p /tmp/run-{{ context.run_id }}'

# Pass run id into a command for artifact metadata.
- id: tag-artifact
  command: speckit.specify
  input:
    args: "{{ context.run_id }}"
```

## 입력 타입 (Input Types)

워크플로 입력은 CLI 문자열 값으로부터 타입 검사 및 강제 변환됩니다.

```yaml
inputs:
  spec:
    type: string
    required: true
    prompt: "Describe what you want to build"
  task_count:
    type: number
    default: 5
  dry_run:
    type: boolean
    default: false
  scope:
    type: string
    default: "full"
    enum: ["full", "backend-only", "frontend-only"]
```

| Type | 허용 값 | Example |
|------|---------|---------|
| `string` | 임의의 문자열 | `"user-auth"` |
| `number` | 숫자 문자열 → int/float | `"42"` → `42` |
| `boolean` | `true`/`1`/`yes` → `True`, `false`/`0`/`no` → `False` | `"true"` → `True` |

## 상태와 재개 (State and Resume)

모든 워크플로 실행은 `.specify/workflows/runs/<run_id>/`에 상태를 유지합니다.

```bash
# List all runs with status
specify workflow status

# Check a specific run
specify workflow status <run_id>

# Resume a paused run (after approving a gate)
specify workflow resume <run_id>

# Resume a failed run (retries from the failed step)
specify workflow resume <run_id>
```

실행 상태: `created` → `running` → `completed` | `paused` | `failed` | `aborted`

## 카탈로그 관리

Workflows는 카탈로그를 통해 검색됩니다. 기본적으로 Spec Kit은 공식 카탈로그와
커뮤니티 카탈로그를 사용합니다.

> [!NOTE]
> 커뮤니티 워크플로는 각 저자가 독립적으로 제작하고 유지 관리합니다. GitHub와
> Spec Kit 관리자는 커뮤니티 카탈로그에 항목을 추가하는 pull request를 형식과
> 구조 측면에서 검토할 수 있지만, **워크플로 정의 자체를 검토, 감사, 보증, 또는
> 지원하지 않습니다**. 설치 전에 워크플로 소스를 검토하고 사용은 본인의 판단에
> 따라 진행하십시오.

```bash
# List active catalogs
specify workflow catalog list

# Add a custom catalog
specify workflow catalog add https://example.com/catalog.json --name my-org

# Remove a catalog
specify workflow catalog remove <index>
```

## 워크플로 만들기

1. 위의 스키마를 따르는 `workflow.yml`을 생성합니다
2. `specify workflow run ./workflow.yml --input key=value`로 로컬에서 테스트합니다
3. `specify workflow info ./workflow.yml`로 확인합니다
4. 카탈로그에 제출하려면 [PUBLISHING.md](PUBLISHING.md)를 참고하십시오

## 환경 변수

| Variable | Description |
|----------|-------------|
| `SPECKIT_WORKFLOW_CATALOG_URL` | 카탈로그 URL을 오버라이드합니다(모든 기본값을 대체) |

## 설정 파일

| File | Scope | Description |
|------|-------|-------------|
| `.specify/workflow-catalogs.yml` | Project | 이 프로젝트를 위한 커스텀 카탈로그 스택 |
| `~/.specify/workflow-catalogs.yml` | User | 모든 프로젝트를 위한 커스텀 카탈로그 스택 |

## 저장소 레이아웃 (Repository Layout)

```
workflows/
├── ARCHITECTURE.md                         # Internal architecture documentation
├── PUBLISHING.md                           # Guide for submitting workflows to the catalog
├── README.md                               # This file
├── catalog.json                            # Official workflow catalog
├── catalog.community.json                  # Community workflow catalog
└── speckit/                                # Built-in SDD cycle workflow
    └── workflow.yml
```
