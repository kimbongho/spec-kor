---
description: 사용 가능한 설계 산출물을 기반으로 기존 작업을 실행 가능하고 종속성 순서가 지정된 GitHub 이슈로 변환합니다.
tools: ['github/github-mcp-server/list_issues', 'github/github-mcp-server/issue_write']
scripts:
  sh: scripts/bash/check-prerequisites.sh --json --require-tasks --include-tasks
  ps: scripts/powershell/check-prerequisites.ps1 -Json -RequireTasks -IncludeTasks
---

## 사용자 입력

```text
$ARGUMENTS
```

진행하기 전에 (비어 있지 않다면) 사용자 입력을 반드시 고려해야 합니다.

## 사전 실행 점검

**확장 훅 확인 (작업→이슈 변환 전)**:
- 프로젝트 루트에 `.specify/extensions.yml`이 존재하는지 확인합니다.
- 존재한다면 파일을 읽고 `hooks.before_taskstoissues` 키 아래 항목을 찾습니다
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

1. 저장소 루트에서 `{SCRIPT}`를 실행하고 FEATURE_DIR과 AVAILABLE_DOCS 목록을 파싱합니다. 모든 경로는 절대 경로여야 합니다. "I'm Groot"처럼 인수에 작은따옴표가 포함된 경우 이스케이프 구문을 사용하십시오. 예: 'I'\''m Groot' (가능하면 큰따옴표 사용: "I'm Groot").
1. **존재하는 경우**: 프로젝트 원칙과 거버넌스 제약사항을 위해 `/memory/constitution.md`를 로드합니다.
1. 실행된 스크립트에서 **tasks** 경로를 추출합니다.
1. 다음을 실행하여 Git 원격 저장소(remote)를 가져옵니다:

```bash
git config --get remote.origin.url
```

> [!CAUTION]
> 원격 저장소가 GITHUB URL인 경우에만 다음 단계로 진행하십시오

1. **중복 방지를 위한 기존 이슈 조회**: 무언가를 생성하기 전에, 먼저 `tasks.md`에서 처리할 작업 ID의 집합을 구성합니다 (각각은 `T` 뒤에 세 자리 숫자가 붙는 형식입니다, 예: `T001`). 그런 다음 GitHub MCP 서버의 `list_issues` 도구를 사용해 이미 해당 ID를 다루는 이슈가 있는지 찾습니다. `state` 값을 전달하지 마십시오. 값을 생략하면 도구가 열린 이슈와 닫힌 이슈를 모두 반환하기 때문입니다. 호출 횟수를 줄이기 위해 `perPage: 100`을 요청하고, 이 도구는 커서 기반 페이지네이션을 사용하므로 (이전 응답의 `endCursor`를 사용하여) `after` 매개변수로 페이지를 요청하십시오. 각 이슈 제목에 대해 작업 ID 패턴 `\bT\d{3}\b`(단어 경계를 사용하여 `ST001`이나 `T0010` 같은 토큰이 잘못 매칭되지 않도록 함; 이 패턴은 `T001 ...`, `T001: ...`, `[T001] ...`처럼 작성된 제목도 인식함)를 매칭하고, 매칭되면 해당 ID를 이미 이슈가 있는 것으로 표시하십시오. 모든 작업 ID가 매칭되는 즉시, 혹은 더 이상 페이지가 없을 때 페이지네이션을 중단하여, 모든 작업 ID가 확인된 후에도 저장소 전체의 이슈 히스토리를 계속 가져오지 않도록 하십시오. 이렇게 하면 이슈 히스토리가 많은 저장소에서 호출 횟수를 제한하면서도, `tasks.md`가 재생성되거나 스킬이 다시 호출된 후 이 명령을 재실행할 때 중복 생성을 방지할 수 있습니다.
1. 목록의 각 작업에 대해, GitHub MCP 서버를 사용하여 Git 원격 저장소에 해당하는 저장소에 새 이슈를 생성합니다. `tasks.md`의 작업 줄은 마크다운 체크박스로 시작하므로, 먼저 선행하는 `- [ ]`(및 `[P]`/`[US#]` 마커)를 제거하여 작업 ID와 설명을 복원하십시오. 이슈는 ID가 한 번만 나타나고 그 뒤에 작업 설명이 이어지는 `T001: <description>` 형식의 단일 정식 제목으로 생성하십시오 (예: `- [ ] T001 Create project structure` 줄은 제목 `T001: Create project structure`가 됩니다).
   - 이전 단계에서 확인한 기존 이슈 집합에 이미 있는 ID의 작업은 **건너뛰고** 이를 보고하십시오 (예: `T001 already has an issue, skipping`).
   - 아직 매칭되는 이슈가 없는 작업에 대해서만 이슈를 생성하십시오.

> [!CAUTION]
> 원격 URL과 일치하지 않는 저장소에는 어떠한 경우에도 이슈를 생성하지 마십시오

## 사후 실행 점검

**확장 훅 확인 (작업→이슈 변환 후)**:
프로젝트 루트에 `.specify/extensions.yml`이 존재하는지 확인합니다.
- 존재한다면 파일을 읽고 `hooks.after_taskstoissues` 키 아래 항목을 찾습니다
- YAML을 파싱할 수 없거나 유효하지 않으면 훅 확인을 조용히 건너뛰고 정상적으로 계속 진행합니다
- `enabled`가 명시적으로 `false`인 훅은 제외합니다. `enabled` 필드가 없는 훅은 기본적으로 활성화된 것으로 간주합니다.
- 남은 각 훅에 대해 `condition` 표현식을 해석하거나 평가하려고 **시도하지 않습니다**:
  - 훅에 `condition` 필드가 없거나 null/빈 값이면 해당 훅을 실행 가능한 것으로 간주합니다
  - 훅이 비어 있지 않은 `condition`을 정의하면 해당 훅을 건너뛰고 조건 평가는 HookExecutor 구현에 맡깁니다
- 실행 가능한 각 훅에 대해 `optional` 플래그에 따라 다음을 출력합니다:
  - **선택적 훅** (`optional: true`):
    ```
    ## 확장 훅

    **선택적 훅**: {extension}
    명령어: `/{command}`
    설명: {description}

    프롬프트: {prompt}
    실행 방법: `/{command}`
    ```
  - **필수 훅** (`optional: false`):
    ```
    ## 확장 훅

    **자동 훅**: {extension}
    실행 중: `/{command}`
    EXECUTE_COMMAND: {command}
    ```
    위 블록을 출력한 뒤에는 실제로 훅을 호출하고, 계속 진행하기 전에 완료될 때까지 기다려야 합니다. 이 에이전트/세션에서 직접 명령을 실행하는 것과 동일한 방식으로 실행하십시오(실제 호출 방식은 위에 표시된 리터럴 `{command}` ID와 다를 수 있습니다. 예를 들어 스킬 모드 에이전트는 이를 `/skill:speckit-...` 또는 `$speckit-...`로 실행합니다). 블록을 출력하는 것만으로는 훅이 실행되지 않습니다.
- 등록된 훅이 없거나 `.specify/extensions.yml`이 존재하지 않으면 조용히 건너뜁니다
