# 빠른 시작 가이드

이 가이드는 Spec Kit을 사용해 스펙 주도 개발(Spec-Driven Development)을 시작하는 데 도움을 줍니다.

> [!NOTE]
> 이제 모든 자동화 스크립트는 Bash(`.sh`)와 PowerShell(`.ps1`) 버전을 모두 제공합니다. `--script sh|ps`를 지정하지 않으면 `specify` CLI가 OS에 따라 자동으로 선택합니다.

## 권장 워크플로

> [!TIP]
> **컨텍스트 인식**: Spec Kit 명령은 현재 Git 브랜치(예: `001-feature-name`)를 기준으로 활성 기능을 자동으로 감지합니다. 서로 다른 명세 사이를 전환하려면 Git 브랜치만 전환하면 됩니다.

Spec Kit을 설치하고 프로젝트 constitution을 정의한 뒤, 간단한 실험에는 가벼운 기능 경로를 사용할 수 있습니다: `/speckit.specify` -> `/speckit.plan` -> `/speckit.tasks` -> `/speckit.implement`. 프로덕션 기능이나 의미 있는 모호함이 있는 작업의 경우, `/speckit.clarify`, `/speckit.checklist`, `/speckit.analyze`를 일반적인 품질 게이트로 취급하세요:

```text
/speckit.constitution -> /speckit.specify -> /speckit.clarify -> /speckit.plan -> /speckit.checklist -> /speckit.tasks -> /speckit.analyze -> /speckit.implement -> /speckit.converge
```

계획 수립 전에 요구 사항의 모호함을 줄이려면 `/speckit.clarify`를 사용하고, 요구 사항의 완전성·명확성·일관성을 검증하는 품질 체크리스트를 생성하려면 (`/speckit.plan` 이후) `/speckit.checklist`를 사용하며, 구현 시작 전에 spec/plan/task의 일관성을 확인하려면 `/speckit.analyze`를 사용하세요. 구현 후에도 추가 검토로 `/speckit.analyze`를 반복할 수 있지만, plan과 tasks를 아직 조정할 수 있는 동안 문제를 발견할 수 있도록 첫 번째 분석은 반드시 `/speckit.implement` 이전에 실행하세요. 마지막으로, 구현 후 `/speckit.converge`를 실행하여 계획된 모든 작업이 완료되었는지 확인하고 남은 부분에 대한 작업을 생성하세요. `/speckit.converge`가 새 작업을 추가하면 `/speckit.implement`를 다시 실행하고(그리고 다시 converge하여) 기능이 수렴되었다고 보고할 때까지 반복하세요.

### 1단계: Specify 설치

**터미널에서** `specify` CLI 명령을 실행하여 프로젝트를 초기화합니다:

```bash
# 새 프로젝트 디렉터리 생성
uvx --from git+https://github.com/github/spec-kit.git specify init <PROJECT_NAME>

# 또는 현재 디렉터리에서 초기화
uvx --from git+https://github.com/github/spec-kit.git specify init .
```

> [!NOTE]
> `pipx`를 사용해 CLI를 영구적으로 설치할 수도 있습니다:
>
> ```bash
> pipx install git+https://github.com/github/spec-kit.git
> ```
>
> `pipx`로 설치한 후에는 `uvx --from ... specify` 대신 `specify`를 직접 실행하세요. 예를 들어:
>
> ```bash
> specify init <PROJECT_NAME>
> specify init .
> ```

스크립트 유형을 명시적으로 선택할 수도 있습니다(선택 사항):

```bash
uvx --from git+https://github.com/github/spec-kit.git specify init <PROJECT_NAME> --script ps  # PowerShell 강제 지정
uvx --from git+https://github.com/github/spec-kit.git specify init <PROJECT_NAME> --script sh  # POSIX 셸 강제 지정
```

### 2단계: Constitution 정의하기

**코딩 에이전트의 채팅 인터페이스에서** `/speckit.constitution` 슬래시 명령을 사용해 프로젝트의 핵심 규칙과 원칙을 수립하세요. 프로젝트 고유의 원칙을 인자로 제공해야 합니다.

```markdown
/speckit.constitution This project follows a "Library-First" approach. All features must be implemented as standalone libraries first. We use TDD strictly. We prefer functional programming patterns.
```

### 3단계: Spec 작성하기

**채팅에서** `/speckit.specify` 슬래시 명령을 사용해 무엇을 만들고 싶은지 설명하세요. 기술 스택이 아니라 **무엇을**, **왜** 만드는지에 집중하세요.

```markdown
/speckit.specify Build an application that can help me organize my photos in separate photo albums. Albums are grouped by date and can be re-organized by dragging and dropping on the main page. Albums are never in other nested albums. Within each album, photos are previewed in a tile-like interface.
```

### 4단계: Spec 다듬고 검증하기

**채팅에서** `/speckit.clarify` 슬래시 명령을 사용해 명세의 모호한 부분을 식별하고 해결하세요. 특정 초점 영역을 인자로 제공할 수 있습니다.

```bash
/speckit.clarify Focus on security and performance requirements.
```

### 5단계: 기술 구현 계획 작성하기

**채팅에서** `/speckit.plan` 슬래시 명령을 사용해 기술 스택과 아키텍처 선택 사항을 제공하세요.

```markdown
/speckit.plan The application uses Vite with minimal number of libraries. Use vanilla HTML, CSS, and JavaScript as much as possible. Images are not uploaded anywhere and metadata is stored in a local SQLite database.
```

plan이 생성된 후에는 `/speckit.checklist`로 품질 체크리스트를 생성하세요:

```bash
/speckit.checklist
```

