---
description: plan 템플릿을 사용해 구현 계획 워크플로우를 실행하고 설계 산출물을 생성합니다.
handoffs: 
  - label: 작업 생성
    agent: speckit.tasks
    prompt: 계획을 작업으로 분해해줘
    send: true
  - label: 체크리스트 생성
    agent: speckit.checklist
    prompt: 다음 도메인에 대한 체크리스트를 생성해줘...
scripts:
  sh: scripts/bash/setup-plan.sh --json
  ps: scripts/powershell/setup-plan.ps1 -Json
---

## 사용자 입력

```text
$ARGUMENTS
```

진행하기 전에 (비어 있지 않다면) 사용자 입력을 반드시 고려해야 합니다.

## 사전 실행 점검

**확장 훅 확인 (계획 수립 전)**:
- 프로젝트 루트에 `.specify/extensions.yml`이 존재하는지 확인합니다.
- 존재한다면 파일을 읽고 `hooks.before_plan` 키 아래 항목을 찾습니다
- YAML을 파싱할 수 없거나 유효하지 않으면 훅 확인을 조용히 건너뛰고 정상적으로 계속 진행합니다
- `enabled`가 명시적으로 `false`인 훅은 제외합니다. `enabled` 필드가 없는 훅은 기본적으로 활성화된 것으로 간주합니다.
- 남은 각 훅에 대해 `condition` 표현식을 해석하거나 평가하려고 **시도하지 않습니다**:
  - 훅에 `condition` 필드가 없거나 null/빈 값이면 해당 훅을 실행 가능한 것으로 간주합니다
  - 훅이 비어 있지 않은 `condition`을 정의하면 해당 훅을 건너뛰고 조건 평가는 HookExecutor 구현에 맡깁니다
- 실행 가능한 각 훅에 대해 `optional` 플래그에 따라 다음을 출력합니다:
  - **선택적 훅** (`optional: true`):
    ```
    ## 확장 훅

    **선택적 사전 훅**: {extension}
    명령어: `/{command}`
    설명: {description}

    프롬프트: {prompt}
    실행 방법: `/{command}`
    ```
  - **필수 훅** (`optional: false`):
    ```
    ## 확장 훅

    **자동 사전 훅**: {extension}
    실행 중: `/{command}`
    EXECUTE_COMMAND: {command}

    훅 명령의 결과를 기다린 후 개요 단계로 진행하십시오.
    ```
    위 블록을 출력한 뒤에는 실제로 훅을 호출하고, 계속 진행하기 전에 완료될 때까지 기다려야 합니다. 이 에이전트/세션에서 직접 명령을 실행하는 것과 동일한 방식으로 실행하십시오(실제 호출 방식은 위에 표시된 리터럴 `{command}` ID와 다를 수 있습니다. 예를 들어 스킬 모드 에이전트는 이를 `/skill:speckit-...` 또는 `$speckit-...`로 실행합니다). 블록을 출력하는 것만으로는 훅이 실행되지 않습니다.
- 등록된 훅이 없거나 `.specify/extensions.yml`이 존재하지 않으면 조용히 건너뜁니다

## 개요

1. **설정**: 저장소 루트에서 `{SCRIPT}`를 실행하고 FEATURE_SPEC, IMPL_PLAN, SPECS_DIR, BRANCH에 대한 JSON을 파싱합니다. "I'm Groot"처럼 인수에 작은따옴표가 포함된 경우 이스케이프 구문을 사용하십시오. 예: 'I'\''m Groot' (가능하면 큰따옴표 사용: "I'm Groot").

2. **컨텍스트 로드**: FEATURE_SPEC과 `/memory/constitution.md`를 읽습니다. (이미 복사된) IMPL_PLAN 템플릿을 로드합니다.

3. **계획 워크플로우 실행**: IMPL_PLAN 템플릿의 구조를 따라 다음을 수행합니다:
   - 기술적 컨텍스트를 채웁니다 (불확실한 항목은 "NEEDS CLARIFICATION"으로 표시)
   - 헌장(constitution)으로부터 헌장 검토(Constitution Check) 섹션을 채웁니다
   - 게이트를 평가합니다 (정당화되지 않은 위반이 있으면 ERROR)
   - 0단계: research.md를 생성합니다 (모든 NEEDS CLARIFICATION을 해결)
   - 1단계: data-model.md, contracts/, quickstart.md를 생성합니다
   - 1단계: 에이전트 스크립트를 실행하여 에이전트 컨텍스트를 업데이트합니다
   - 설계 이후 헌장 검토를 재평가합니다

## 필수 사후 실행 훅

**사용자에게 완료를 보고하기 전에 이 섹션을 반드시 완료해야 합니다.**

