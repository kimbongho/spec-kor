# 워크플로(Workflows)

워크플로는 여러 단계로 이루어진 Spec-Driven Development 프로세스를
자동화합니다. 명령, 프롬프트, 셸 스텝, 사람의 확인 체크포인트를 반복
가능한 시퀀스로 연결합니다. 조건부 로직, 반복, 팬아웃/팬인을 지원하며,
중단된 정확한 지점에서 일시정지하고 다시 시작할 수 있습니다.

## 워크플로 실행하기

```bash
specify workflow run <source>
```

| 옵션              | 설명                                              |
| ------------------- | -------------------------------------------------------- |
| `-i` / `--input`    | 입력 값을 `key=value` 형태로 전달(반복 가능)            |
| `--json`            | 실행 결과를 단일 JSON 객체로 출력             |

카탈로그 ID, URL, 또는 로컬 파일 경로로부터 워크플로를 실행합니다.
워크플로가 선언한 입력은 `--input`을 통해 제공하거나 대화형으로 물어봅니다.

예시:

```bash
specify workflow run speckit -i spec="Build a kanban board with drag-and-drop task management" -i scope=full
```

`--json`을 사용하면, 형식화된 텍스트 대신 기계 판독 가능한 단일 객체가
출력됩니다(플래그를 생략하면 기본 출력은 변경되지 않습니다).

```bash
specify workflow run my-pipeline.yml --json
```

```json
{
  "run_id": "662bf791",
  "workflow_id": "build-and-review",
  "status": "paused",
  "current_step_id": "review",
  "current_step_index": 0
}
```

`workflow_id`는 파일 이름이 아니라 YAML 안에 선언된 `workflow.id`입니다.
이 객체는 정확히 표시된 그대로 출력됩니다. 두 칸 들여쓰기로 예쁘게 출력
(pretty-print)되며, Rich 마크업 없이 일반 stdout으로 나가므로 항상 파싱이
가능합니다. `--json`으로 워크플로가 실행되는 동안, 스텝이 출력할 진행
상황(예: 게이트 프롬프트나 프롬프트 스텝의 CLI 서브프로세스 출력)은
stderr로 리다이렉트되므로, stdout에는 JSON 객체만 담깁니다. 객체는
stdout에서 읽고, stderr는 터미널에 그대로 연결해두거나 별도로 캡처하십시오.

> **참고:** 대부분의 워크플로 명령은 이미 `specify init`으로 초기화된
> 프로젝트가 필요합니다. 예외는 `specify workflow run <local-file.{yml,yaml}>`이며,
> 이는 프로젝트 밖에서도 실행할 수 있습니다. 이 경우 실행 상태는 현재
> 디렉터리의 `.specify/workflows/runs/<run_id>/` 아래에 저장됩니다.

## 워크플로 재개하기

```bash
specify workflow resume <run_id>
```

| 옵션              | 설명                                              |
| ------------------- | -------------------------------------------------------- |
| `-i` / `--input`    | 업데이트된 입력 값을 `key=value` 형태로(반복 가능)         |
| `--json`            | 재개 결과를 단일 JSON 객체로 출력          |

일시정지되었거나 실패한 워크플로 실행을 멈춘 정확한 스텝부터 재개합니다.
게이트 스텝에 응답하거나 실패를 유발한 문제를 해결한 후에 유용합니다.

제공된 `--input` 값은 실행에 저장된 입력 값 위에 병합되고 워크플로의
입력 타입에 대해 다시 검증된 다음, 막혀 있던 스텝이 업데이트된 값으로
다시 실행됩니다. 이를 통해 일시정지된 이후에야 알게 된 정보로 실행을
계속하거나, 실패 이후 수정된 값으로 계속할 수 있습니다.

```bash
specify workflow resume <run_id> --input cmd="exit 0"
```

## 워크플로 상태

```bash
specify workflow status [<run_id>]
```

| 옵션              | 설명                                              |
| ------------------- | -------------------------------------------------------- |
| `--json`            | 실행 상태(또는 실행 목록)를 JSON 객체로 출력      |

특정 실행의 상태를 표시하거나, ID가 주어지지 않으면 모든 실행을
나열합니다. 실행 상태: `created`, `running`, `completed`, `paused`,
`failed`, `aborted`.

## 설치된 워크플로 목록 보기

```bash
specify workflow list
```

현재 프로젝트에 설치된 워크플로를 나열합니다.

## 워크플로 설치하기

