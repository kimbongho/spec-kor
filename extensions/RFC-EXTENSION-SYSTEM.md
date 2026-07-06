# RFC: Spec Kit 확장 시스템

**상태**: 구현됨
**작성자**: Stats Perform Engineering
**작성일**: 2026-01-28
**수정일**: 2026-03-11

---

## 목차

1. [개요](#개요)
2. [동기](#동기)
3. [설계 원칙](#설계-원칙)
4. [아키텍처 개요](#아키텍처-개요)
5. [확장 매니페스트 명세](#확장-매니페스트-명세)
6. [확장 라이프사이클](#확장-라이프사이클)
7. [명령어 등록](#명령어-등록)
8. [설정 관리](#설정-관리)
9. [훅 시스템](#훅-시스템)
10. [확장 검색 및 카탈로그](#확장-검색-및-카탈로그)
11. [CLI 명령어](#cli-명령어)
12. [호환성 및 버전 관리](#호환성-및-버전-관리)
13. [보안 고려사항](#보안-고려사항)
14. [마이그레이션 전략](#마이그레이션-전략)
15. [구현 단계](#구현-단계)
16. [해결된 질문](#해결된-질문)
17. [미해결 질문 (남은 사항)](#미해결-질문-남은-사항)
18. [부록](#부록)

---

## 개요

Spec Kit에 확장 시스템을 도입하여, 핵심 프레임워크를 비대하게 만들지 않으면서 외부 도구(Jira, Linear, Azure DevOps 등)와 모듈식으로 연동할 수 있도록 한다. 확장 기능은 선언적 매니페스트를 갖춘 독립적인 패키지로 `.specify/extensions/`에 설치되며, 개별적으로 버전 관리되고 중앙 카탈로그를 통해 검색 가능하다.

---

## 동기

### 현재 문제점

1. **모놀리식 성장**: Jira 연동을 core spec-kit에 추가하면 다음과 같은 문제가 발생한다:
   - 모든 사용자에게 영향을 미치는 대규모 설정 파일
   - 모든 사용자가 Jira MCP 서버에 의존하게 됨
   - 기능이 누적될수록 늘어나는 머지 충돌

2. **제한된 유연성**: 조직마다 사용하는 도구가 다르다:
   - GitHub Issues vs Jira vs Linear vs Azure DevOps
   - 사내 커스텀 도구
   - 비대해지지 않고 모든 도구를 지원할 방법이 없음

3. **유지보수 부담**: 연동을 추가할 때마다 다음이 늘어난다:
   - 문서화 복잡도
   - 테스트 매트릭스 확장
   - 브레이킹 체인지 발생 범위

4. **커뮤니티 마찰**: 외부 기여자가 core 저장소의 PR 승인과 릴리스 주기 없이는 연동 기능을 쉽게 추가할 수 없다.

### 목표

1. **모듈성**: core spec-kit는 가볍게 유지하고, 확장 기능은 선택적으로 설치
2. **확장성**: 새로운 연동 기능을 만들기 위한 명확한 API 제공
3. **독립성**: 확장 기능은 core와 별개로 버전 관리 및 릴리스
4. **검색 용이성**: 확장 기능을 찾기 위한 중앙 카탈로그
5. **안전성**: 검증, 호환성 확인, 샌드박싱

---

## 설계 원칙

### 1. 설정보다 관례(Convention Over Configuration)

- 표준 디렉터리 구조 (`.specify/extensions/{name}/`)
- 선언적 매니페스트 (`extension.yml`)
- 예측 가능한 명령어 명명 규칙 (`speckit.{extension}.{command}`)

### 2. 안전한 기본 동작(Fail-Safe Defaults)

- 확장 기능이 없으면 우아하게 저하됨 (훅 건너뜀)
- 잘못된 확장 기능은 경고만 표시하고 core 기능을 손상시키지 않음
- 확장 기능 오류는 core 동작과 분리됨

### 3. 하위 호환성

- core 명령어는 변경되지 않음
- 확장 기능은 추가적일 뿐 (core 수정 없음)
- 기존 프로젝트는 확장 기능 없이도 동작함

### 4. 개발자 경험

- 간단한 설치: `specify extension add jira`
- 호환성 문제에 대한 명확한 오류 메시지
- 확장 기능 테스트를 위한 로컬 개발 모드

### 5. 보안 우선

- 확장 기능은 AI 에이전트와 동일한 컨텍스트에서 실행됨 (신뢰 경계)
- 매니페스트 검증으로 악성 코드 방지
- 공식 확장 기능에 대한 서명 검증(추후 예정)

---

## 아키텍처 개요

### 디렉터리 구조

```text
project/
├── .specify/
│   ├── scripts/                 # Core scripts (unchanged)
│   ├── templates/               # Core templates (unchanged)
│   ├── memory/                  # Session memory
│   ├── extensions/              # Extensions directory (NEW)
│   │   ├── .registry            # Installed extensions metadata (NEW)
│   │   ├── jira/                # Jira extension
│   │   │   ├── extension.yml    # Manifest
│   │   │   ├── jira-config.yml  # Extension config
│   │   │   ├── commands/        # Command files
│   │   │   ├── scripts/         # Helper scripts
│   │   │   └── docs/            # Documentation
│   │   └── linear/              # Linear extension (example)
│   └── extensions.yml           # Project extension configuration (NEW)
└── .gitignore                   # Ignore local extension configs
```

### 컴포넌트 다이어그램

```text
┌─────────────────────────────────────────────────────────┐
│                    Spec Kit Core                        │
│  ┌──────────────────────────────────────────────────┐   │
│  │  CLI (specify)                                   │   │
│  │  - init, check                                   │   │
│  │  - extension add/remove/list/update  ← NEW       │   │
│  └──────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────┐   │
│  │  Extension Manager  ← NEW                        │   │
│  │  - Discovery, Installation, Validation           │   │
│  │  - Command Registration, Hook Execution          │   │
│  └──────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────┐   │
│  │  Core Commands                                   │   │
│  │  - /speckit.specify                              │   │
│  │  - /speckit.tasks                                │   │
│  │  - /speckit.implement                            │   │
│  └─────────┬────────────────────────────────────────┘   │
└────────────┼────────────────────────────────────────────┘
             │ Hook Points (after_tasks, after_implement)
             ↓
┌─────────────────────────────────────────────────────────┐
│                    Extensions                           │
│  ┌──────────────────────────────────────────────────┐   │
│  │  Jira Extension                                  │   │
│  │  - /speckit.jira.specstoissues                   │   │
│  │  - /speckit.jira.discover-fields                 │   │
│  └──────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────┐   │
│  │  Linear Extension                                │   │
│  │  - /speckit.linear.sync                          │   │
│  └──────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────┘
             │ Calls external tools
             ↓
┌─────────────────────────────────────────────────────────┐
│                    External Tools                       │
│  - Jira MCP Server                                      │
│  - Linear API                                           │
│  - GitHub API                                           │
└─────────────────────────────────────────────────────────┘
```

---

## 확장 매니페스트 명세

### 스키마: `extension.yml`

```yaml
# Extension Manifest Schema v1.0
# All extensions MUST include this file at root

# Schema version for compatibility
schema_version: "1.0"

# Extension metadata (REQUIRED)
extension:
  id: "jira"                    # Unique identifier (lowercase, alphanumeric, hyphens)
  name: "Jira Integration"      # Human-readable name
  version: "1.0.0"              # Semantic version
  description: "Create Jira Epics, Stories, and Issues from spec-kit artifacts"
  author: "Stats Perform"       # Author/organization
  repository: "https://github.com/statsperform/spec-kit-jira"
  license: "MIT"                # SPDX license identifier
  homepage: "https://github.com/statsperform/spec-kit-jira/blob/main/README.md"

# Compatibility requirements (REQUIRED)
requires:
  # Spec-kit version (semantic version range)
  speckit_version: ">=0.1.0,<2.0.0"

  # External tools required by extension
  tools:
    - name: "jira-mcp-server"
      required: true
      version: ">=1.0.0"          # Optional: version constraint
      description: "Jira MCP server for API access"
      install_url: "https://github.com/your-org/jira-mcp-server"
      check_command: "jira --version"  # Optional: CLI command to verify

  # Core spec-kit commands this extension depends on
  commands:
    - "speckit.tasks"             # Extension needs tasks command

  # Core scripts required
  scripts:
    - "check-prerequisites.sh"

# What this extension provides (REQUIRED)
provides:
  # Commands added to AI agent
  commands:
    - name: "speckit.jira.specstoissues"
      file: "commands/specstoissues.md"
      description: "Create Jira hierarchy from spec and tasks"
      aliases: ["speckit.jira.sync"]  # Alternate names

    - name: "speckit.jira.discover-fields"
      file: "commands/discover-fields.md"
      description: "Discover Jira custom fields for configuration"

    - name: "speckit.jira.sync-status"
      file: "commands/sync-status.md"
      description: "Sync task completion status to Jira"

  # Configuration files
  config:
    - name: "jira-config.yml"
      template: "jira-config.template.yml"
      description: "Jira integration configuration"
      required: true              # User must configure before use

  # Helper scripts
  scripts:
    - name: "parse-jira-config.sh"
      file: "scripts/parse-jira-config.sh"
      description: "Parse jira-config.yml to JSON"
      executable: true            # Make executable on install

# Extension configuration defaults (OPTIONAL)
defaults:
  project:
    key: null                     # No default, user must configure
  hierarchy:
    issue_type: "subtask"
  update_behavior:
    mode: "update"
    sync_completion: true

# Configuration schema for validation (OPTIONAL)
config_schema:
  type: "object"
  required: ["project"]
  properties:
    project:
      type: "object"
      required: ["key"]
      properties:
        key:
          type: "string"
          pattern: "^[A-Z]{2,10}$"
          description: "Jira project key (e.g., MSATS)"

# Integration hooks (OPTIONAL)
hooks:
  # Hook fired after /speckit.tasks completes
  after_tasks:
    command: "speckit.jira.specstoissues"
    optional: true
    prompt: "Create Jira issues from tasks?"
    description: "Automatically create Jira hierarchy after task generation"

  # Hook fired after /speckit.implement completes
  after_implement:
    command: "speckit.jira.sync-status"
    optional: true
    prompt: "Sync completion status to Jira?"

# Tags for discovery (OPTIONAL)
tags:
  - "issue-tracking"
  - "jira"
  - "atlassian"
  - "project-management"

# Changelog URL (OPTIONAL)
changelog: "https://github.com/statsperform/spec-kit-jira/blob/main/CHANGELOG.md"

# Support information (OPTIONAL)
support:
  documentation: "https://github.com/statsperform/spec-kit-jira/blob/main/docs/"
  issues: "https://github.com/statsperform/spec-kit-jira/issues"
  discussions: "https://github.com/statsperform/spec-kit-jira/discussions"
  email: "support@statsperform.com"
```

### 검증 규칙

1. `schema_version`, `extension`, `requires`, `provides`를 **반드시 포함해야 한다**
2. `version`은 시맨틱 버저닝을 **반드시 따라야 한다**
3. `id`는 **반드시 고유해야 한다** (다른 확장 기능과 충돌 금지)
4. 모든 외부 도구 의존성을 **반드시 선언해야 한다**
5. 확장 기능이 설정을 사용하는 경우 `config_schema`를 **포함하는 것이 좋다**
6. `support` 정보를 **포함하는 것이 좋다**
7. 명령어 `file` 경로는 확장 기능 루트 기준 상대 경로**여야 한다**
8. 훅 `command` 이름은 `provides.commands`의 명령어와 **일치해야 한다**

---

## 확장 라이프사이클

### 1. 검색(Discovery)

```bash
specify extension search jira
# Searches catalog for extensions matching "jira"
```

**과정:**

1. GitHub에서 확장 기능 카탈로그를 가져온다
2. 검색어(이름, 태그, 설명)로 필터링한다
3. 메타데이터와 함께 결과를 표시한다

### 2. 설치

```bash
specify extension add jira
```

**과정:**

1. **확인(Resolve)**: 카탈로그에서 확장 기능을 조회한다
2. **다운로드**: 확장 기능 패키지를 가져온다 (GitHub 릴리스의 ZIP)
3. **검증(Validate)**: 매니페스트 스키마와 호환성을 확인한다
4. **압축 해제(Extract)**: `.specify/extensions/jira/`에 압축을 푼다
5. **설정(Configure)**: 설정 템플릿을 복사한다
6. **등록(Register)**: AI 에이전트 설정에 명령어를 추가한다
7. **기록(Record)**: `.specify/extensions/.registry`를 갱신한다

**레지스트리 형식** (`.specify/extensions/.registry`):

```json
{
  "schema_version": "1.0",
  "extensions": {
    "jira": {
      "version": "1.0.0",
      "installed_at": "2026-01-28T14:30:00Z",
      "source": "catalog",
      "manifest_hash": "sha256:abc123...",
      "enabled": true,
      "priority": 10
    }
  }
}
```

**Priority 필드**: 확장 기능은 `priority`(우선순위) 값으로 정렬된다 (낮을수록 우선순위가 높음). 기본값은 10이다. 여러 확장 기능이 동일한 템플릿을 제공할 때 템플릿 해석(resolution)에 사용된다.

### 3. 설정

```bash
# User edits extension config
vim .specify/extensions/jira/jira-config.yml
```

**설정 탐색 순서:**

1. 확장 기능 기본값 (`extension.yml` → `defaults`)
2. 프로젝트 설정 (`jira-config.yml`)
3. 로컬 오버라이드 (`jira-config.local.yml` - gitignore 대상)
4. 환경 변수 (`SPECKIT_JIRA_*`)

### 4. 사용

```bash
claude
> /speckit.jira.specstoissues
```

**명령어 해석 과정:**

1. AI 에이전트가 `.claude/commands/speckit.jira.specstoissues.md`에서 명령어를 찾는다
2. 명령어 파일이 확장 기능의 스크립트/설정을 참조한다
3. 확장 기능이 전체 컨텍스트와 함께 실행된다

### 5. 업데이트

```bash
specify extension update jira
```

**과정:**

1. 카탈로그에서 최신 버전을 확인한다
2. 새 버전을 다운로드한다
3. 호환성을 검증한다
4. 현재 설정을 백업한다
5. 새 버전의 압축을 푼다 (설정은 보존)
6. 명령어를 재등록한다
7. 레지스트리를 갱신한다

### 6. 제거

```bash
specify extension remove jira
```

**과정:**

1. 사용자에게 확인 요청 (제거될 항목을 표시)
2. AI 에이전트에서 명령어 등록 해제
3. `.specify/extensions/jira/`에서 제거
4. 레지스트리 갱신
5. 필요 시 재설치를 위해 설정을 보존

---

## 명령어 등록

### 에이전트별 등록

확장 기능은 **범용 명령어 형식**(마크다운 기반)으로 제공되며, CLI가 등록 과정에서 에이전트별 형식으로 변환한다.

#### 범용 명령어 형식

**위치**: 확장 기능의 `commands/specstoissues.md`

```markdown
---
# Universal metadata (parsed by all agents)
description: "Create Jira hierarchy from spec and tasks"
tools:
  - 'jira-mcp-server/epic_create'
  - 'jira-mcp-server/story_create'
scripts:
  sh: ../../scripts/bash/check-prerequisites.sh --json
  ps: ../../scripts/powershell/check-prerequisites.ps1 -Json
---

# Command implementation
## User Input
$ARGUMENTS

## Steps
1. Load jira-config.yml
2. Parse spec.md and tasks.md
3. Create Jira items
```

#### Claude Code 등록

**출력**: `.claude/commands/speckit.jira.specstoissues.md`

```markdown
---
description: "Create Jira hierarchy from spec and tasks"
tools:
  - 'jira-mcp-server/epic_create'
  - 'jira-mcp-server/story_create'
scripts:
  sh: .specify/scripts/bash/check-prerequisites.sh --json
  ps: .specify/scripts/powershell/check-prerequisites.ps1 -Json
---

# Command implementation (copied from extension)
## User Input
$ARGUMENTS

## Steps
1. Load jira-config.yml from .specify/extensions/jira/
2. Parse spec.md and tasks.md
3. Create Jira items
```

**변환 내용:**

- 프론트매터를 조정하여 복사
- 스크립트 경로를 재작성 (저장소 루트 기준 상대 경로)
- 확장 기능 컨텍스트 추가 (설정 위치)

#### Gemini CLI 등록

**출력**: `.gemini/commands/speckit.jira.specstoissues.toml`

```toml
[command]
name = "speckit.jira.specstoissues"
description = "Create Jira hierarchy from spec and tasks"

[command.tools]
tools = [
  "jira-mcp-server/epic_create",
  "jira-mcp-server/story_create"
]

[command.script]
sh = ".specify/scripts/bash/check-prerequisites.sh --json"
ps = ".specify/scripts/powershell/check-prerequisites.ps1 -Json"

[command.template]
content = """
# Command implementation
## User Input
{{args}}

## Steps
1. Load jira-config.yml from .specify/extensions/jira/
2. Parse spec.md and tasks.md
3. Create Jira items
"""
```

**변환 내용:**

- 마크다운 프론트매터를 TOML로 변환
- `$ARGUMENTS`를 `{{args}}`로 변환
- 스크립트 경로 재작성

### 등록 코드

**위치**: `src/specify_cli/extensions.py`

```python
def register_extension_commands(
    project_path: Path,
    ai_assistant: str,
    manifest: dict
) -> None:
    """Register extension commands with AI agent."""

    agent_config = AGENT_CONFIG.get(ai_assistant)
    if not agent_config:
        console.print(f"[yellow]Unknown agent: {ai_assistant}[/yellow]")
        return

    ext_id = manifest['extension']['id']
    ext_dir = project_path / ".specify" / "extensions" / ext_id
    agent_commands_dir = project_path / agent_config['folder'].rstrip('/') / "commands"
    agent_commands_dir.mkdir(parents=True, exist_ok=True)

    for cmd_info in manifest['provides']['commands']:
        cmd_name = cmd_info['name']
        source_file = ext_dir / cmd_info['file']

        if not source_file.exists():
            console.print(f"[red]Command file not found:[/red] {cmd_info['file']}")
            continue

        # Convert to agent-specific format
        if ai_assistant == "claude":
            dest_file = agent_commands_dir / f"{cmd_name}.md"
            convert_to_claude(source_file, dest_file, ext_dir)
        elif ai_assistant == "gemini":
            dest_file = agent_commands_dir / f"{cmd_name}.toml"
            convert_to_gemini(source_file, dest_file, ext_dir)
        elif ai_assistant == "copilot":
            dest_file = agent_commands_dir / f"{cmd_name}.md"
            convert_to_copilot(source_file, dest_file, ext_dir)
        # ... other agents

        console.print(f"  ✓ Registered: {cmd_name}")

def convert_to_claude(
    source: Path,
    dest: Path,
    ext_dir: Path
) -> None:
    """Convert universal command to Claude format."""

    # Parse universal command
    content = source.read_text()
    frontmatter, body = parse_frontmatter(content)

    # Adjust script paths (relative to repo root)
    if 'scripts' in frontmatter:
        for key in frontmatter['scripts']:
            frontmatter['scripts'][key] = adjust_path_for_repo_root(
                frontmatter['scripts'][key]
            )

    # Inject extension context
    body = inject_extension_context(body, ext_dir)

    # Write Claude command
    dest.write_text(render_frontmatter(frontmatter) + "\n" + body)
```

---

## 설정 관리

### 설정 파일 계층 구조

```yaml
# .specify/extensions/jira/jira-config.yml (Project config)
project:
  key: "MSATS"

hierarchy:
  issue_type: "subtask"

defaults:
  epic:
    labels: ["spec-driven", "typescript"]
```

```yaml
# .specify/extensions/jira/jira-config.local.yml (Local overrides - gitignored)
project:
  key: "MYTEST"  # Override for local testing
```

```bash
# Environment variables (highest precedence)
export SPECKIT_JIRA_PROJECT_KEY="DEVTEST"
```

### 설정 로딩 함수

**위치**: 확장 기능 명령어 내부 (예: `commands/specstoissues.md`)

````markdown
## Load Configuration

1. Run helper script to load and merge config:

```bash
config_json=$(bash .specify/extensions/jira/scripts/parse-jira-config.sh)
echo "$config_json"
```

1. Parse JSON and use in subsequent steps
````

**스크립트**: `.specify/extensions/jira/scripts/parse-jira-config.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

EXT_DIR=".specify/extensions/jira"
CONFIG_FILE="$EXT_DIR/jira-config.yml"
LOCAL_CONFIG="$EXT_DIR/jira-config.local.yml"

# Start with defaults from extension.yml
defaults=$(yq eval '.defaults' "$EXT_DIR/extension.yml" -o=json)

# Merge project config
if [ -f "$CONFIG_FILE" ]; then
  project_config=$(yq eval '.' "$CONFIG_FILE" -o=json)
  defaults=$(echo "$defaults $project_config" | jq -s '.[0] * .[1]')
fi

# Merge local config
if [ -f "$LOCAL_CONFIG" ]; then
  local_config=$(yq eval '.' "$LOCAL_CONFIG" -o=json)
  defaults=$(echo "$defaults $local_config" | jq -s '.[0] * .[1]')
fi

# Apply environment variable overrides
if [ -n "${SPECKIT_JIRA_PROJECT_KEY:-}" ]; then
  defaults=$(echo "$defaults" | jq ".project.key = \"$SPECKIT_JIRA_PROJECT_KEY\"")
fi

# Output merged config as JSON
echo "$defaults"
```

### 설정 검증

**명령어 파일 내부:**

````markdown
## Validate Configuration

1. Load config (from previous step)
2. Validate against schema from extension.yml:

```python
import jsonschema

schema = load_yaml(".specify/extensions/jira/extension.yml")['config_schema']
config = json.loads(config_json)

try:
    jsonschema.validate(config, schema)
except jsonschema.ValidationError as e:
    print(f"❌ Invalid jira-config.yml: {e.message}")
    print(f"   Path: {'.'.join(str(p) for p in e.path)}")
    exit(1)
```

1. Proceed with validated config
````

---

## 훅 시스템

### 훅 정의

**extension.yml 내부:**

```yaml
hooks:
  after_tasks:
    command: "speckit.jira.specstoissues"
    optional: true
    prompt: "Create Jira issues from tasks?"
    description: "Automatically create Jira hierarchy"
    condition: "config.project.key is set"
```

### 훅 등록

**확장 기능 설치 중**, 훅 정보를 프로젝트 설정에 기록한다:

**파일**: `.specify/extensions.yml` (프로젝트 수준 확장 기능 설정)

```yaml
# Extensions installed in this project
installed:
  - jira
  - linear

# Global extension settings
settings:
  auto_execute_hooks: true  # Prompt for optional hooks after commands

# Hook configuration
hooks:
  after_tasks:
    - extension: jira
      command: speckit.jira.specstoissues
      enabled: true
      optional: true
      prompt: "Create Jira issues from tasks?"

  after_implement:
    - extension: jira
      command: speckit.jira.sync-status
      enabled: true
      optional: true
      prompt: "Sync completion status to Jira?"
```

### 훅 실행

**core 명령어 내부** (예: `templates/commands/tasks.md`):

명령어 끝에 다음을 추가한다:

````markdown
## Extension Hooks

After task generation completes, check for registered hooks:

```bash
# Check if extensions.yml exists and has after_tasks hooks
if [ -f ".specify/extensions.yml" ]; then
  # Parse hooks for after_tasks
  hooks=$(yq eval '.hooks.after_tasks[] | select(.enabled == true)' .specify/extensions.yml -o=json)

  if [ -n "$hooks" ]; then
    echo ""
    echo "📦 Extension hooks available:"

    # Iterate hooks
    echo "$hooks" | jq -c '.' | while read -r hook; do
      extension=$(echo "$hook" | jq -r '.extension')
      command=$(echo "$hook" | jq -r '.command')
      optional=$(echo "$hook" | jq -r '.optional')
      prompt_text=$(echo "$hook" | jq -r '.prompt')

      if [ "$optional" = "true" ]; then
        # Prompt user
        echo ""
        read -p "$prompt_text (y/n) " -n 1 -r
        echo
        if [[ $REPLY =~ ^[Yy]$ ]]; then
          echo "▶ Executing: $command"
          # Let AI agent execute the command
          # (AI agent will see this and execute)
          echo "EXECUTE_COMMAND: $command"
        fi
      else
        # Auto-execute mandatory hooks
        echo "▶ Executing: $command (required)"
        echo "EXECUTE_COMMAND: $command"
      fi
    done
  fi
fi
```
````

**AI 에이전트 처리 방식:**

AI 에이전트는 출력에서 `EXECUTE_COMMAND: speckit.jira.specstoissues`를 발견하면 해당 명령어를 자동으로 실행한다.

**대안**: 에이전트 컨텍스트 내 직접 호출 (에이전트가 지원하는 경우):

```python
# In AI agent's command execution engine
def execute_command_with_hooks(command_name: str, args: str):
    # Execute main command
    result = execute_command(command_name, args)

    # Check for hooks
    hooks = load_hooks_for_phase(f"after_{command_name}")
    for hook in hooks:
        if hook.optional:
            if confirm(hook.prompt):
                execute_command(hook.command, args)
        else:
            execute_command(hook.command, args)

    return result
```

### 훅 조건

확장 기능은 훅에 대해 **조건(condition)**을 지정할 수 있다:

```yaml
hooks:
  after_tasks:
    command: "speckit.jira.specstoissues"
    optional: true
    condition: "config.project.key is set and config.enabled == true"
```

**조건 평가** (훅 실행기 내부):

```python
def should_execute_hook(hook: dict, config: dict) -> bool:
    """Evaluate hook condition."""
    condition = hook.get('condition')
    if not condition:
        return True  # No condition = always eligible

    # Simple expression evaluator
    # "config.project.key is set" → check if config['project']['key'] exists
    # "config.enabled == true" → check if config['enabled'] is True

    return eval_condition(condition, config)
```

---

## 확장 검색 및 카탈로그

### 이중 카탈로그 시스템

Spec Kit는 서로 다른 목적을 가진 두 개의 카탈로그 파일을 사용한다:

#### 사용자 카탈로그 (`catalog.json`)

**URL**: `https://raw.githubusercontent.com/github/spec-kit/main/extensions/catalog.json`

- **목적**: 조직에서 승인한 확장 기능을 정리해 둔 카탈로그
- **기본 상태**: 의도적으로 비어 있음 - 사용자가 신뢰하는 확장 기능으로 직접 채운다
- **사용 방식**: 기본 스택에서 1순위 카탈로그 (priority 1, `install_allowed: true`)
- **관리 주체**: 조직이 팀을 위해 자체 포크/버전을 유지 관리

#### 커뮤니티 참조 카탈로그 (`catalog.community.json`)

**URL**: `https://raw.githubusercontent.com/github/spec-kit/main/extensions/catalog.community.json`

- **목적**: 커뮤니티가 기여한 사용 가능한 확장 기능들을 모아둔 참조 카탈로그
- **검증 상태**: 커뮤니티 확장 기능은 처음에는 `verified: false`일 수 있음
- **상태**: 활성 - 커뮤니티 기여에 열려 있음
- **제출 방법**: Extension Publishing Guide를 따르는 Pull Request를 통해 제출
- **사용 방식**: 기본 스택에서 2순위 카탈로그 (priority 2, `install_allowed: false`) — 검색 전용

**동작 방식 (기본 스택):**

1. **검색(Discover)**: `specify extension search`가 두 카탈로그를 모두 검색하며, 커뮤니티 확장 기능도 자동으로 표시된다
2. **검토(Review)**: 보안, 품질, 조직 적합성 측면에서 커뮤니티 확장 기능을 평가한다
3. **선별(Curate)**: 승인된 항목을 커뮤니티 카탈로그에서 자신의 `catalog.json`으로 복사하거나, `install_allowed: true`로 `.specify/extension-catalogs.yml`에 추가한다
4. **설치(Install)**: `specify extension add <name>`을 사용한다 — `install_allowed: true`인 카탈로그에서만 설치가 허용된다

이 방식을 통해 조직은 어떤 확장 기능을 설치할 수 있는지 완전히 통제하면서도, 기본적으로 커뮤니티 검색 기능을 제공할 수 있다.

### 카탈로그 형식

**형식** (두 카탈로그 모두 동일):

```json
{
  "schema_version": "1.0",
  "updated_at": "2026-01-28T14:30:00Z",
  "extensions": {
    "jira": {
      "name": "Jira Integration",
      "id": "jira",
      "description": "Create Jira Epics, Stories, and Issues from spec-kit artifacts",
      "author": "Stats Perform",
      "version": "1.0.0",
      "download_url": "https://github.com/statsperform/spec-kit-jira/releases/download/v1.0.0/spec-kit-jira-1.0.0.zip",
      "repository": "https://github.com/statsperform/spec-kit-jira",
      "homepage": "https://github.com/statsperform/spec-kit-jira/blob/main/README.md",
      "documentation": "https://github.com/statsperform/spec-kit-jira/blob/main/docs/",
      "changelog": "https://github.com/statsperform/spec-kit-jira/blob/main/CHANGELOG.md",
      "license": "MIT",
      "requires": {
        "speckit_version": ">=0.1.0,<2.0.0",
        "tools": [
          {
            "name": "jira-mcp-server",
            "version": ">=1.0.0"
          }
        ]
      },
      "tags": ["issue-tracking", "jira", "atlassian", "project-management"],
      "verified": true,
      "downloads": 1250,
      "stars": 45
    },
    "linear": {
      "name": "Linear Integration",
      "id": "linear",
      "description": "Sync spec-kit tasks with Linear issues",
      "author": "Community",
      "version": "0.9.0",
      "download_url": "https://github.com/example/spec-kit-linear/releases/download/v0.9.0/spec-kit-linear-0.9.0.zip",
      "repository": "https://github.com/example/spec-kit-linear",
      "requires": {
        "speckit_version": ">=0.1.0"
      },
      "tags": ["issue-tracking", "linear"],
      "verified": false
    }
  }
}
```

### 카탈로그 검색 명령어

```bash
# List all available extensions
specify extension search

# Search by keyword
specify extension search jira

# Search by tag
specify extension search --tag issue-tracking

# Show extension details
specify extension info jira
```

### 커스텀 카탈로그

Spec Kit는 **카탈로그 스택**을 지원한다 — CLI가 병합하고 검색을 수행하는 카탈로그의 순서 목록이다. 이를 통해 조직은 내부 카탈로그 및 커뮤니티 검색 기능과 함께 자체 승인된 확장 기능 목록을 동시에 유지할 수 있다.

#### 카탈로그 스택 해석 순서

활성 카탈로그 스택은 다음 순서로 결정된다 (처음 일치하는 항목이 사용됨):

1. **`SPECKIT_CATALOG_URL` 환경 변수** — 모든 기본값을 대체하는 단일 카탈로그 (하위 호환)
2. **프로젝트 수준 `.specify/extension-catalogs.yml`** — 프로젝트에 대한 완전한 제어
3. **사용자 수준 `~/.specify/extension-catalogs.yml`** — 개인 기본값
4. **내장 기본 스택** — `catalog.json` (install_allowed: true) + `catalog.community.json` (install_allowed: false)

#### 내장 기본 스택

설정 파일이 없을 때 CLI는 다음을 사용한다:

| 우선순위 | 카탈로그 | install_allowed | 목적 |
|----------|---------|-----------------|---------|
| 1 | `catalog.json` (기본) | `true` | 설치 가능한 검증된 확장 기능 |
| 2 | `catalog.community.json` (커뮤니티) | `false` | 검색 전용 — 조회만 가능, 설치 불가 |

즉, `specify extension search`는 기본적으로 커뮤니티 확장 기능도 노출하지만, `specify extension add`는 여전히 `install_allowed: true`인 카탈로그의 항목으로 제한된다.

#### `.specify/extension-catalogs.yml` 설정 파일

```yaml
catalogs:
  - name: "default"
    url: "https://raw.githubusercontent.com/github/spec-kit/main/extensions/catalog.json"
    priority: 1          # Highest — only approved entries can be installed
    install_allowed: true
    description: "Built-in catalog of installable extensions"

  - name: "internal"
    url: "https://internal.company.com/spec-kit/catalog.json"
    priority: 2
    install_allowed: true
    description: "Internal company extensions"

  - name: "community"
    url: "https://raw.githubusercontent.com/github/spec-kit/main/extensions/catalog.community.json"
    priority: 3          # Lowest — discovery only, not installable
    install_allowed: false
    description: "Community-contributed extensions (discovery only)"
```

사용자 수준의 동등한 파일은 `~/.specify/extension-catalogs.yml`에 위치한다. 프로젝트 수준 설정에 하나 이상의 카탈로그 항목이 있으면 이 설정이 완전한 우선권을 가지며 내장 기본값은 적용되지 않는다. 빈 `catalogs: []` 목록은 설정 파일이 없는 것과 동일하게 취급되어 기본값으로 대체된다.

#### 카탈로그 CLI 명령어

```bash
# List active catalogs with name, URL, priority, and install_allowed
specify extension catalog list

# Add a catalog (project-scoped)
specify extension catalog add --name "internal" --install-allowed \
  https://internal.company.com/spec-kit/catalog.json

# Add a discovery-only catalog
specify extension catalog add --name "community" \
  https://raw.githubusercontent.com/github/spec-kit/main/extensions/catalog.community.json

# Remove a catalog
specify extension catalog remove internal

# Show which catalog an extension came from
specify extension info jira
# → Source catalog: default
```

#### 병합 충돌 해결

동일한 확장 기능 `id`가 여러 카탈로그에 존재하는 경우, 우선순위가 더 높은(priority 숫자가 더 낮은) 카탈로그가 우선한다. 우선순위가 낮은 카탈로그의 동일한 `id`를 가진 확장 기능은 무시된다.

#### `install_allowed: false` 동작 방식

검색 전용 카탈로그의 확장 기능은 `specify extension search` 결과에 표시되지만 직접 설치할 수는 없다:

```
⚠  'linear' is available in the 'community' catalog but installation is not allowed from that catalog.

To enable installation, add 'linear' to an approved catalog (install_allowed: true) in .specify/extension-catalogs.yml.
```

#### `SPECKIT_CATALOG_URL` (하위 호환성)

`SPECKIT_CATALOG_URL` 환경 변수는 여전히 동작한다 — 완전한 하위 호환성을 위해 단일 `install_allowed: true` 카탈로그로 취급되며, **두 기본 카탈로그를 모두 대체**한다:

```bash
# Point to your organization's catalog
export SPECKIT_CATALOG_URL="https://internal.company.com/spec-kit/catalog.json"

# All extension commands now use your custom catalog
specify extension search       # Uses custom catalog
specify extension add jira     # Installs from custom catalog
```

**요구 사항:**
- URL은 HTTPS를 사용해야 한다 (HTTP는 localhost 테스트용으로만 허용)
- 카탈로그는 표준 catalog.json 스키마를 따라야 한다
- 공개적으로 접근 가능하거나 네트워크 내에서 접근 가능해야 한다

**테스트 예시:**
```bash
# Test with localhost during development
export SPECKIT_CATALOG_URL="http://localhost:8000/catalog.json"
specify extension search
```

---

## CLI 명령어

### `specify extension` 하위 명령어

#### `specify extension list`

현재 프로젝트에 설치된 확장 기능 목록을 표시한다.

```bash
$ specify extension list

Installed Extensions:
  ✓ Jira Integration (v1.0.0)
     jira
     Create Jira issues from spec-kit artifacts
     Commands: 3 | Hooks: 2 | Priority: 10 | Status: Enabled

  ✓ Linear Integration (v0.9.0)
     linear
     Create Linear issues from spec-kit artifacts
     Commands: 1 | Hooks: 1 | Priority: 10 | Status: Enabled
```

**옵션:**

- `--available`: 카탈로그에서 설치 가능한(아직 설치되지 않은) 확장 기능을 표시
- `--all`: 설치된 것과 설치 가능한 것을 모두 표시

#### `specify extension search [QUERY]`

확장 기능 카탈로그를 검색한다.

```bash
$ specify extension search jira

Found 1 extension:

┌─────────────────────────────────────────────────────────┐
│ jira (v1.0.0) ✓ Verified                                │
│ Jira Integration                                        │
│                                                         │
│ Create Jira Epics, Stories, and Issues from spec-kit   │
│ artifacts                                               │
│                                                         │
│ Author: Stats Perform                                   │
│ Tags: issue-tracking, jira, atlassian                   │
│ Downloads: 1,250                                        │
│                                                         │
│ Repository: github.com/statsperform/spec-kit-jira       │
│ Documentation: github.com/.../docs                      │
└─────────────────────────────────────────────────────────┘

Install: specify extension add jira
```

**옵션:**

- `--tag TAG`: 태그로 필터링
- `--author AUTHOR`: 작성자로 필터링
- `--verified`: 검증된 확장 기능만 표시

#### `specify extension info NAME`

확장 기능에 대한 상세 정보를 표시한다.

```bash
$ specify extension info jira

Jira Integration (jira) v1.0.0

Description:
  Create Jira Epics, Stories, and Issues from spec-kit artifacts

Author: Stats Perform
License: MIT
Repository: https://github.com/statsperform/spec-kit-jira
Documentation: https://github.com/statsperform/spec-kit-jira/blob/main/docs/

Requirements:
  • Spec Kit: >=0.1.0,<2.0.0
  • Tools: jira-mcp-server (>=1.0.0)

Provides:
  Commands:
    • speckit.jira.specstoissues - Create Jira hierarchy from spec and tasks
    • speckit.jira.discover-fields - Discover Jira custom fields
    • speckit.jira.sync-status - Sync task completion status

  Hooks:
    • after_tasks - Prompt to create Jira issues
    • after_implement - Prompt to sync status

Tags: issue-tracking, jira, atlassian, project-management

Downloads: 1,250 | Stars: 45 | Verified: ✓

Install: specify extension add jira
```

#### `specify extension add NAME`

확장 기능을 설치한다.

```bash
$ specify extension add jira

Installing extension: Jira Integration

✓ Downloaded spec-kit-jira-1.0.0.zip (245 KB)
✓ Validated manifest
✓ Checked compatibility (spec-kit 0.1.0 ≥ 0.1.0)
✓ Extracted to .specify/extensions/jira/
✓ Registered 3 commands with claude
✓ Installed config template (jira-config.yml)

⚠  Configuration required:
   Edit .specify/extensions/jira/jira-config.yml to set your Jira project key

Extension installed successfully!

Next steps:
  1. Configure: vim .specify/extensions/jira/jira-config.yml
  2. Discover fields: /speckit.jira.discover-fields
  3. Use commands: /speckit.jira.specstoissues
```

**옵션:**

- `--from URL`: 원격 URL(아카이브)에서 설치. Git 저장소는 직접 지원하지 않음.
- `--dev`: 개발 모드로 로컬 경로에서 설치 (PATH는 위치 인자 `extension`으로 전달).
- `--priority NUMBER`: 해석 우선순위 설정 (낮을수록 우선순위가 높음, 기본값 10)

#### `specify extension remove NAME`

확장 기능을 제거한다.

```bash
$ specify extension remove jira

⚠  This will remove:
   • 3 commands from AI agent
   • Extension directory: .specify/extensions/jira/
   • Config file: jira-config.yml (will be backed up)

Continue? (yes/no): yes

✓ Unregistered commands
✓ Backed up config to .specify/extensions/.backup/jira-config.yml
✓ Removed extension directory
✓ Updated registry

Extension removed successfully.

To reinstall: specify extension add jira
```

**옵션:**

- `--keep-config`: 설정 파일을 삭제하지 않음
- `--force`: 확인 절차 생략

#### `specify extension update [NAME]`

확장 기능을 최신 버전으로 업데이트한다.

```bash
$ specify extension update jira

Checking for updates...

jira: 1.0.0 → 1.1.0 available

Changes in v1.1.0:
  • Added support for custom workflows
  • Fixed issue with parallel tasks
  • Improved error messages

Update? (yes/no): yes

✓ Downloaded spec-kit-jira-1.1.0.zip
✓ Validated manifest
✓ Backed up current version
✓ Extracted new version
✓ Preserved config file
✓ Re-registered commands

Extension updated successfully!

Changelog: https://github.com/statsperform/spec-kit-jira/blob/main/CHANGELOG.md#v110
```

**옵션:**

- `--all`: 모든 확장 기능을 업데이트
- `--check`: 설치하지 않고 업데이트 여부만 확인
- `--force`: 이미 최신 버전이어도 강제로 업데이트

#### `specify extension enable/disable NAME`

확장 기능을 제거하지 않고 활성화하거나 비활성화한다.

```bash
$ specify extension disable jira

✓ Disabled extension: jira
  • Commands unregistered (but files preserved)
  • Hooks will not execute

To re-enable: specify extension enable jira
```

#### `specify extension set-priority NAME PRIORITY`

설치된 확장 기능의 해석 우선순위를 변경한다.

```bash
$ specify extension set-priority jira 5

✓ Extension 'Jira Integration' priority changed: 10 → 5

Lower priority = higher precedence in template resolution
```

**Priority 값:**

- 숫자가 낮을수록 우선순위가 높음 (해석 시 먼저 확인됨)
- 기본 priority는 10
- 양의 정수여야 함 (1 이상)

**사용 사례:**

- 중요한 확장 기능의 템플릿이 우선 적용되도록 보장
- 여러 확장 기능이 유사한 템플릿을 제공할 때 기본 해석 순서를 재정의

---

## 호환성 및 버전 관리

### 시맨틱 버저닝

확장 기능은 [SemVer 2.0.0](https://semver.org/)을 따른다:

- **MAJOR**: 브레이킹 체인지 (명령어 API 변경, 설정 스키마 변경)
- **MINOR**: 신규 기능 (새 명령어, 새 설정 옵션)
- **PATCH**: 버그 수정 (API 변경 없음)

### 호환성 확인

**설치 시점:**

```python
def check_compatibility(extension_manifest: dict) -> bool:
    """Check if extension is compatible with current environment."""

    requires = extension_manifest['requires']

    # 1. Check spec-kit version
    current_speckit = get_speckit_version()  # e.g., "0.1.5"
    required_speckit = requires['speckit_version']  # e.g., ">=0.1.0,<2.0.0"

    if not version_satisfies(current_speckit, required_speckit):
        raise IncompatibleVersionError(
            f"Extension requires spec-kit {required_speckit}, "
            f"but {current_speckit} is installed. "
            f"Upgrade spec-kit with: uv tool install specify-cli --force"
        )

    # 2. Check required tools
    for tool in requires.get('tools', []):
        tool_name = tool['name']
        tool_version = tool.get('version')

        if tool.get('required', True):
            if not check_tool(tool_name):
                raise MissingToolError(
                    f"Extension requires tool: {tool_name}\n"
                    f"Install from: {tool.get('install_url', 'N/A')}"
                )

            if tool_version:
                installed = get_tool_version(tool_name, tool.get('check_command'))
                if not version_satisfies(installed, tool_version):
                    raise IncompatibleToolVersionError(
                        f"Extension requires {tool_name} {tool_version}, "
                        f"but {installed} is installed"
                    )

    # 3. Check required commands
    for cmd in requires.get('commands', []):
        if not command_exists(cmd):
            raise MissingCommandError(
                f"Extension requires core command: {cmd}\n"
                f"Update spec-kit to latest version"
            )

    return True
```

### 지원 중단(Deprecation) 정책

**확장 기능 매니페스트에서 기능을 지원 중단(deprecated)으로 표시할 수 있다:**

```yaml
provides:
  commands:
    - name: "speckit.jira.old-command"
      file: "commands/old-command.md"
      deprecated: true
      deprecated_message: "Use speckit.jira.new-command instead"
      removal_version: "2.0.0"
```

**런타임 시 다음과 같이 경고를 표시한다:**

```text
⚠️  Warning: /speckit.jira.old-command is deprecated
   Use /speckit.jira.new-command instead
   This command will be removed in v2.0.0
```

---

## 보안 고려사항

### 신뢰 모델

확장 기능은 **AI 에이전트와 동일한 권한**으로 실행된다:

- 셸 명령어 실행 가능
- 프로젝트 내 파일 읽기/쓰기 가능
- 네트워크 요청 가능

**신뢰 경계**: 사용자는 확장 기능 작성자를 신뢰해야 한다.

### 검증

**검증된 확장 기능** (카탈로그 내):

- 알려진 조직(GitHub, Stats Perform 등)이 게시
- spec-kit 관리자가 코드 리뷰 수행
- 카탈로그에 ✓ 배지로 표시

**커뮤니티 확장 기능**:

- 검증되지 않았으며, 사용에 따른 책임은 사용자에게 있음
- 설치 중 다음과 같은 경고 표시:

  ```text
  ⚠️  This extension is not verified.
     Review code before installing: https://github.com/...

     Continue? (yes/no):
  ```

### 샌드박싱 (추후 예정)

**Phase 2** (최초 릴리스에는 포함되지 않음):

- 확장 기능이 매니페스트에 필요한 권한을 선언
- CLI가 권한 경계를 강제
- 권한 예시: `filesystem:read`, `network:external`, `env:read`

```yaml
# Future extension.yml
permissions:
  - "filesystem:read:.specify/extensions/jira/"  # Can only read own config
  - "filesystem:write:.specify/memory/"          # Can write to memory
  - "network:external:*.atlassian.net"           # Can call Jira API
  - "env:read:SPECKIT_JIRA_*"                    # Can read own env vars
```

### 패키지 무결성

**추후 예정**: GPG/Sigstore로 확장 기능 패키지에 서명

```yaml
# catalog.json
"jira": {
  "download_url": "...",
  "checksum": "sha256:abc123...",
  "signature": "https://github.com/.../spec-kit-jira-1.0.0.sig",
  "signing_key": "https://github.com/statsperform.gpg"
}
```

CLI는 압축 해제 전에 서명을 검증한다.

---

## 마이그레이션 전략

### 하위 호환성

**목표**: 기존 spec-kit 프로젝트가 변경 없이 동작한다.

**전략**:

1. **core 명령어 불변**: `/speckit.tasks`, `/speckit.implement` 등은 core에 그대로 유지

2. **선택적 확장 기능**: 사용자가 확장 기능을 선택적으로 도입

3. **점진적 마이그레이션**: 기존 `taskstoissues`는 core에 유지되고, Jira 확장 기능은 대안으로 제공

4. **지원 중단 일정**:
   - **v0.2.0**: 확장 시스템 도입, core `taskstoissues` 유지
   - **v0.3.0**: core `taskstoissues`를 "레거시"로 표시 (계속 동작함)
   - **v1.0.0**: 확장 기능을 위해 core `taskstoissues` 제거를 검토

### 사용자를 위한 마이그레이션 경로

**시나리오 1**: `taskstoissues`를 사용하지 않는 사용자

- 마이그레이션 불필요, 확장 기능은 선택 사항

**시나리오 2**: core `taskstoissues`(GitHub Issues)를 사용하는 사용자

- 기존과 동일하게 동작
- 선택 사항: 더 많은 기능을 위해 `github-projects` 확장 기능으로 마이그레이션

**시나리오 3**: Jira를 원하는 사용자 (신규 요구사항)

- `specify extension add jira`
- 설정 후 사용

**시나리오 4**: `taskstoissues`를 호출하는 커스텀 스크립트가 있는 사용자

- 스크립트는 계속 동작함 (core 명령어 보존)
- 마이그레이션 가이드에서 대신 확장 기능 명령어를 호출하는 방법을 안내

### 확장 기능 마이그레이션 가이드

**확장 기능 작성자를 위한 안내** (core 명령어가 확장 기능으로 전환되는 경우):

```bash
# Old (core command)
/speckit.taskstoissues

# New (extension command)
specify extension add github-projects
/speckit.github.taskstoissues
```

**마이그레이션 별칭(alias)** (필요한 경우):

```yaml
# extension.yml
provides:
  commands:
    - name: "speckit.github.taskstoissues"
      file: "commands/taskstoissues.md"
      aliases: ["speckit.github.sync-taskstoissues"]  # Alternate namespaced entry point
```

AI 에이전트는 두 이름을 모두 등록하므로, 호출자는 `/speckit.taskstoissues`와 같은 지원 중단된 전역 단축 명령어에 의존하지 않고도 대체 별칭으로 마이그레이션할 수 있다.

---

## 구현 단계

### Phase 1: Core 확장 시스템 ✅ 완료

**목표**: 기본 확장 기능 인프라

**산출물**:

- [x] 확장 기능 매니페스트 스키마 (`extension.yml`)
- [x] 확장 기능 디렉터리 구조
- [x] CLI 명령어:
  - [x] `specify extension list`
  - [x] `specify extension add` (URL 및 로컬 `--dev`)
  - [x] `specify extension remove`
- [x] 확장 기능 레지스트리 (`.specify/extensions/.registry`)
- [x] 명령어 등록 (Claude 및 15개 이상의 다른 에이전트)
- [x] 기본 검증 (매니페스트 스키마, 호환성)
- [x] 문서화 (확장 기능 개발 가이드)

**테스트**:

- [x] 매니페스트 파싱에 대한 단위 테스트
- [x] 통합 테스트: 더미 확장 기능 설치
- [x] 통합 테스트: Claude에 명령어 등록

### Phase 2: Jira 확장 기능 ✅ 완료

**목표**: 첫 번째 프로덕션 확장 기능

**산출물**:

- [x] `spec-kit-jira` 저장소 생성
- [x] Jira 기능을 확장 기능으로 이식
- [x] `jira-config.yml` 템플릿 생성
- [x] 명령어:
  - [x] `specstoissues.md`
  - [x] `discover-fields.md`
  - [x] `sync-status.md`
- [x] 헬퍼 스크립트
- [x] 문서화 (README, 설정 가이드, 예제)
- [x] v3.0.0 릴리스

**테스트**:

- [x] `eng-msa-ts` 프로젝트에서 테스트
- [x] spec→Epic, phase→Story, task→Issue 매핑 검증
- [x] 설정 로딩 및 검증 테스트
- [x] 커스텀 필드 적용 테스트

### Phase 3: 확장 기능 카탈로그 ✅ 완료

**목표**: 검색 및 배포

**산출물**:

- [x] 중앙 카탈로그 (spec-kit 저장소 내 `extensions/catalog.json`)
- [x] 커뮤니티 카탈로그 (`extensions/catalog.community.json`)
- [x] 다중 카탈로그를 지원하는 카탈로그 가져오기 및 파싱
- [x] CLI 명령어:
  - [x] `specify extension search`
  - [x] `specify extension info`
  - [x] `specify extension catalog list`
  - [x] `specify extension catalog add`
  - [x] `specify extension catalog remove`
- [x] 문서화 (확장 기능 게시 방법)

**테스트**:

- [x] 카탈로그 가져오기 테스트
- [x] 확장 기능 검색/필터링 테스트
- [x] 카탈로그 캐싱 테스트
- [x] 우선순위를 적용한 다중 카탈로그 병합 테스트

### Phase 4: 고급 기능 ✅ 완료

**목표**: 훅, 업데이트, 다중 에이전트 지원

**산출물**:

- [x] 훅 시스템 (extension.yml의 `hooks`)
- [x] 훅 등록 및 실행
- [x] 프로젝트 확장 기능 설정 (`.specify/extensions.yml`)
- [x] CLI 명령어:
  - [x] `specify extension update` (원자적 백업/복구 포함)
  - [x] `specify extension enable/disable`
- [x] 다중 에이전트에 대한 명령어 등록 (Claude, Copilot, Gemini, Cursor 등 15개 이상의 에이전트)
- [x] 확장 기능 업데이트 알림 (버전 비교)
- [x] 설정 레이어 해석 (프로젝트, 로컬, 환경 변수)

**원래 RFC 범위를 넘어 추가로 구현된 기능**:

- [x] **표시 이름(display name) 해석**: 모든 명령어가 ID뿐 아니라 확장 기능의 표시 이름도 인식
- [x] **이름 모호성 처리**: 여러 확장 기능이 하나의 이름과 일치할 때 사용자 친화적인 표 형태로 표시
- [x] **롤백을 지원하는 원자적 업데이트**: 확장 기능 디렉터리, 명령어, 훅, 레지스트리를 전체 백업하고 실패 시 자동 롤백
- [x] **설치 전 ID 검증**: 설치 전 ZIP에서 확장 기능 ID를 검증 (보안)
- [x] **활성화 상태 보존**: 비활성화된 확장 기능은 업데이트 후에도 비활성화 상태 유지
- [x] **레지스트리 갱신/복구 메서드**: 활성화/비활성화 및 롤백 작업을 위한 깔끔한 API
- [x] **카탈로그 오류 폴백**: 카탈로그를 사용할 수 없을 때 `extension info`가 로컬 정보로 대체
- [x] **`_install_allowed` 플래그**: 검색 전용 카탈로그는 설치에 사용할 수 없음
- [x] **캐시 무효화**: `SPECKIT_CATALOG_URL`이 변경되면 캐시가 무효화됨

**테스트**:

- [x] core 명령어의 훅 테스트
- [x] 확장 기능 업데이트 테스트 (설정 보존)
- [x] 다중 에이전트 등록 테스트
- [x] 업데이트 실패 시 원자적 롤백 테스트
- [x] 활성화 상태 보존 테스트
- [x] 표시 이름 해석 테스트

### Phase 5: 다듬기 및 문서화 ✅ 완료

**목표**: 프로덕션 준비 완료

**산출물**:

- [x] 종합 문서화:
  - [x] 사용자 가이드 (EXTENSION-USER-GUIDE.md)
  - [x] 확장 기능 개발 가이드 (EXTENSION-DEV-GUIDE.md)
  - [x] 확장 기능 API 레퍼런스 (EXTENSION-API-REFERENCE.md)
- [x] 오류 메시지 및 검증 개선
- [x] CLI 도움말 텍스트 갱신

**테스트**:

- [x] 여러 프로젝트에서 End-to-End 테스트
- [x] 163개 단위 테스트 통과

---

## 해결된 질문

원래 RFC의 다음 질문들은 구현 과정에서 해결되었다:

### 1. 확장 기능 네임스페이스 ✅ 해결됨

**질문**: 확장 기능 명령어에 네임스페이스 접두사를 사용해야 하는가?

**결정**: **옵션 C** - 접두사와 별칭(alias)을 모두 지원한다. 명령어는 `speckit.{extension}.{command}`를 정식 이름(canonical name)으로 사용하며, 매니페스트에 정의된 선택적 별칭을 함께 가질 수 있다.

**구현**: `extension.yml`의 `aliases` 필드를 통해 확장 기능이 추가 명령어 이름을 등록할 수 있다.

---

### 2. 설정 파일 위치 ✅ 해결됨

**질문**: 확장 기능 설정은 어디에 위치해야 하는가?

**결정**: **옵션 A** - 확장 기능 디렉터리 (`.specify/extensions/{ext-id}/{ext-id}-config.yml`). 이렇게 하면 확장 기능이 자기 완결적(self-contained)으로 유지되어 관리가 쉬워진다.

**구현**: 각 확장 기능은 자체 디렉터리 내에 자신만의 설정 파일을 가지며, 계층적 해석(기본값 → 프로젝트 → 로컬 → 환경 변수)을 따른다.

---

### 3. 명령어 파일 형식 ✅ 해결됨

**질문**: 확장 기능은 범용 형식을 사용해야 하는가, 아니면 에이전트별 형식을 사용해야 하는가?

**결정**: **옵션 A** - 범용 마크다운 형식. 확장 기능은 명령어를 한 번만 작성하고, CLI가 등록 과정에서 에이전트별 형식으로 변환한다.

**구현**: `CommandRegistrar` 클래스가 15개 이상의 에이전트 형식(Claude, Copilot, Gemini, Cursor 등)으로의 변환을 처리한다.

---

### 4. 훅 실행 모델 ✅ 해결됨

**질문**: 훅은 어떻게 실행되어야 하는가?

**결정**: **옵션 A** - 훅은 `.specify/extensions.yml`에 등록되며, AI 에이전트가 훅 트리거를 인식했을 때 실행한다. 훅 상태(활성화/비활성화)는 확장 기능별로 관리된다.

**구현**: `HookExecutor` 클래스가 `extensions.yml`에서 훅 등록 및 상태를 관리한다.

---

### 5. 확장 기능 배포 ✅ 해결됨

**질문**: 확장 기능은 어떻게 패키징되어야 하는가?

**결정**: **옵션 A** - GitHub 릴리스에서 다운로드하는 ZIP 아카이브(카탈로그의 `download_url` 경유). 로컬 개발은 디렉터리 경로와 함께 `--dev` 플래그를 사용한다.

**구현**: `ExtensionManager.install_from_zip()`이 ZIP 압축 해제 및 검증을 처리한다.

---

### 6. 다중 버전 지원 ✅ 해결됨

**질문**: 동일한 확장 기능의 여러 버전이 공존할 수 있는가?

**결정**: **옵션 A** - 단일 버전만 지원. 업데이트 시 실패하면 원자적 롤백과 함께 기존 버전을 대체한다.

**구현**: `extension update`는 안전한 업데이트를 보장하기 위해 원자적 백업/복구를 수행한다.

---

## 미해결 질문 (남은 사항)

### 1. 샌드박싱 / 권한 (추후 예정)

**질문**: 확장 기능이 필요한 권한을 선언해야 하는가?

**옵션**:

- A) 샌드박싱 없음 (현재 방식): 확장 기능이 AI 에이전트와 동일한 권한으로 실행됨
- B) 권한 선언: 확장 기능이 `filesystem:read`, `network:external` 등을 선언
- C) 선택적(Opt-in) 샌드박싱: 조직이 권한 강제를 활성화할 수 있음

**상태**: 추후 버전으로 연기됨. 현재는 사용자가 확장 기능 작성자를 신뢰하는 신뢰 기반 모델을 사용한다.

---

### 2. 패키지 서명 (추후 예정)

**질문**: 확장 기능은 암호학적으로 서명되어야 하는가?

**옵션**:

- A) 서명 없음 (현재 방식): 카탈로그 출처를 기반으로 신뢰
- B) GPG/Sigstore 서명: 패키지 무결성 검증
- C) 카탈로그 수준 검증: 카탈로그 관리자가 패키지를 검증

**상태**: 추후 버전으로 연기됨. `checksum` 필드는 카탈로그 스키마에 존재하지만 강제되지는 않는다.

---

## 부록

### 부록 A: 확장 기능 구조 예시

**`spec-kit-jira` 확장 기능의 전체 구조:**

```text
spec-kit-jira/
├── README.md                        # Overview, features, installation
├── LICENSE                          # MIT license
├── CHANGELOG.md                     # Version history
├── .gitignore                       # Ignore local configs
│
├── extension.yml                    # Extension manifest (required)
├── jira-config.template.yml         # Config template
│
├── commands/                        # Command files
│   ├── specstoissues.md            # Main command
│   ├── discover-fields.md          # Helper: Discover custom fields
│   └── sync-status.md              # Helper: Sync completion status
│
├── scripts/                         # Helper scripts
│   ├── parse-jira-config.sh        # Config loader (bash)
│   ├── parse-jira-config.ps1       # Config loader (PowerShell)
│   └── validate-jira-connection.sh # Connection test
│
├── docs/                            # Documentation
│   ├── installation.md             # Installation guide
│   ├── configuration.md            # Configuration reference
│   ├── usage.md                    # Usage examples
│   ├── troubleshooting.md          # Common issues
│   └── examples/
│       ├── eng-msa-ts-config.yml   # Real-world config example
│       └── simple-project.yml      # Minimal config example
│
├── tests/                           # Tests (optional)
│   ├── test-extension.sh           # Extension validation
│   └── test-commands.sh            # Command execution tests
│
└── .github/                         # GitHub integration
    └── workflows/
        └── release.yml              # Automated releases
```

### 부록 B: 확장 기능 개발 가이드 (개요)

**새로운 확장 기능을 만들기 위한 문서:**

1. **시작하기**
   - 사전 요구사항 (필요한 도구)
   - 확장 기능 템플릿 (cookiecutter)
   - 디렉터리 구조

2. **확장 기능 매니페스트**
   - 스키마 레퍼런스
   - 필수 필드 vs 선택 필드
   - 버전 관리 가이드라인

3. **명령어 개발**
   - 범용 명령어 형식
   - 프론트매터 명세
   - 템플릿 변수
   - 스크립트 참조

4. **설정**
   - 설정 파일 구조
   - 스키마 검증
   - 계층적 설정 해석
   - 환경 변수 오버라이드

5. **훅**
   - 사용 가능한 훅 지점
   - 훅 등록
   - 조건부 실행
   - 모범 사례

6. **테스트**
   - 로컬 개발 환경 설정
   - `--dev` 플래그로 테스트
   - 검증 체크리스트
   - 통합 테스트

7. **게시**
   - 패키징 (ZIP 형식)
   - GitHub 릴리스
   - 카탈로그 제출
   - 버전 관리 전략

8. **예시**
   - 최소 구성 확장 기능
   - 훅이 포함된 확장 기능
   - 설정이 포함된 확장 기능
   - 여러 명령어가 포함된 확장 기능

### 부록 C: 호환성 매트릭스

**계획된 지원 매트릭스:**

| 확장 기능 | Spec Kit 버전 | AI 에이전트 지원 |
|-------------------|------------------|------------------|
| 기본 명령어 | 0.2.0+ | Claude, Gemini, Copilot |
| 훅 (after_tasks) | 0.3.0+ | Claude, Gemini |
| 설정 검증 | 0.2.0+ | 전체 |
| 다중 카탈로그 | 0.4.0+ | 전체 |
| 권한 (샌드박싱) | 1.0.0+ | 미정 |

### 부록 D: 확장 기능 카탈로그 스키마

**`catalog.json`의 전체 스키마:**

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "required": ["schema_version", "updated_at", "extensions"],
  "properties": {
    "schema_version": {
      "type": "string",
      "pattern": "^\\d+\\.\\d+$"
    },
    "updated_at": {
      "type": "string",
      "format": "date-time"
    },
    "extensions": {
      "type": "object",
      "patternProperties": {
        "^[a-z0-9-]+$": {
          "type": "object",
          "required": ["name", "id", "version", "download_url", "repository"],
          "properties": {
            "name": { "type": "string" },
            "id": { "type": "string", "pattern": "^[a-z0-9-]+$" },
            "description": { "type": "string" },
            "author": { "type": "string" },
            "version": { "type": "string", "pattern": "^\\d+\\.\\d+\\.\\d+$" },
            "download_url": { "type": "string", "format": "uri" },
            "repository": { "type": "string", "format": "uri" },
            "homepage": { "type": "string", "format": "uri" },
            "documentation": { "type": "string", "format": "uri" },
            "changelog": { "type": "string", "format": "uri" },
            "license": { "type": "string" },
            "requires": {
              "type": "object",
              "properties": {
                "speckit_version": { "type": "string" },
                "tools": {
                  "type": "array",
                  "items": {
                    "type": "object",
                    "required": ["name"],
                    "properties": {
                      "name": { "type": "string" },
                      "version": { "type": "string" }
                    }
                  }
                }
              }
            },
            "tags": {
              "type": "array",
              "items": { "type": "string" }
            },
            "verified": { "type": "boolean" },
            "downloads": { "type": "integer" },
            "stars": { "type": "integer" },
            "checksum": { "type": "string" }
          }
        }
      }
    }
  }
}
```

---

## 요약 및 다음 단계

이 RFC는 다음과 같은 Spec Kit용 종합 확장 시스템을 제안한다:

1. 무제한적인 연동을 가능하게 하면서도 **core를 가볍게 유지**
2. **여러 에이전트를 지원** (Claude, Gemini, Copilot 등)
3. 커뮤니티 기여를 위한 **명확한 확장 기능 API 제공**
4. 확장 기능과 core의 **독립적인 버전 관리 지원**
5. **안전 메커니즘 포함** (검증, 호환성 확인)

### 즉시 진행할 다음 단계

1. 이해관계자와 함께 **이 RFC 검토**
2. 미해결 질문에 대한 **피드백 수집**
3. 피드백을 반영하여 **설계 개선**
4. **Phase A로 진행**: core 확장 시스템 구현
5. **이어서 Phase B**: 개념 증명(proof-of-concept)으로 Jira 확장 기능 구축

---

## 논의를 위한 질문

1. 확장 기능 아키텍처가 Jira 연동에 대한 요구사항을 충족하는가?
2. 추가로 고려해야 할 훅 지점이 있는가?
3. 확장 기능 간 의존성(확장 기능 A가 확장 기능 B를 필요로 하는 경우)을 지원해야 하는가?
4. 카탈로그에서 확장 기능의 지원 중단/제거는 어떻게 처리해야 하는가?
5. v1.0에서 어느 수준의 샌드박싱/권한이 필요한가?
