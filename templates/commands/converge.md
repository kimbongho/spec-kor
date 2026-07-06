---
description: 현재 코드베이스를 기능의 spec, plan, tasks와 비교 평가하고, 남아있는 미구현 작업을 tasks.md에 새 태스크로 추가하여 implement가 이를 완료할 수 있도록 합니다.
scripts:
  sh: scripts/bash/check-prerequisites.sh --json --require-tasks --include-tasks
  ps: scripts/powershell/check-prerequisites.ps1 -Json -RequireTasks -IncludeTasks
---

## 사용자 입력

```text
$ARGUMENTS
```

진행하기 전에 사용자 입력을 반드시(**MUST**) 고려해야 합니다(비어 있지 않은 경우).

## 사전 실행 검사

**확장 훅 확인 (convergence 전)**:

- 프로젝트 루트에 `.specify/extensions.yml`이 존재하는지 확인합니다.
- 존재하면 읽어서 `hooks.before_converge` 키 아래의 항목을 찾습니다
- YAML을 파싱할 수 없거나 유효하지 않으면 훅 확인을 조용히 건너뛰고 정상적으로 계속 진행합니다
- `enabled`가 명시적으로 `false`인 훅은 걸러냅니다. `enabled` 필드가 없는 훅은 기본적으로 활성화된 것으로 간주합니다.
- 남은 각 훅에 대해, 훅의 `condition` 표현식을 해석하거나 평가하려고 시도하지 **않습니다**:
  - 훅에 `condition` 필드가 없거나 null/빈 값이면 실행 가능한 것으로 간주합니다
  - 훅이 비어 있지 않은 `condition`을 정의하고 있으면 해당 훅을 건너뛰고, 조건 평가는 HookExecutor 구현에 맡깁니다
- 실행 가능한 각 훅에 대해 `optional` 플래그에 따라 다음을 출력합니다:
  - **선택적 훅** (`optional: true`):

    ```text
    ## 확장 훅

    **선택적 사전 훅**: {extension}
    명령어: `/{command}`
    설명: {description}

    프롬프트: {prompt}
    실행 방법: `/{command}`
    ```

  - **필수 훅** (`optional: false`):

    ```text
    ## 확장 훅

    **자동 사전 훅**: {extension}
    실행 중: `/{command}`
    EXECUTE_COMMAND: {command}

    훅 명령의 결과를 기다린 후 목표 단계로 진행하십시오.
    ```
    위 블록을 출력한 뒤에는 계속 진행하기 전에 실제로 훅을 호출하고 완료될 때까지 기다려야 **합니다**. 이 에이전트/세션에서 명령을 직접 실행하는 것과 동일한 방식으로 실행하십시오(위에 표시된 문자 그대로의 `{command}` id와 호출 방식이 다를 수 있습니다. 예: 스킬 모드 에이전트는 이를 `/skill:speckit-...` 또는 `$speckit-...`로 실행합니다). 블록만 출력하는 것으로는 훅이 실행되지 않습니다.

- 등록된 훅이 없거나 `.specify/extensions.yml`이 존재하지 않으면 조용히 건너뜁니다

## 목표

기능의 spec, plan, tasks가 요구하는 것과 코드베이스가 현재 구현하고 있는 것 사이의 격차를 해소합니다. `spec.md`, `plan.md`, `tasks.md`를 **의도의 유일한 출처**로 삼아(헌법을 지배 제약으로 함께 고려) 읽고, 코드의 현재 상태를 평가하고, 어떤 요구사항, 수용 기준, plan 결정, 기존 태스크가 충족되지 않았거나 불완전하거나 부분적으로만 만족되었는지 판단한 다음, **남아있는 각 작업을 추적 가능한 새 태스크로** `tasks.md` 하단에 **추가하여** `__SPECKIT_COMMAND_IMPLEMENT__`가 이를 완료할 수 있도록 합니다. 이 명령은 `__SPECKIT_COMMAND_IMPLEMENT__`가 현재 `tasks.md`에 대해 실행된 이후, 그리고 `__SPECKIT_COMMAND_TASKS__`가 완전한 `tasks.md`를 생성한 이후에만 실행되어야 합니다.