```bash
specify workflow add <source>
```

카탈로그, URL(HTTPS 필요), 또는 로컬 파일 경로로부터 워크플로를
설치합니다.

## 워크플로 제거하기

```bash
specify workflow remove <workflow_id>
```

프로젝트에서 설치된 워크플로를 제거합니다.

## 사용 가능한 워크플로 검색하기

```bash
specify workflow search [query]
```

| 옵션  | 설명     |
| ------- | --------------- |
| `--tag` | 태그로 필터링   |

활성 카탈로그 전체에서 쿼리와 일치하는 워크플로를 검색합니다.

## 워크플로 정보

```bash
specify workflow info <workflow_id>
```

스텝, 입력, 요구사항을 포함하여 워크플로에 대한 상세 정보를 표시합니다.

## 카탈로그 관리

워크플로 카탈로그는 `search`와 `add`가 워크플로를 찾는 위치를
제어합니다. 카탈로그는 우선순위 순서로 확인됩니다.

### 카탈로그 목록 보기

```bash
specify workflow catalog list
```

모든 활성 카탈로그 소스를 표시합니다.

### 카탈로그 추가하기

```bash
specify workflow catalog add <url>
```

| 옵션          | 설명                      |
| --------------- | -------------------------------- |
| `--name <name>` | 카탈로그의 선택적 이름    |

프로젝트의 `.specify/workflow-catalogs.yml`에 사용자 지정 카탈로그
URL을 추가합니다.

### 카탈로그 제거하기

```bash
specify workflow catalog remove <index>
```

카탈로그 목록에서의 인덱스로 카탈로그를 제거합니다.

### 카탈로그 해석 순서

카탈로그는 다음 순서로 해석됩니다(먼저 일치하는 것이 우선).

1. **환경 변수** — `SPECKIT_WORKFLOW_CATALOG_URL`이 모든 카탈로그를 재정의
2. **프로젝트 구성** — `.specify/workflow-catalogs.yml`
3. **사용자 구성** — `~/.specify/workflow-catalogs.yml`
4. **내장 기본값** — 공식 카탈로그 + 커뮤니티 카탈로그

## 워크플로 정의

워크플로는 YAML 파일로 정의됩니다. 다음은 Spec Kit에 포함된 내장
**Full SDD Cycle** 워크플로입니다.

```yaml
schema_version: "1.0"
workflow:
  id: "speckit"
  name: "Full SDD Cycle"
  version: "1.0.0"
  author: "GitHub"
  description: "Runs specify → plan → tasks → implement with review gates"

requires:
  speckit_version: ">=0.7.2"
  integrations:
    any: ["copilot", "claude", "gemini"]

inputs:
  spec:
    type: string
    required: true
    prompt: "Describe what you want to build"
  integration:
    type: string
    default: "copilot"
    prompt: "Integration to use (e.g. claude, copilot, gemini)"
  scope:
    type: string
    default: "full"
    enum: ["full", "backend-only", "frontend-only"]

steps:
  - id: specify
    command: speckit.specify
    integration: "{{ inputs.integration }}"
    input:
      args: "{{ inputs.spec }}"

  - id: review-spec
    type: gate
    message: "Review the generated spec before planning."
    options: [approve, reject]
    on_reject: abort

  - id: plan
    command: speckit.plan
    integration: "{{ inputs.integration }}"
    input:
      args: "{{ inputs.spec }}"

  - id: review-plan
    type: gate
    message: "Review the plan before generating tasks."
    options: [approve, reject]
    on_reject: abort

  - id: tasks
    command: speckit.tasks
    integration: "{{ inputs.integration }}"
    input:
      args: "{{ inputs.spec }}"

  - id: implement
    command: speckit.implement
    integration: "{{ inputs.integration }}"
    input:
      args: "{{ inputs.spec }}"
```

이는 다음과 같은 실행 흐름을 만듭니다.

```mermaid
flowchart TB
    A["specify<br/>(command)"] --> B{"review-spec<br/>(gate)"}
    B -- approve --> C["plan<br/>(command)"]
    B -- reject --> X1["⏹ Abort"]
    C --> D{"review-plan<br/>(gate)"}
    D -- approve --> E["tasks<br/>(command)"]
    D -- reject --> X2["⏹ Abort"]
    E --> F["implement<br/>(command)"]

    style A fill:#49a,color:#fff
    style B fill:#a94,color:#fff
    style C fill:#49a,color:#fff
    style D fill:#a94,color:#fff
    style E fill:#49a,color:#fff
    style F fill:#49a,color:#fff
    style X1 fill:#999,color:#fff
    style X2 fill:#999,color:#fff
```