### 6단계: 분해, 분석, 구현하기

**채팅에서** `/speckit.tasks` 슬래시 명령을 사용해 실행 가능한 작업 목록을 만드세요.

```markdown
/speckit.tasks
```

구현 전에 `/speckit.analyze`로 아티팩트 간 일관성을 검증하세요:

```markdown
/speckit.analyze
```

`/speckit.implement` 슬래시 명령을 사용해 계획을 실행하세요.

```markdown
/speckit.implement
```

> [!TIP]
> **단계적 구현**: 복잡한 프로젝트의 경우 에이전트의 컨텍스트가 과부하되지 않도록 단계적으로 구현하세요. 핵심 기능부터 시작하고, 동작을 검증한 뒤, 점진적으로 기능을 추가하세요.

## 상세 예시: Taskify 만들기

팀 생산성 플랫폼을 만드는 전체 예시입니다:

### 1단계: Constitution 정의하기

프로젝트의 constitution을 초기화하여 기본 규칙을 정합니다:

```markdown
/speckit.constitution Taskify is a "Security-First" application. All user inputs must be validated. We use a microservices architecture. Code must be fully documented.
```

### 2단계: `/speckit.specify`로 요구 사항 정의하기

```text
/speckit.specify Develop Taskify, a team productivity platform. It should allow users to create projects, add team members,
assign tasks, comment and move tasks between boards in Kanban style. In this initial phase for this feature,
let's call it "Create Taskify," let's have multiple users but the users will be declared ahead of time, predefined.
I want five users in two different categories, one product manager and four engineers. Let's create three
different sample projects. Let's have the standard Kanban columns for the status of each task, such as "To Do,"
"In Progress," "In Review," and "Done." There will be no login for this application as this is just the very
first testing thing to ensure that our basic features are set up.
```

### 3단계: 명세 다듬기

`/speckit.clarify` 명령을 사용해 명세의 모호한 부분을 대화형으로 해결하세요. 반드시 포함되었으면 하는 구체적인 세부 사항도 함께 제공할 수 있습니다.

```bash
/speckit.clarify I want to clarify the task card details. For each task in the UI for a task card, you should be able to change the current status of the task between the different columns in the Kanban work board. You should be able to leave an unlimited number of comments for a particular card. You should be able to, from that task card, assign one of the valid users.
```

`/speckit.clarify`로 더 자세한 내용을 계속 추가해 spec을 다듬을 수 있습니다:

```bash
/speckit.clarify When you first launch Taskify, it's going to give you a list of the five users to pick from. There will be no password required. When you click on a user, you go into the main view, which displays the list of projects. When you click on a project, you open the Kanban board for that project. You're going to see the columns. You'll be able to drag and drop cards back and forth between different columns. You will see any cards that are assigned to you, the currently logged in user, in a different color from all the other ones, so you can quickly see yours. You can edit any comments that you make, but you can't edit comments that other people made. You can delete any comments that you made, but you can't delete comments anybody else made.
```

### 4단계: `/speckit.plan`으로 기술 계획 생성하기

기술 스택과 기술 요구 사항을 구체적으로 명시하세요:

```bash
/speckit.plan We are going to generate this using .NET Aspire, using Postgres as the database. The frontend should use Blazor server with drag-and-drop task boards, real-time updates. There should be a REST API created with a projects API, tasks API, and a notifications API.
```

### 5단계: Spec 검증하기

`/speckit.checklist` 명령을 사용해 명세를 검증하는 품질 체크리스트를 생성하세요:

```bash
/speckit.checklist
```

### 6단계: 작업 정의하기

`/speckit.tasks` 명령을 사용해 실행 가능한 작업 목록을 생성하세요:

```bash
/speckit.tasks
```

### 7단계: 검증하고 구현하기

구현 전에 코딩 에이전트가 `/speckit.analyze`로 spec, plan, tasks를 감사하도록 하세요:

```bash
/speckit.analyze
```

마지막으로 솔루션을 구현하세요:

```bash
/speckit.implement
```

### 8단계: 수렴하기

구현 후 `/speckit.converge` 명령을 실행하여 현재 코드베이스를 기능의 아티팩트와 비교 평가하고, 아직 만들어지지 않은 남은 작업을 새 작업으로 `tasks.md`에 추가하세요. 명령이 새 작업을 추가하면 `/speckit.implement`를 다시 실행해 이를 완료하고, 기능이 완전히 완료될 때까지 converge 단계를 반복하세요.

```bash
/speckit.converge
```

> [!TIP]
> **단계적 구현**: Taskify와 같은 대규모 프로젝트의 경우, 단계적으로 구현하는 것을 고려하세요(예: 1단계: 기본 프로젝트/작업 구조, 2단계: Kanban 기능, 3단계: 댓글 및 할당). 이렇게 하면 컨텍스트 과부하를 방지하고 각 단계에서 검증할 수 있습니다.

## 핵심 원칙

- 무엇을, 왜 만드는지 **명확히 하세요**
- 명세 단계에서는 **기술 스택에 집중하지 마세요**
- 구현 전에 명세를 **반복하고 다듬으세요**
- 코딩 시작 전에 요구 사항과 계획을 **검증하세요**
- 구현 세부 사항은 **코딩 에이전트가 처리하도록 맡기세요**

## 다음 단계

- 심층적인 안내를 위해 [전체 방법론](https://github.com/github/spec-kit/blob/main/spec-driven.md)을 읽어보세요
- 저장소에서 [더 많은 예시](https://github.com/github/spec-kit/tree/main/templates)를 확인하세요
- [GitHub의 소스 코드](https://github.com/github/spec-kit)를 살펴보세요