이것은 diff 도구가 **아니며** 변경 사항을 추적하지 **않습니다**. 기능의 아티팩트와 비교하여 코드의 현재 상태를 평가할 뿐입니다 - git도, 브랜치 비교도, 히스토리도 사용하지 않습니다.

## 운영 제약

**추가 전용(APPEND-ONLY), 절대 재작성 금지**: 이 명령의 **유일한** 쓰기 작업은 `tasks.md`에 새로운 `## Phase N: Convergence` 섹션을 추가하는 것입니다. 다음을 해서는 **안 됩니다**:

- `spec.md`나 `plan.md`를 어떤 식으로든 수정
- 기존 태스크(이전 Convergence 단계의 태스크 포함)를 재작성, 재번호화, 재정렬, 삭제
- 애플리케이션 코드를 수정, 생성, 삭제 - 추가된 태스크를 완료하는 것은 `__SPECKIT_COMMAND_IMPLEMENT__`의 몫입니다.

코드베이스가 이미 모든 것을 만족하는 경우, 이 명령은 `tasks.md`를 **바이트 단위로 정확히 그대로** 유지해야 하며(빈 Convergence 헤더도 추가하지 않음), 깔끔한 결과를 보고해야 합니다.

**Constitution 권위**: 프로젝트 헌법(`/memory/constitution.md`)은 **협상 불가능**합니다. MUST 원칙을 위반하는 코드는 가장 심각한 발견 사항이며 이에 대응하는 개선 태스크를 만듭니다. 헌법이 채워지지 않은 템플릿 상태라면 실패하는 대신 헌법 검사를 정상적으로 건너뜁니다.

## 실행 단계

### 1. Convergence 컨텍스트 초기화

레포지토리 루트에서 `{SCRIPT}`를 한 번 실행하고 JSON을 파싱하여 FEATURE_DIR와 AVAILABLE_DOCS를 얻습니다. 절대 경로를 도출합니다:

- SPEC = FEATURE_DIR/spec.md
- PLAN = FEATURE_DIR/plan.md
- TASKS = FEATURE_DIR/tasks.md
- CONSTITUTION = `/memory/constitution.md` (존재하는 경우)

`spec.md`, `plan.md`, `tasks.md` 중 하나라도 없으면, 실행해야 할 사전 필수 명령을 명시하는 명확하고 실행 가능한 메시지와 함께 STOP(중단)합니다(spec 누락 시 `__SPECKIT_COMMAND_SPECIFY__`, plan 누락 시 `__SPECKIT_COMMAND_PLAN__`, tasks 누락 시 `__SPECKIT_COMMAND_TASKS__`). 부분적인 출력을 만들지 마십시오.
"I'm Groot"처럼 인자에 작은따옴표가 포함된 경우, 이스케이프 구문을 사용하십시오: 예 'I'\''m Groot' (가능하면 큰따옴표 사용: "I'm Groot").

### 2. 아티팩트 로드 (점진적 공개)

각 아티팩트에서 최소한으로 필요한 컨텍스트만 로드합니다:

**spec.md에서:**