다음으로 실행하십시오.

```bash
specify workflow run speckit -i spec="Build a kanban board with drag-and-drop task management"
```

## 스텝 유형

| 유형         | 목적                                          |
| ------------ | ------------------------------------------------ |
| `command`    | Spec Kit 명령 호출(예: `speckit.plan`) |
| `prompt`     | AI 코딩 에이전트에 임의의 프롬프트 전송  |
| `shell`      | 셸 명령 실행 및 출력 캡처       |
| `init`       | 프로젝트 부트스트랩(`specify init`과 유사)        |
| `gate`       | 계속하기 전에 사람의 승인을 위해 일시정지       |
| `if`         | 조건부 분기(then/else)                |
| `switch`     | 표현식에 대한 다중 분기 디스패치                   |
| `while`      | 조건이 참인 동안 반복                   |
| `do-while`   | 최소 한 번 실행한 후 조건에 따라 반복    |
| `fan-out`    | 목록의 각 항목에 대해 스텝 디스패치         |
| `fan-in`     | fan-out 스텝의 결과 집계           |

> **보안 참고:** `shell` 스텝은 **여러분의** 권한으로 로컬 명령을
> 실행합니다. 기능(capability) 샌드박스는 없습니다. `requires`는 (spec-kit
> 버전, 통합 등) 권고적인 사전 조건 블록일 뿐 런타임 게이트가 아니므로,
> 스텝이 할 수 있는 일을 제한하지 **않습니다.** 특히 `requires.permissions`
> 기능 게이트는 존재하지 않습니다. 이는 검증 과정에서 거부되는데, 정확히
> 그것이 존재하지 않는 샌드박스를 암시하기 때문입니다. 실행하기 전에
> 카탈로그나 다운로드한 워크플로를 검토하고, 민감하거나 파괴적인 셸
> 명령 전에 명시적인 승인을 요구하려면 `gate` 스텝을 사용하십시오.

## 표현식

스텝은 `{{ expression }}` 구문을 사용해 입력과 이전 스텝의 출력을 참조할
수 있습니다.

| 네임스페이스                      | 설명                          |
| ------------------------------ | ------------------------------------ |
| `inputs.spec`                  | 워크플로 입력 값                |
| `steps.specify.output.file`    | 이전 스텝의 출력          |
| `item`                         | fan-out 반복에서의 현재 항목  |

사용 가능한 필터: `default`, `join`, `contains`, `map`, `from_json`.

예시:

```yaml
condition: "{{ steps.test.output.exit_code == 0 }}"
args: "{{ inputs.spec }}"
message: "{{ status | default('pending') }}"
```

## 입력 유형

| 유형      | 강제 변환(Coercion)                                          |
| --------- | ------------------------------------------------- |
| `string`  | 그대로 전달                                      |
| `number`  | `"42"` → `42`, `"3.14"` → `3.14`                 |
| `boolean` | `"true"` / `"1"` / `"yes"` → `True`              |

## 상태와 재개

각 워크플로 실행은 `.specify/workflows/runs/<run_id>/`에 상태를
저장합니다.

- `state.json` — 현재 실행 상태와 스텝 진행 상황
- `inputs.json` — 해석된 입력 값
- `log.jsonl` — 스텝별 실행 로그

이를 통해 `specify workflow resume`은 실행이 일시정지된(예: 게이트에서)
또는 실패한 정확한 스텝부터 계속할 수 있습니다.

## FAQ

### 워크플로가 게이트 스텝에 도달하면 어떻게 되나요?

워크플로는 일시정지하고 사람의 입력을 기다립니다. 검토 후 계속하려면
`specify workflow resume <run_id>`를 실행하십시오.

### 같은 워크플로를 여러 번 실행할 수 있나요?

가능합니다. 각 실행은 고유한 ID와 자체 상태 디렉터리를 가집니다.
`specify workflow status`를 사용해 모든 실행을 확인하십시오.

### 워크플로는 누가 유지 관리하나요?

대부분의 워크플로는 각 작성자가 독립적으로 만들고 유지 관리합니다.
Spec Kit 관리자는 워크플로 코드를 검토, 감사, 보증, 또는 지원하지
않습니다. 설치하기 전에 워크플로의 소스를 검토하고, 사용은 각자의
판단에 맡깁니다.