프로젝트 루트에 `.specify/extensions.yml`이 존재하는지 확인합니다.
- 존재하지 않거나 `hooks.after_plan` 아래 등록된 훅이 없으면 완료 보고로 건너뜁니다.
- 존재한다면 파일을 읽고 `hooks.after_plan` 키 아래 항목을 찾습니다.
- YAML을 파싱할 수 없거나 유효하지 않으면 훅 확인을 조용히 건너뛰고 완료 보고로 계속 진행합니다.
- `enabled`가 명시적으로 `false`인 훅은 제외합니다. `enabled` 필드가 없는 훅은 기본적으로 활성화된 것으로 간주합니다.
- 남은 각 훅에 대해 `condition` 표현식을 해석하거나 평가하려고 **시도하지 않습니다**:
  - 훅에 `condition` 필드가 없거나 null/빈 값이면 해당 훅을 실행 가능한 것으로 간주합니다
  - 훅이 비어 있지 않은 `condition`을 정의하면 해당 훅을 건너뛰고 조건 평가는 HookExecutor 구현에 맡깁니다
- 실행 가능한 각 훅에 대해 `optional` 플래그에 따라 다음을 출력합니다:
  - **필수 훅** (`optional: false`) — **각 필수 훅에 대해 `EXECUTE_COMMAND:`를 반드시 출력해야 합니다**:
    ```
    ## 확장 훅

    **자동 훅**: {extension}
    실행 중: `/{command}`
    EXECUTE_COMMAND: {command}
    ```
    위 블록을 출력한 뒤에는 실제로 훅을 호출하고, 계속 진행하기 전에 완료될 때까지 기다려야 합니다. 이 에이전트/세션에서 직접 명령을 실행하는 것과 동일한 방식으로 실행하십시오(실제 호출 방식은 위에 표시된 리터럴 `{command}` ID와 다를 수 있습니다. 예를 들어 스킬 모드 에이전트는 이를 `/skill:speckit-...` 또는 `$speckit-...`로 실행합니다). 블록을 출력하는 것만으로는 훅이 실행되지 않습니다.
  - **선택적 훅** (`optional: true`):
    ```
    ## 확장 훅

    **선택적 훅**: {extension}
    명령어: `/{command}`
    설명: {description}

    프롬프트: {prompt}
    실행 방법: `/{command}`
    ```

## 완료 보고

이 명령은 2단계(Phase 2) 계획 이후 종료됩니다. 브랜치, IMPL_PLAN 경로, 생성된 산출물을 보고합니다.

## 단계

### 0단계: 개요 및 리서치

1. 위 **기술적 컨텍스트에서 불확실한 항목 추출**:
   - 각 NEEDS CLARIFICATION → 리서치 작업
   - 각 종속성 → 모범 사례 조사 작업
   - 각 통합 대상 → 패턴 조사 작업

2. **리서치 에이전트 생성 및 파견**:

   ```text
   For each unknown in Technical Context:
     Task: "Research {unknown} for {feature context}"
   For each technology choice:
     Task: "Find best practices for {tech} in {domain}"
   ```

3. **조사 결과를 `research.md`에 통합**하며 다음 형식을 사용합니다:
   - Decision: [선택한 내용]
   - Rationale: [선택한 이유]
   - Alternatives considered: [그 외에 검토한 대안]

**산출물**: 모든 NEEDS CLARIFICATION이 해결된 research.md

### 1단계: 설계 및 계약

**전제 조건:** `research.md` 완료

1. **기능 명세에서 엔터티를 추출** → `data-model.md`:
   - 엔터티 이름, 필드, 관계
   - 요구사항에서 도출한 유효성 검증 규칙
   - 해당하는 경우 상태 전이(state transitions)

2. **인터페이스 계약 정의** (프로젝트에 외부 인터페이스가 있는 경우) → `/contracts/`:
   - 프로젝트가 사용자나 다른 시스템에 노출하는 인터페이스가 무엇인지 식별합니다
   - 프로젝트 유형에 적합한 계약 형식을 문서화합니다
   - 예시: 라이브러리의 공개 API, CLI 도구의 명령 스키마, 웹 서비스의 엔드포인트, 파서의 문법(grammar), 애플리케이션의 UI 계약
   - 프로젝트가 순수하게 내부용(빌드 스크립트, 일회성 도구 등)이라면 건너뜁니다

3. **퀵스타트 검증 가이드 작성** → `quickstart.md`:
   - 해당 기능이 엔드투엔드로 동작함을 증명하는 실행 가능한 검증 시나리오를 문서화합니다
   - 전제 조건, 설정 명령, 테스트/실행 명령, 기대 결과를 포함합니다
   - 계약 및 데이터 모델 세부사항을 중복 기술하는 대신 링크나 참조를 사용합니다
   - 전체 구현 코드, 모델/서비스/컨트롤러 본문, 마이그레이션, 완전한 테스트 스위트는 포함하지 않습니다
   - 이 산출물은 검증/실행 가이드로 유지하고, 구현 세부사항은 `tasks.md`와 구현 단계에 남겨둡니다

**산출물**: data-model.md, /contracts/*, quickstart.md

## 핵심 규칙

- 파일 시스템 작업에는 절대 경로를 사용하고, 문서 내 참조에는 프로젝트 상대 경로를 사용합니다
- 게이트 실패나 해결되지 않은 clarification이 있으면 ERROR를 발생시킵니다

## 완료 조건

- [ ] 계획 워크플로우가 실행되고 설계 산출물이 생성됨
- [ ] 위 필수 사후 실행 훅의 규칙에 따라 확장 훅이 실행되거나 건너뛰어짐
- [ ] 브랜치, 계획 경로, 생성된 산출물과 함께 사용자에게 완료가 보고됨