- 기능 요구사항(FR-###)
- 성공 기준(SC-###) — 빌드 가능한 작업이 필요한 항목만 포함하고, 출시 후 결과 지표나 비즈니스 KPI는 제외
- 사용자 스토리와 그 수용 시나리오
- 엣지 케이스(있는 경우)

**plan.md에서:**

- 아키텍처/스택 선택과 기술적 결정
- 데이터 모델 참조
- 단계(Phases)와 명명된 접점(plan에서 생성되거나 수정될 것이라고 명시한 파일/컴포넌트)
- 기술적 제약

**tasks.md에서:**

- 태스크 ID(다음 ID와 다음 단계 번호를 계산하기 위함)
- 설명, 단계 그룹화, 참조된 파일 경로

**constitution에서 (채워지지 않은 템플릿이 아닌 경우):**

- 원칙 이름과 MUST/SHOULD 규범적 진술

### 3. 의도 인벤토리 구축

내부 모델을 만듭니다(원시 아티팩트를 그대로 반영하지 않음):

- **요구사항 인벤토리**: FR-###/SC-###/사용자 스토리 수용 시나리오(예: `US1/AC2`)마다 하나의 안정적인 키, 그리고 빌드 가능한 의무를 부과하는 plan 결정과 헌법 원칙.
- **코드 범위 맵**: `plan.md`와 `tasks.md`에 명명된 파일 경로, 그리고 각 요구사항이 설명하는 개념에 대한 키워드 검색으로부터, 평가 범위에 속하는 소스 파일과 컴포넌트 집합을 도출합니다. 평가를 이 범위로 제한하십시오 - 아티팩트가 정의하는 것 이상으로 범위를 추론하지 **마십시오**.

### 4. 코드베이스 평가 및 발견 사항 분류

의도 인벤토리의 각 항목에 대해 범위 내 현재 코드를 검사하고, 격차가 있는 경우에만 `Finding`(발견 사항)을 만듭니다. 모든 발견 사항을 **격차 유형(gap type)** 별로 분류합니다:

- **`missing`**: 필요한 작업이 코드에 전혀 없음.
- **`partial`**: 작업이 존재하지만 요구사항/수용 기준/plan 결정을 아직 완전히 만족하지 못함.
- **`contradicts`**: 코드가 명시된 의도나 헌법의 MUST 원칙과 충돌하는 무언가를 함.
- **`unrequested`**: 코드에 spec, plan, tasks가 요구하지 않은 작업이 포함됨(인지를 위해 표면화됨 - converge는 코드를 삭제하지 **않고**, 검토/정당화 또는 제거를 위한 태스크만 추가함).

각 `Finding`은 안정적인 id, 그것이 추적되는 `source-ref`, `gap-type`, 심각도, 그리고 근거(관찰된 파일/영역)와 함께 짧고 사람이 읽을 수 있는 설명을 기록합니다.

**엣지 케이스:**

- **코드가 거의 또는 전혀 없음**: 실패로 처리하는 대신, 명시된 전체 범위를 `missing` 상태의 남은 작업으로 취급합니다.
- **남은 것이 없음**: 발견 사항 0건을 만들고 7단계의 converged 분기를 따릅니다.

### 5. 심각도 지정

- **CRITICAL**: 헌법의 MUST 원칙을 위반하거나, P1 사용자 스토리의 기준 기능을 막는 `missing`/`contradicts` 격차
- **HIGH**: 핵심 기능 요구사항이나 수용 기준에 대한 `missing` 또는 `partial` 격차
- **MEDIUM**: 부차적인 요구사항에 대한 `partial` 격차, 또는 정당성이 불명확한 `unrequested` 추가
- **LOW**: 사소한 부분적 격차, 다듬기 작업, 또는 저위험 `unrequested` 추가

### 6. 세션 내 발견 사항 요약 제시

무언가를 추가하기 전에, 간결하고 심각도별로 등급이 매겨진 요약을 출력합니다(아직 파일 쓰기 없음):

## 수렴 발견 사항

| ID | 격차 유형 | 심각도 | 출처 | 근거 | 남은 작업 |
|----|----------|----------|--------|----------|----------------|
| F1 | missing  | HIGH     | FR-008 | Example: no append-only guard detected in path/to/module.py when writing tasks.md | Add append-only enforcement |

**요약 지표:**

- 점검된 요구사항/수용 기준 개수
- 점검된 plan 결정 개수
- 점검된 헌법 원칙 개수(또는 "생략됨 - 템플릿")
- 격차 유형별 발견 사항(missing/partial/contradicts/unrequested)
- 심각도별 발견 사항

### 7. Convergence 태스크 추가 (또는 converged 보고)

**하나 이상의 실행 가능한 발견 사항이 있는 경우** (`tasks_appended` 결과):

부착 계약(append contract)에 따라 `tasks.md`의 **끝**에 추가합니다:

1. 기존 모든 태스크 ID를 스캔하고, `M`을 최댓값으로 둡니다. 다음 단계 번호 `N`을 결정합니다(기존 최고 단계 + 1).
2. 새로운 섹션 헤더 `## Phase N: Convergence`를 하나 작성합니다.
3. 실행 가능한 발견 사항마다 하나의 체크리스트 항목을 만들되, CRITICAL/HIGH를 먼저 배치하고, 0으로 패딩된 ID `T{M+1:03d}, T{M+2:03d}, …`를 부여합니다:

   ```markdown
   - [ ] T042 <imperative description> per <source-ref> (<gap-type>)
   ```

   `<source-ref>`는 태스크를 그 출처로 추적합니다: 예. `FR-003`, `SC-002`, `US1/AC2`, `plan: storage decision`, `Constitution II`.

   `<gap-type>`은 `missing`, `partial`, `contradicts`, `unrequested` 중 하나입니다.

   헌법 위반 태스크는 반드시 가장 먼저 배치하고 `CRITICAL`로 설명해야 **합니다**.
4. 기존 ID를 절대 재사용하거나 재번호화하지 마십시오. 이전 Convergence 단계가 존재하면, 그 아래에 새롭게 별도로 번호가 매겨진 단계를 추가하십시오 - 기존 것은 건드리지 마십시오.

**실행 가능한 발견 사항이 없는 경우** (`converged` 결과):

- `tasks.md`를 전혀 수정하지 **않습니다** - 빈 단계 헤더도 추가하지 않습니다.
- 보고합니다: **"✅ Converged — the implementation satisfies the spec, plan, and tasks."**
- 점검한 내용의 요약 개수를 포함합니다.

### 8. 다음 액션 제공 (인계)

- `tasks_appended`인 경우: 어느 단계 아래에 몇 개의 태스크가 추가되었는지 명시하고, 이를 완료하기 위해 `__SPECKIT_COMMAND_IMPLEMENT__`를 실행할 것을 권장합니다. 이후 converge를 다시 실행하면 남은 항목이 더 적거나 없을 것이라고 알려줍니다.
- `converged`인 경우: 검토 진행이나 PR 오픈을 권장합니다. 이 기능의 명시된 범위에 대해서는 더 이상의 implement 패스가 필요하지 않습니다.

### 9. 확장 훅 확인

결과를 생성한 후, 프로젝트 루트에 `.specify/extensions.yml`이 존재하는지 확인합니다.

- 존재하면 읽어서 `hooks.after_converge` 키 아래의 항목을 찾습니다
- YAML을 파싱할 수 없거나 유효하지 않으면 훅 확인을 조용히 건너뛰고 정상적으로 계속 진행합니다
- `enabled`가 명시적으로 `false`인 훅은 걸러냅니다. `enabled` 필드가 없는 훅은 기본적으로 활성화된 것으로 간주합니다.
- 남은 각 훅에 대해, 훅의 `condition` 표현식을 해석하거나 평가하려고 시도하지 **않습니다**:
  - 훅에 `condition` 필드가 없거나 null/빈 값이면 실행 가능한 것으로 간주합니다
  - 훅이 비어 있지 않은 `condition`을 정의하고 있으면 해당 훅을 건너뛰고, 조건 평가는 HookExecutor 구현에 맡깁니다
- 사용자가 선택적인 후속 명령을 실행할지 결정할 수 있도록, 훅을 나열하기 전에 세션 내에서 convergence 결과(`converged` 또는 `tasks_appended`)를 먼저 보고합니다.
- 실행 가능한 각 훅에 대해 `optional` 플래그에 따라 다음을 출력합니다:
  - **선택적 훅** (`optional: true`):

    ```text
    ## 확장 훅

    **선택적 훅**: {extension}
    명령어: `/{command}`
    설명: {description}

    프롬프트: {prompt}
    실행 방법: `/{command}`
    ```

  - **필수 훅** (`optional: false`):

    ```text
    ## 확장 훅

    **자동 훅**: {extension}
    실행 중: `/{command}`
    EXECUTE_COMMAND: {command}
    ```
    위 블록을 출력한 뒤에는 계속 진행하기 전에 실제로 훅을 호출하고 완료될 때까지 기다려야 **합니다**. 이 에이전트/세션에서 명령을 직접 실행하는 것과 동일한 방식으로 실행하십시오(위에 표시된 문자 그대로의 `{command}` id와 호출 방식이 다를 수 있습니다. 예: 스킬 모드 에이전트는 이를 `/skill:speckit-...` 또는 `$speckit-...`로 실행합니다). 블록만 출력하는 것으로는 훅이 실행되지 않습니다.

- 등록된 훅이 없거나 `.specify/extensions.yml`이 존재하지 않으면 조용히 건너뜁니다
