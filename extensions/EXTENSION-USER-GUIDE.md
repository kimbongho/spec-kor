# 확장 기능 사용자 가이드

워크플로우를 향상시키기 위해 Spec Kit 확장 기능을 사용하는 방법에 대한 전체 가이드입니다.

## 목차

1. [소개](#소개)
2. [시작하기](#시작하기)
3. [확장 기능 찾기](#확장-기능-찾기)
4. [확장 기능 설치하기](#확장-기능-설치하기)
5. [확장 기능 사용하기](#확장-기능-사용하기)
6. [확장 기능 관리하기](#확장-기능-관리하기)
7. [설정](#설정)
8. [문제 해결](#문제-해결)
9. [모범 사례](#모범-사례)

---

## 소개

### 확장 기능이란?

확장 기능은 핵심 프레임워크를 비대하게 만들지 않으면서 Spec Kit에 새로운 명령어와 기능을 추가하는 모듈형 패키지입니다. 확장 기능을 통해 다음을 할 수 있습니다.

- 외부 도구(Jira, Linear, GitHub 등)와 **통합(Integrate)**
- 후크(hook)를 이용한 반복 작업 **자동화(Automate)**
- 팀에 맞는 워크플로우 **커스터마이즈(Customize)**
- 프로젝트 간 솔루션 **공유(Share)**

### 확장 기능을 사용하는 이유

- **깔끔한 코어**: spec-kit을 가볍고 목적에 집중된 상태로 유지
- **선택적 기능**: 필요한 것만 설치
- **커뮤니티 주도**: 누구나 확장 기능을 만들고 공유할 수 있음
- **버전 관리**: 확장 기능은 독립적으로 버전이 관리됨

---

## 시작하기

### 사전 요구 사항

- Spec Kit 버전 0.1.0 이상
- spec-kit 프로젝트(`.specify/` 폴더가 있는 디렉터리)

### 버전 확인하기

```bash
specify version
# 0.1.0 이상이 표시되어야 합니다
```

### 첫 번째 확장 기능

예시로 Jira 확장 기능을 설치해 봅시다.

```bash
# 1. 확장 기능 검색
specify extension search jira

# 2. 상세 정보 확인
specify extension info jira

# 3. 설치
specify extension add jira

# 4. 설정
vim .specify/extensions/jira/jira-config.yml

# 5. 사용
# (이제 Claude Code에서 명령어를 사용할 수 있습니다)
/speckit.jira.specstoissues
```

---

## 확장 기능 찾기

`specify extension search`는 기본적으로 커뮤니티 카탈로그를 포함하여 **활성화된 모든 카탈로그**를 동시에 검색합니다. 검색 결과에는 출처 카탈로그와 설치 상태가 함께 표시됩니다.

### 모든 확장 기능 둘러보기

```bash
specify extension search
```

활성화된 모든 카탈로그(기본적으로 default와 community)에 있는 모든 확장 기능을 보여줍니다.

### 키워드로 검색하기

```bash
# "jira" 검색
specify extension search jira

# "issue tracking" 검색
specify extension search issue
```

### 태그로 필터링하기

```bash
# 이슈 트래킹 관련 확장 기능 모두 찾기
specify extension search --tag issue-tracking

# Atlassian 도구 모두 찾기
specify extension search --tag atlassian
```

### 작성자로 필터링하기

```bash
# Stats Perform이 만든 확장 기능
specify extension search --author "Stats Perform"
```

### 검증된 것만 표시하기

```bash
# 검증된 확장 기능만 표시
specify extension search --verified
```

### 확장 기능 상세 정보 가져오기

```bash
# 상세 정보
specify extension info jira
```

다음 항목을 보여줍니다.

- 설명
- 요구 사항
- 제공되는 명령어
- 사용 가능한 후크
- 링크(문서, 저장소, 변경 이력)
- 설치 상태

---

## 확장 기능 설치하기

### 카탈로그에서 설치하기

```bash
# 이름으로 (카탈로그에서)
specify extension add jira
```

이 명령은 다음을 수행합니다.

1. GitHub에서 확장 기능 다운로드
2. 매니페스트 유효성 검사
3. 사용 중인 spec-kit 버전과의 호환성 확인
4. `.specify/extensions/jira/`에 설치
5. 코딩 에이전트에 명령어 등록
6. 설정 템플릿 생성

### URL에서 설치하기

```bash
# GitHub 릴리스에서
specify extension add <extension-name> --from https://github.com/org/spec-kit-ext/archive/refs/tags/v1.0.0.zip
```

### 로컬 디렉터리에서 설치하기 (개발용)

```bash
# 테스트 또는 개발 목적
specify extension add --dev /path/to/extension
```

### 설치 출력 예시

```text
✓ Extension installed successfully!

Jira Integration (v1.0.0)
  Create Jira Epics, Stories, and Issues from spec-kit artifacts

Provided commands:
  • speckit.jira.specstoissues - Create Jira hierarchy from spec and tasks
  • speckit.jira.discover-fields - Discover Jira custom fields for configuration
  • speckit.jira.sync-status - Sync task completion status to Jira

⚠  Configuration may be required
   Check: .specify/extensions/jira/
```

### 자동 에이전트 스킬 등록

프로젝트가 스킬 기반 통합(예: `--integration claude`, `--integration codex`)을 사용하거나 `--integration-options="--skills"`로 초기화된 경우, 확장 기능 명령어는 설치 중에 **자동으로 에이전트 스킬로 등록**됩니다. 이를 통해 [agentskills.io](https://agentskills.io) 스킬 명세를 사용하는 에이전트가 확장 기능을 발견할 수 있습니다.

```text
✓ Extension installed successfully!

Jira Integration (v1.0.0)
  ...

✓ 3 agent skill(s) auto-registered
```

확장 기능이 제거되면 이에 대응하는 스킬도 자동으로 함께 정리됩니다. 수동으로 커스터마이즈된 기존 스킬은 절대 덮어쓰지 않습니다.

---

## 확장 기능 사용하기

### 확장 기능 명령어 사용하기

확장 기능은 코딩 에이전트(Claude Code)에 표시되는 명령어를 추가합니다.

```text
# Claude Code에서
> /speckit.jira.specstoissues

# 또는 네임스페이스가 지정된 별칭 사용 (제공되는 경우)
> /speckit.jira.sync
```

### 확장 기능 설정

대부분의 확장 기능은 설정이 필요합니다.

```bash
# 1. 설정 파일 찾기
ls .specify/extensions/jira/

# 2. 템플릿을 설정 파일로 복사
cp .specify/extensions/jira/jira-config.template.yml \
   .specify/extensions/jira/jira-config.yml

# 3. 설정 편집
vim .specify/extensions/jira/jira-config.yml

# 4. 확장 기능 사용
# (이제 설정에 맞게 명령어가 동작합니다)
```

### 확장 기능 후크

일부 확장 기능은 핵심 명령어 실행 후 동작하는 후크를 제공합니다.

**예시**: Jira 확장 기능은 `/speckit.tasks`에 후크를 걸어 둡니다

```text
# 핵심 명령어 실행
> /speckit.tasks

# 출력에 포함되는 내용:
## Extension Hooks

**Optional Hook**: jira
Command: `/speckit.jira.specstoissues`
Description: Automatically create Jira hierarchy after task generation

Prompt: Create Jira issues from tasks?
To execute: `/speckit.jira.specstoissues`
```

그런 다음 후크를 실행할지 건너뛸지 선택할 수 있습니다.

---

## 확장 기능 관리하기

### 설치된 확장 기능 목록 보기

```bash
specify extension list
```

출력 예시:

```text
Installed Extensions:

  ✓ Jira Integration (v1.0.0)
     Create Jira Epics, Stories, and Issues from spec-kit artifacts
     Commands: 3 | Hooks: 1 | Status: Enabled
```

### 확장 기능 업데이트하기

```bash
# 업데이트 확인 (모든 확장 기능)
specify extension update

# 특정 확장 기능 업데이트
specify extension update jira
```

출력 예시:

```text
🔄 Checking for updates...

Updates available:

  • jira: 1.0.0 → 1.1.0

Update these extensions? [y/N]:
```

### 확장 기능 임시 비활성화하기

```bash
# 제거하지 않고 비활성화
specify extension disable jira

✓ Extension 'jira' disabled

Commands will no longer be available. Hooks will not execute.
To re-enable: specify extension enable jira
```

### 확장 기능 다시 활성화하기

```bash
specify extension enable jira

✓ Extension 'jira' enabled
```

### 확장 기능 제거하기

```bash
# 확장 기능 제거 (확인 절차 포함)
specify extension remove jira

# 제거 시 설정 유지
specify extension remove jira --keep-config

# 강제 제거 (확인 없이)
specify extension remove jira --force
```

---

## 설정

### 설정 파일

확장 기능은 여러 설정 파일을 가질 수 있습니다.

```text
.specify/extensions/jira/
├── jira-config.yml           # 메인 설정 (버전 관리 대상)
├── jira-config.local.yml     # 로컬 재정의 (gitignore 대상)
└── jira-config.template.yml  # 템플릿 (참고용)
```

### 설정 계층

설정은 다음 순서로 병합됩니다(마지막이 가장 높은 우선순위).

1. **확장 기능 기본값** (`extension.yml`에서)
2. **프로젝트 설정** (`jira-config.yml`)
3. **로컬 재정의** (`jira-config.local.yml`)
4. **환경 변수** (`SPECKIT_JIRA_*`)

### 예시: Jira 설정

**프로젝트 설정** (`.specify/extensions/jira/jira-config.yml`):

```yaml
project:
  key: "MSATS"

defaults:
  epic:
    labels: ["spec-driven"]
```

**로컬 재정의** (`.specify/extensions/jira/jira-config.local.yml`):

```yaml
project:
  key: "MYTEST"  # 로컬 개발용 재정의
```

**환경 변수**:

```bash
export SPECKIT_JIRA_PROJECT_KEY="DEVTEST"
```

최종적으로 결정되는 설정 값은 환경 변수의 `DEVTEST`를 사용합니다.

### 프로젝트 전체 확장 기능 설정

파일: `.specify/extensions.yml`

```yaml
# 이 프로젝트에 설치된 확장 기능
installed:
  - jira
  - linear

# 전역 설정
settings:
  auto_execute_hooks: true

# 후크 설정
# 사용 가능한 이벤트: before_specify, after_specify, before_plan, after_plan,
#                   before_tasks, after_tasks, before_implement, after_implement,
#                   before_analyze, after_analyze, before_checklist, after_checklist,
#                   before_clarify, after_clarify, before_constitution, after_constitution,
#                   before_taskstoissues, after_taskstoissues
hooks:
  after_tasks:
    - extension: jira
      command: speckit.jira.specstoissues
      enabled: true
      optional: true
      prompt: "Create Jira issues from tasks?"
```

### 핵심 환경 변수

확장 기능별 환경 변수(`SPECKIT_{EXT_ID}_*`) 외에도, spec-kit은 다음과 같은 핵심 환경 변수를 지원합니다.

| 변수 | 설명 | 기본값 |
|----------|-------------|---------|
| `SPECKIT_CATALOG_URL`       | 하나의 URL로 전체 카탈로그 스택을 재정의 (하위 호환용) | 내장 기본 스택 |
| `GH_TOKEN` / `GITHUB_TOKEN` | GitHub 호스팅 URL(`raw.githubusercontent.com`, `github.com`, `api.github.com`, `codeload.github.com`)에 대한 인증 요청용 GitHub 토큰. 카탈로그 JSON이나 확장 기능 ZIP이 비공개(private) GitHub 저장소에 호스팅된 경우 필요합니다. | 없음 |

#### 예시: 테스트용 커스텀 카탈로그 사용하기

```bash
# 로컬 또는 대체 카탈로그를 가리키도록 설정 (전체 스택을 대체)
export SPECKIT_CATALOG_URL="http://localhost:8000/catalog.json"

# 또는 스테이징 카탈로그 사용
export SPECKIT_CATALOG_URL="https://example.com/staging/catalog.json"
```

#### 예시: 비공개 GitHub 호스팅 카탈로그 사용하기

```bash
# 토큰으로 인증 (gh CLI, PAT, 또는 CI에서의 GITHUB_TOKEN)
export GITHUB_TOKEN=$(gh auth token)

# `specify extension catalog add`로 추가한 비공개 카탈로그 검색
specify extension search jira

# 비공개 카탈로그에서 설치
specify extension add jira-sync
```

토큰은 GitHub 도메인을 대상으로 하는 요청에 자동으로 첨부됩니다. GitHub가 아닌 카탈로그 URL은 항상 인증 정보 없이 조회됩니다.

---

## 확장 기능 카탈로그

Spec Kit은 여러 카탈로그를 동시에 검색하는 순서가 있는 목록인 **카탈로그 스택**을 사용합니다. 기본적으로 두 개의 카탈로그가 활성화되어 있습니다.

| 우선순위 | 카탈로그 | 설치 허용 여부 | 용도 |
|----------|---------|-----------------|---------|
| 1 | `catalog.json` (default) | ✅ 예 | 설치 가능한 엄선된(curated) 확장 기능 |
| 2 | `catalog.community.json` (community) | ❌ 아니요 (탐색 전용) | 커뮤니티 확장 기능 둘러보기 |

### 활성화된 카탈로그 목록 보기

```bash
specify extension catalog list
```

### CLI로 카탈로그 관리하기

`--help`를 사용하면 주요 카탈로그 관리 명령어를 확인할 수 있습니다.

```text
specify extension catalog --help

 Usage: specify extension catalog [OPTIONS] COMMAND [ARGS]...

 Manage extension catalogs
╭─ Options ────────────────────────────────────────────────────────────────────────╮
│ --help          Show this message and exit.                                      │
╰──────────────────────────────────────────────────────────────────────────────────╯
╭─ Commands ───────────────────────────────────────────────────────────────────────╮
│ list     List all active extension catalogs.                                     │
│ add      Add a catalog to .specify/extension-catalogs.yml.                       │
│ remove   Remove a catalog from .specify/extension-catalogs.yml.                  │
╰──────────────────────────────────────────────────────────────────────────────────╯
```

### 카탈로그 추가하기 (프로젝트 범위)

```bash
# 설치를 허용하는 내부 카탈로그 추가
specify extension catalog add \
  --name "internal" \
  --priority 2 \
  --install-allowed \
  https://internal.company.com/spec-kit/catalog.json

# 탐색 전용 카탈로그 추가
specify extension catalog add \
  --name "partner" \
  --priority 5 \
  https://partner.example.com/spec-kit/catalog.json
```

이 명령은 `.specify/extension-catalogs.yml`을 생성하거나 갱신합니다.

### 카탈로그 제거하기

```bash
specify extension catalog remove internal
```

### 수동 설정 파일

`.specify/extension-catalogs.yml`을 직접 편집할 수도 있습니다.

```yaml
catalogs:
  - name: "default"
    url: "https://raw.githubusercontent.com/github/spec-kit/main/extensions/catalog.json"
    priority: 1
    install_allowed: true
    description: "Built-in catalog of installable extensions"

  - name: "internal"
    url: "https://internal.company.com/spec-kit/catalog.json"
    priority: 2
    install_allowed: true
    description: "Internal company extensions"

  - name: "community"
    url: "https://raw.githubusercontent.com/github/spec-kit/main/extensions/catalog.community.json"
    priority: 3
    install_allowed: false
    description: "Community-contributed extensions (discovery only)"
```

사용자 수준의 동등한 설정 파일은 `~/.specify/extension-catalogs.yml`에 있습니다. 프로젝트 수준 설정에 하나 이상의 카탈로그 항목이 있으면 이 설정이 완전히 우선 적용됩니다. `catalogs: []`처럼 목록이 비어 있으면 내장 기본값으로 대체됩니다.

## 조직 카탈로그 커스터마이즈

### 카탈로그를 커스터마이즈하는 이유

조직은 다음과 같은 목적으로 카탈로그를 커스터마이즈합니다.

- **사용 가능한 확장 기능 통제** - 팀이 설치할 수 있는 확장 기능을 엄선
- **비공개 확장 기능 호스팅** - 공개되어서는 안 되는 내부 도구
- **컴플라이언스에 맞게 커스터마이즈** - 보안/감사 요구 사항 충족
- **에어갭(air-gapped) 환경 지원** - 인터넷 연결 없이 동작

### 커스텀 카탈로그 설정하기

#### 1. 카탈로그 파일 만들기

확장 기능 정보를 담은 `catalog.json` 파일을 만듭니다.

```json
{
  "schema_version": "1.0",
  "updated_at": "2026-02-03T00:00:00Z",
  "catalog_url": "https://your-org.com/spec-kit/catalog.json",
  "extensions": {
    "jira": {
      "name": "Jira Integration",
      "id": "jira",
      "description": "Create Jira issues from spec-kit artifacts",
      "author": "Your Organization",
      "version": "2.1.0",
      "download_url": "https://github.com/your-org/spec-kit-jira/archive/refs/tags/v2.1.0.zip",
      "repository": "https://github.com/your-org/spec-kit-jira",
      "license": "MIT",
      "requires": {
        "speckit_version": ">=0.1.0",
        "tools": [
          {"name": "atlassian-mcp-server", "required": true}
        ]
      },
      "provides": {
        "commands": 3,
        "hooks": 1
      },
      "tags": ["jira", "atlassian", "issue-tracking"],
      "verified": true
    },
    "internal-tool": {
      "name": "Internal Tool Integration",
      "id": "internal-tool",
      "description": "Connect to internal company systems",
      "author": "Your Organization",
      "version": "1.0.0",
      "download_url": "https://internal.your-org.com/extensions/internal-tool-1.0.0.zip",
      "repository": "https://github.internal.your-org.com/spec-kit-internal",
      "license": "Proprietary",
      "requires": {
        "speckit_version": ">=0.1.0"
      },
      "provides": {
        "commands": 2
      },
      "tags": ["internal", "proprietary"],
      "verified": true
    }
  }
}
```

#### 2. 카탈로그 호스팅하기

카탈로그를 호스팅하는 방법에는 다음과 같은 선택지가 있습니다.

| 방법 | URL 예시 | 사용 사례 |
| ------ | ----------- | -------- |
| GitHub Pages | `https://your-org.github.io/spec-kit-catalog/catalog.json` | 공개 또는 조직 내 공개 |
| 내부 웹 서버 | `https://internal.company.com/spec-kit/catalog.json` | 사내 네트워크 |
| S3/클라우드 스토리지 | `https://s3.amazonaws.com/your-bucket/catalog.json` | 클라우드 기반 팀 |
| 로컬 파일 서버 | `http://localhost:8000/catalog.json` | 개발/테스트 |

**보안 요구 사항**: URL은 (테스트용 `localhost`를 제외하고) HTTPS를 사용해야 합니다.

#### 3. 환경 설정하기

##### 옵션 A: 카탈로그 스택 설정 파일 (권장)

프로젝트의 `.specify/extension-catalogs.yml`에 추가합니다.

```yaml
catalogs:
  - name: "my-org"
    url: "https://your-org.com/spec-kit/catalog.json"
    priority: 1
    install_allowed: true
```

또는 CLI를 사용합니다.

```bash
specify extension catalog add \
  --name "my-org" \
  --install-allowed \
  https://your-org.com/spec-kit/catalog.json
```

##### 옵션 B: 환경 변수 (CI/CD, 단일 카탈로그에 권장)

```bash
# ~/.bashrc, ~/.zshrc 또는 CI 파이프라인에서
export SPECKIT_CATALOG_URL="https://your-org.com/spec-kit/catalog.json"
```

#### 4. 설정 확인하기

```bash
# 활성화된 카탈로그 목록 보기
specify extension catalog list

# 이제 검색 결과에 사용자 카탈로그의 확장 기능이 표시되어야 합니다
specify extension search

# 카탈로그에서 설치
specify extension add jira
```

### 카탈로그 JSON 스키마

각 확장 기능 항목에 필요한 필드는 다음과 같습니다.

| 필드 | 타입 | 필수 여부 | 설명 |
| ----- | ---- | -------- | ----------- |
| `name` | string | 예 | 사람이 읽을 수 있는 이름 |
| `id` | string | 예 | 고유 식별자 (소문자, 하이픈) |
| `version` | string | 예 | 시맨틱 버전 (X.Y.Z) |
| `download_url` | string | 예 | ZIP 아카이브 URL |
| `repository` | string | 예 | 소스 코드 URL |
| `description` | string | 아니요 | 간단한 설명 |
| `author` | string | 아니요 | 작성자/조직 |
| `license` | string | 아니요 | SPDX 라이선스 식별자 |
| `requires.speckit_version` | string | 아니요 | 버전 제약 조건 |
| `requires.tools` | array | 아니요 | 필요한 외부 도구 |
| `provides.commands` | number | 아니요 | 명령어 수 |
| `provides.hooks` | number | 아니요 | 후크 수 |
| `tags` | array | 아니요 | 검색 태그 |
| `verified` | boolean | 아니요 | 검증 상태 |

### 사용 사례

#### 비공개/내부 확장 기능

내부 시스템과 연동되는 독점(proprietary) 확장 기능을 호스팅합니다.

```json
{
  "internal-auth": {
    "name": "Internal SSO Integration",
    "download_url": "https://artifactory.company.com/spec-kit/internal-auth-1.0.0.zip",
    "verified": true
  }
}
```

#### 엄선된 팀 카탈로그

팀이 설치할 수 있는 확장 기능을 제한합니다.

```json
{
  "extensions": {
    "jira": { "..." },
    "github": { "..." }
  }
}
```

`specify extension search`에는 `jira`와 `github`만 표시됩니다.

#### 에어갭 환경

인터넷에 연결되지 않은 네트워크의 경우:

1. 확장 기능 ZIP을 내부 파일 서버에 다운로드
2. 내부 URL을 가리키는 카탈로그 생성
3. 내부 웹 서버에 카탈로그 호스팅

```json
{
  "jira": {
    "download_url": "https://files.internal/spec-kit/jira-2.1.0.zip"
  }
}
```

#### 개발/테스트

게시하기 전에 새 확장 기능을 테스트합니다.

```bash
# 로컬 서버 시작
python -m http.server 8000 --directory ./my-catalog/

# spec-kit이 로컬 카탈로그를 가리키도록 설정
export SPECKIT_CATALOG_URL="http://localhost:8000/catalog.json"

# 설치 테스트
specify extension add my-new-extension
```

### 직접 설치와 함께 사용하기

`--from`을 사용하면 카탈로그에 없는 확장 기능도 여전히 설치할 수 있습니다.

```bash
# 카탈로그에서
specify extension add jira

# 직접 URL (카탈로그를 건너뜀)
specify extension add <extension-name> --from https://github.com/someone/spec-kit-ext/archive/v1.0.0.zip

# 로컬 개발
specify extension add --dev /path/to/extension
```

**참고**: 직접 URL 설치는 설정된 카탈로그에서 온 것이 아니므로 보안 경고가 표시됩니다.

---

## 문제 해결

### 확장 기능을 찾을 수 없음

**오류**: `Extension 'jira' not found in catalog

**해결 방법**:

1. 철자 확인: `specify extension search jira`
2. 카탈로그 새로고침: `specify extension search --help`
3. 인터넷 연결 확인
4. 아직 게시되지 않은 확장 기능일 수 있음

### 설정을 찾을 수 없음

**오류**: `Jira configuration not found`

**해결 방법**:

1. 확장 기능이 설치되어 있는지 확인: `specify extension list`
2. 템플릿으로부터 설정 파일 생성:

   ```bash
   cp .specify/extensions/jira/jira-config.template.yml \
      .specify/extensions/jira/jira-config.yml
   ```

3. 확장 기능 재설치: `specify extension remove jira && specify extension add jira`

### 명령어를 사용할 수 없음

**문제**: 코딩 에이전트에 확장 기능 명령어가 표시되지 않음

**해결 방법**:

1. 확장 기능이 활성화되어 있는지 확인: `specify extension list`
2. 코딩 에이전트(Claude Code) 재시작
3. 명령어 파일이 존재하는지 확인:

   ```bash
   ls .claude/commands/speckit.jira.*.md
   ```

4. 확장 기능 재설치

### 호환되지 않는 버전

**오류**: `Extension requires spec-kit >=0.2.0, but you have 0.1.0`

**해결 방법**:

1. spec-kit 업그레이드:

   ```bash
   uv tool upgrade specify-cli
   ```

2. 이전 버전의 확장 기능 설치:

   ```bash
   specify extension add <extension-name> --from https://github.com/org/ext/archive/v1.0.0.zip
   ```

### MCP 도구를 사용할 수 없음

**오류**: `Tool 'jira-mcp-server/epic_create' not found`

**해결 방법**:

1. MCP 서버가 설치되어 있는지 확인
2. 코딩 에이전트의 MCP 설정 확인
3. 코딩 에이전트 재시작
4. 확장 기능 요구 사항 확인: `specify extension info jira`

### 권한 거부

**오류**: Jira 접근 시 `Permission denied`

**해결 방법**:

1. MCP 서버 설정의 Jira 자격 증명 확인
2. Jira 프로젝트 권한 확인
3. MCP 서버 연결을 독립적으로 테스트

---

## 모범 사례

### 1. 버전 관리

**커밋해야 하는 것**:

- `.specify/extensions.yml` (프로젝트 확장 기능 설정)
- `.specify/extensions/*/jira-config.yml` (프로젝트 설정)

**커밋하면 안 되는 것**:

- `.specify/extensions/.cache/` (카탈로그 캐시)
- `.specify/extensions/.backup/` (설정 백업)
- `.specify/extensions/*/*.local.yml` (로컬 재정의)
- `.specify/extensions/.registry` (설치 상태)

`.gitignore`에 추가:

```gitignore
.specify/extensions/.cache/
.specify/extensions/.backup/
.specify/extensions/*/*.local.yml
.specify/extensions/.registry
```

### 2. 팀 워크플로우

**팀을 위한 권장 사항**:

1. 사용할 확장 기능에 대해 합의
2. 확장 기능 설정을 커밋
3. README에 확장 기능 사용법 문서화
4. 확장 기능을 함께 최신 상태로 유지

**README 섹션 예시**:

```markdown
## Extensions

This project uses:
- **jira** (v1.0.0) - Jira integration
  - Config: `.specify/extensions/jira/jira-config.yml`
  - Requires: jira-mcp-server

To install: `specify extension add jira`
```

### 3. 로컬 개발

개발 시에는 로컬 설정을 사용합니다.

```yaml
# .specify/extensions/jira/jira-config.local.yml
project:
  key: "DEVTEST"  # 테스트용 프로젝트

defaults:
  task:
    custom_fields:
      customfield_10002: 1  # 테스트용으로 낮은 스토리 포인트
```

### 4. 환경별 설정

CI/CD에는 환경 변수를 사용합니다.

```bash
# .github/workflows/deploy.yml
env:
  SPECKIT_JIRA_PROJECT_KEY: ${{ secrets.JIRA_PROJECT }}

- name: Create Jira Issues
  run: specify extension add jira && ...
```

### 5. 확장 기능 업데이트

**정기적으로 업데이트를 확인하세요**:

```bash
# 매주 또는 주요 릴리스 전
specify extension update
```

**안정성을 위해 버전을 고정하세요**:

```yaml
# .specify/extensions.yml
installed:
  - id: jira
    version: "1.0.0"  # 특정 버전으로 고정
```

### 6. 최소한의 확장 기능

실제로 사용하는 확장 기능만 설치하세요.

- 복잡성 감소
- 명령어 로딩 속도 향상
- 설정 부담 감소

### 7. 문서화

프로젝트 내에 확장 기능 사용법을 문서화하세요.

```markdown
# PROJECT.md

## Working with Jira

After creating tasks, sync to Jira:
1. Run `/speckit.tasks` to generate tasks
2. Run `/speckit.jira.specstoissues` to create Jira issues
3. Run `/speckit.jira.sync-status` to update status
```

---

## FAQ

### Q: 여러 확장 기능을 동시에 사용할 수 있나요?

**A**: 네! 확장 기능은 함께 동작하도록 설계되어 있습니다. 필요한 만큼 얼마든지 설치하세요.

### Q: 확장 기능이 spec-kit의 속도를 저하시키나요?

**A**: 아니요. 확장 기능은 필요할 때 로드되며, 해당 명령어를 사용할 때만 동작합니다.

### Q: 비공개 확장 기능을 만들 수 있나요?

**A**: 네. `--dev` 또는 `--from`으로 설치하고 비공개로 유지하면 됩니다. 공개 카탈로그 등록은 선택 사항입니다.

### Q: 확장 기능이 안전한지 어떻게 알 수 있나요?

**A**: ✓ Verified 배지를 확인하세요. 검증된 확장 기능은 메인테이너의 검토를 거친 것입니다. 설치하기 전에는 항상 확장 기능 코드를 직접 검토하세요.

### Q: 확장 기능이 spec-kit 코어를 수정할 수 있나요?

**A**: 아니요. 확장 기능은 명령어와 후크만 추가할 수 있습니다. 핵심 기능을 수정할 수는 없습니다.

### Q: 두 확장 기능의 명령어 이름이 같으면 어떻게 되나요?

**A**: 확장 기능은 네임스페이스가 지정된 명령어(`speckit.{extension}.{command}`)를 사용하므로 충돌은 매우 드뭅니다. 충돌이 발생하면 확장 기능 시스템이 경고를 표시합니다.

### Q: 기존 확장 기능에 기여할 수 있나요?

**A**: 네! 대부분의 확장 기능은 오픈 소스입니다. `specify extension info {extension}`에서 저장소 링크를 확인하세요.

### Q: 확장 기능 버그는 어떻게 신고하나요?

**A**: (`specify extension info`에 표시되는) 확장 기능의 저장소로 이동해 이슈를 생성하세요.

### Q: 확장 기능은 오프라인에서도 동작하나요?

**A**: 설치된 후에는 확장 기능이 오프라인에서도 동작합니다. 다만 일부 확장 기능은 기능 수행을 위해 인터넷이 필요할 수 있습니다(예: Jira는 Jira API 접근이 필요).

### Q: 확장 기능 설정은 어떻게 백업하나요?

**A**: 확장 기능 설정은 `.specify/extensions/{extension}/`에 있습니다. 이 디렉터리를 백업하거나 설정을 git에 커밋하세요.

---

## 지원

- **확장 기능 관련 문제**: 확장 기능 저장소에 신고 (`specify extension info` 참고)
- **Spec Kit 관련 문제**: <https://github.com/statsperform/spec-kit/issues>
- **확장 기능 카탈로그**: <https://github.com/statsperform/spec-kit/tree/main/extensions>
- **문서**: EXTENSION-DEVELOPMENT-GUIDE.md 및 EXTENSION-PUBLISHING-GUIDE.md 참고

---

*최종 업데이트: 2026-01-28*
*Spec Kit 버전: 0.1.0*
