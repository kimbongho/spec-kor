# Extension API Reference

Spec Kit 확장(extension) 시스템 API와 매니페스트 스키마에 대한 기술 참조 문서입니다.

## 목차

1. [확장 매니페스트](#확장-매니페스트)
2. [Python API](#python-api)
3. [명령 파일 형식](#명령-파일-형식)
4. [설정 스키마](#설정-스키마)
5. [Hook 시스템](#hook-시스템)
6. [CLI 명령어](#cli-명령어)

---

## 확장 매니페스트

### 스키마 버전 1.0

파일: `extension.yml`

```yaml
schema_version: "1.0"  # Required

extension:
  id: string           # Required, pattern: ^[a-z0-9-]+$
  name: string         # Required, human-readable name
  version: string      # Required, semantic version (X.Y.Z)
  description: string  # Required, brief description (<200 chars)
  author: string       # Required
  repository: string   # Required, valid URL
  license: string      # Required (e.g., "MIT", "Apache-2.0")
  homepage: string     # Optional, valid URL

requires:
  speckit_version: string  # Required, version specifier (>=X.Y.Z)
  tools:                   # Optional, array of tool requirements
    - name: string         # Tool name
      version: string      # Optional, version specifier
      required: boolean    # Optional, default: false

provides:
  commands:              # Required, at least one command
    - name: string       # Required, pattern: ^speckit\.[a-z0-9-]+\.[a-z0-9-]+$
      file: string       # Required, relative path to command file
      description: string # Required
      aliases: [string]  # Optional, same pattern as name; namespace must match extension.id and must not shadow core or installed extension commands

  config:                # Optional, array of config files
    - name: string       # Config file name
      template: string   # Template file path
      description: string
      required: boolean  # Default: false

hooks:                   # Optional, event hooks. Each event accepts either form below.
  event_name:            # e.g., "after_specify", "after_plan", "after_tasks", "after_implement"
    command: string      # Command to execute
    priority: integer    # Optional, >= 1, default 10 (lower runs first)
    optional: boolean    # Default: true
    prompt: string       # Prompt text for optional hooks
    description: string  # Hook description
    condition: string    # Optional, condition expression
  another_event:         # Any event may instead use a list of mappings (multiple commands)
    - command: string    # Same fields as the single mapping, per entry
      priority: integer
    - command: string
      priority: integer

tags:                    # Optional, array of tags (2-10 recommended)
  - string

defaults:                # Optional, default configuration values
  key: value             # Any YAML structure
```

### 필드 명세

#### `extension.id`

- **타입**: string
- **패턴**: `^[a-z0-9-]+$`
- **설명**: 고유한 확장 식별자
- **예시**: `jira`, `linear`, `azure-devops`
- **잘못된 예**: `Jira`, `my_extension`, `extension.id`

#### `extension.version`

- **타입**: string
- **형식**: 시맨틱 버저닝 (X.Y.Z)
- **설명**: 확장 버전
- **예시**: `1.0.0`, `0.9.5`, `2.1.3`
- **잘못된 예**: `v1.0`, `1.0`, `1.0.0-beta`

#### `requires.speckit_version`

- **타입**: string
- **형식**: 버전 지정자
- **설명**: 필요한 spec-kit 버전 범위
- **예시**:
  - `>=0.1.0` - 0.1.0 이상의 모든 버전
  - `>=0.1.0,<2.0.0` - 0.1.x 또는 1.x 버전
  - `==0.1.0` - 정확히 0.1.0
- **잘못된 예**: `0.1.0`, `>= 0.1.0` (공백 포함), `latest`

#### `provides.commands[].name`

- **타입**: string
- **패턴**: `^speckit\.[a-z0-9-]+\.[a-z0-9-]+$`
- **설명**: 네임스페이스가 지정된 명령 이름
- **형식**:  `speckit.{extension-id}.{command-name}`
- **예시**: `speckit.jira.specstoissues`, `speckit.linear.sync`
- **잘못된 예**: `jira.specstoissues`, `speckit.command`, `speckit.jira.CreateIssues`

#### `hooks`

- **타입**: object
- **키**: 이벤트 이름 (예: `after_specify`, `after_plan`, `after_tasks`, `after_implement`, `before_analyze`)
- **값**: 단일 hook 매핑, 또는 하나의 이벤트에 여러 명령을 등록하기 위한 hook 매핑 목록
- **설명**: 라이프사이클 이벤트에서 실행되는 hook
- **이벤트**: 핵심 spec-kit 명령에 의해 정의됨
- **실행 순서**: 하나의 이벤트 내에서 hook은 `priority`(정수 ≥ 1, 기본값 10) 오름차순으로 실행됨(값이 낮을수록 먼저 실행); 우선순위가 같으면 안정 정렬을 통해 작성 순서를 유지함

---

## Python API

### ExtensionManifest

**모듈**: `specify_cli.extensions`

```python
from specify_cli.extensions import ExtensionManifest

manifest = ExtensionManifest(Path("extension.yml"))
```

**속성**:

```python
manifest.id                        # str: Extension ID
manifest.name                      # str: Extension name
manifest.version                   # str: Version
manifest.description               # str: Description
manifest.requires_speckit_version  # str: Required spec-kit version
manifest.commands                  # List[Dict]: Command definitions
manifest.hooks                     # Dict: Hook definitions
```

**메서드**:

```python
manifest.get_hash()  # str: SHA256 hash of manifest file
```

**예외**:

```python
ValidationError       # Invalid manifest structure
CompatibilityError    # Incompatible with current spec-kit version
```

### ExtensionRegistry

**모듈**: `specify_cli.extensions`

```python
from specify_cli.extensions import ExtensionRegistry

registry = ExtensionRegistry(extensions_dir)
```

**메서드**:

```python
# Add extension to registry
registry.add(extension_id: str, metadata: dict)

# Remove extension from registry
registry.remove(extension_id: str)

# Get extension metadata
metadata = registry.get(extension_id: str)  # Optional[dict]

# List all extensions
extensions = registry.list()  # Dict[str, dict]

# Check if installed
is_installed = registry.is_installed(extension_id: str)  # bool
```

**레지스트리 형식**:

```json
{
  "schema_version": "1.0",
  "extensions": {
    "jira": {
      "version": "1.0.0",
      "source": "catalog",
      "manifest_hash": "sha256...",
      "enabled": true,
      "registered_commands": ["speckit.jira.specstoissues", ...],
      "installed_at": "2026-01-28T..."
    }
  }
}
```

### ExtensionManager

**모듈**: `specify_cli.extensions`

```python
from specify_cli.extensions import ExtensionManager

manager = ExtensionManager(project_root)
```

**메서드**:

```python
# Install from directory
manifest = manager.install_from_directory(
    source_dir: Path,
    speckit_version: str,
    register_commands: bool = True
)  # Returns: ExtensionManifest

# Install from ZIP
manifest = manager.install_from_zip(
    zip_path: Path,
    speckit_version: str
)  # Returns: ExtensionManifest

# Remove extension
success = manager.remove(
    extension_id: str,
    keep_config: bool = False
)  # Returns: bool

# List installed extensions
extensions = manager.list_installed()  # List[Dict]

# Get extension manifest
manifest = manager.get_extension(extension_id: str)  # Optional[ExtensionManifest]

# Check compatibility
manager.check_compatibility(
    manifest: ExtensionManifest,
    speckit_version: str
)  # Raises: CompatibilityError if incompatible
```

### CatalogEntry

**모듈**: `specify_cli.extensions`

활성 카탈로그 스택 내 개별 카탈로그 하나를 나타냅니다.

```python
from specify_cli.extensions import CatalogEntry

entry = CatalogEntry(
    url="https://example.com/catalog.json",
    name="default",
    priority=1,
    install_allowed=True,
    description="Built-in catalog of installable extensions",
)
```

**필드**:

| 필드 | 타입 | 설명 |
|-------|------|-------------|
| `url` | `str` | 카탈로그 URL (HTTPS를 사용해야 하며, localhost의 경우 HTTP 허용) |
| `name` | `str` | 사람이 읽을 수 있는 카탈로그 이름 |
| `priority` | `int` | 정렬 순서 (값이 낮을수록 우선순위가 높으며, 충돌 시 우선함) |
| `install_allowed` | `bool` | 이 카탈로그에서 확장을 설치할 수 있는지 여부 |
| `description` | `str` | 카탈로그에 대한 사람이 읽을 수 있는 설명 (선택 사항, 기본값: 빈 문자열) |

### ExtensionCatalog

**모듈**: `specify_cli.extensions`

```python
from specify_cli.extensions import ExtensionCatalog

catalog = ExtensionCatalog(project_root)
```

**클래스 속성**:

```python
ExtensionCatalog.DEFAULT_CATALOG_URL    # default catalog URL
ExtensionCatalog.COMMUNITY_CATALOG_URL  # community catalog URL
```

**메서드**:

```python
# Get the ordered list of active catalogs
entries = catalog.get_active_catalogs()  # List[CatalogEntry]

# Fetch catalog (primary catalog, backward compat)
catalog_data = catalog.fetch_catalog(force_refresh: bool = False)  # Dict

# Search extensions across all active catalogs
# Each result includes _catalog_name and _install_allowed
results = catalog.search(
    query: Optional[str] = None,
    tag: Optional[str] = None,
    author: Optional[str] = None,
    verified_only: bool = False
)  # Returns: List[Dict]  — each dict includes _catalog_name, _install_allowed

# Get extension info (searches all active catalogs)
# Returns None if not found; includes _catalog_name and _install_allowed
ext_info = catalog.get_extension_info(extension_id: str)  # Optional[Dict]

# Check cache validity (primary catalog)
is_valid = catalog.is_cache_valid()  # bool

# Clear all catalog caches
catalog.clear_cache()
```

**결과 주석 필드**:

`search()`와 `get_extension_info()`가 반환하는 각 확장 dict에는 다음이 포함됩니다:

| 필드 | 타입 | 설명 |
|-------|------|-------------|
| `_catalog_name` | `str` | 소스 카탈로그의 이름 |
| `_install_allowed` | `bool` | 이 카탈로그로부터의 설치 허용 여부 |

**카탈로그 설정 파일** (`.specify/extension-catalogs.yml`):

```yaml
catalogs:
  - name: "default"
    url: "https://raw.githubusercontent.com/github/spec-kit/main/extensions/catalog.json"
    priority: 1
    install_allowed: true
    description: "Built-in catalog of installable extensions"
  - name: "community"
    url: "https://raw.githubusercontent.com/github/spec-kit/main/extensions/catalog.community.json"
    priority: 2
    install_allowed: false
    description: "Community-contributed extensions (discovery only)"
```

### HookExecutor

**모듈**: `specify_cli.extensions`

```python
from specify_cli.extensions import HookExecutor

hook_executor = HookExecutor(project_root)
```

**메서드**:

```python
# Get project config
config = hook_executor.get_project_config()  # Dict

# Save project config
hook_executor.save_project_config(config: Dict)

# Register hooks
hook_executor.register_hooks(manifest: ExtensionManifest)

# Unregister hooks
hook_executor.unregister_hooks(extension_id: str)

# Get hooks for event
hooks = hook_executor.get_hooks_for_event(event_name: str)  # List[Dict]

# Check if hook should execute
should_run = hook_executor.should_execute_hook(hook: Dict)  # bool

# Format hook message
message = hook_executor.format_hook_message(
    event_name: str,
    hooks: List[Dict]
)  # str
```

### CommandRegistrar

**모듈**: `specify_cli.extensions`

```python
from specify_cli.extensions import CommandRegistrar

registrar = CommandRegistrar()
```

**메서드**:

```python
# Register commands for Claude Code
registered = registrar.register_commands_for_claude(
    manifest: ExtensionManifest,
    extension_dir: Path,
    project_root: Path
)  # Returns: List[str] (command names)

# Parse frontmatter
frontmatter, body = registrar.parse_frontmatter(content: str)

# Render frontmatter
yaml_text = registrar.render_frontmatter(frontmatter: Dict)  # str
```

---

## 명령 파일 형식

### 범용 명령 형식

**파일**: `commands/{command-name}.md`

```markdown
---
description: "Command description"
tools:
  - 'mcp-server/tool_name'
  - 'other-mcp-server/other_tool'
---

# Command Title

Command documentation in Markdown.

## Prerequisites

1. Requirement 1
2. Requirement 2

## User Input

$ARGUMENTS

## Steps

### Step 1: Description

Instruction text...

\`\`\`bash
# Shell commands
\`\`\`

### Step 2: Another Step

More instructions...

## Configuration Reference

Information about configuration options.

## Notes

Additional notes and tips.
```

### Frontmatter 필드

```yaml
description: string   # Required, brief command description
tools: [string]       # Optional, MCP tools required
```

### 특수 변수

- `$ARGUMENTS` - 사용자가 제공한 인수를 위한 플레이스홀더
- 확장 컨텍스트가 자동으로 주입됨:

  ```markdown
  <!-- Extension: {extension-id} -->
  <!-- Config: .specify/extensions/{extension-id}/ -->
  ```

---

## 설정 스키마

### 확장 설정 파일

**파일**: `.specify/extensions/{extension-id}/{extension-id}-config.yml`

확장은 자체 설정 스키마를 정의합니다. 일반적인 패턴은 다음과 같습니다:

```yaml
# Connection settings
connection:
  url: string
  api_key: string

# Project settings
project:
  key: string
  workspace: string

# Feature flags
features:
  enabled: boolean
  auto_sync: boolean

# Defaults
defaults:
  labels: [string]
  assignee: string

# Custom fields
field_mappings:
  internal_name: "external_field_id"
```

### 설정 레이어

1. **확장 기본값** (`extension.yml`의 `defaults` 섹션)
2. **프로젝트 설정** (`{extension-id}-config.yml`)
3. **로컬 재정의** (`{extension-id}-config.local.yml`, gitignore 처리됨)
4. **환경 변수** (`SPECKIT_{EXTENSION}_*`)

### 환경 변수 패턴

형식: `SPECKIT_{EXTENSION}_{KEY}`

예시:

- `SPECKIT_JIRA_PROJECT_KEY`
- `SPECKIT_LINEAR_API_KEY`
- `SPECKIT_GITHUB_TOKEN`

---

## Hook 시스템

### Hook 정의

각 이벤트는 단일 hook 매핑 또는 매핑 목록을 받을 수 있습니다. 목록을 사용하면 동일한 이벤트에 여러 명령을 등록할 수 있습니다.

**단일 매핑 (extension.yml 내)**:

```yaml
hooks:
  after_tasks:
    command: "speckit.jira.specstoissues"
    optional: true
    prompt: "Create Jira issues from tasks?"
    description: "Automatically create Jira hierarchy"
    condition: null
```

**우선순위를 포함한 매핑 목록**:

```yaml
hooks:
  after_plan:
    - command: "speckit.my-ext.verify"
      priority: 5
      optional: false
      description: "Verify the plan"
    - command: "speckit.my-ext.report"
      priority: 10
      optional: true
      prompt: "Generate the report?"
      description: "Generate a report from the plan"
```

하나의 매니페스트 목록 내에서 `command`가 중복되면 "마지막이 우선"으로 취급되어 맨 뒤로 이동하며, 이로써 우선순위가 같은 항목 간의 동점도 작성 순서에 따라 해소됩니다.

### Hook 이벤트

표준 이벤트(코어에 의해 정의됨):

- `before_specify` - 명세 생성 이전
- `after_specify` - 명세 생성 이후
- `before_plan` - 구현 계획 수립 이전
- `after_plan` - 구현 계획 수립 이후
- `before_tasks` - 작업 생성 이전
- `after_tasks` - 작업 생성 이후
- `before_implement` - 구현 이전
- `after_implement` - 구현 이후
- `before_analyze` - 교차 아티팩트 분석 이전
- `after_analyze` - 교차 아티팩트 분석 이후
- `before_checklist` - 체크리스트 생성 이전
- `after_checklist` - 체크리스트 생성 이후
- `before_clarify` - 명세 명확화 이전
- `after_clarify` - 명세 명확화 이후
- `before_constitution` - 헌장(constitution) 업데이트 이전
- `after_constitution` - 헌장(constitution) 업데이트 이후
- `before_taskstoissues` - 작업-이슈 변환 이전
- `after_taskstoissues` - 작업-이슈 변환 이후

### Hook 설정

**`.specify/extensions.yml` 내**:

```yaml
hooks:
  after_tasks:
    - extension: jira
      command: speckit.jira.specstoissues
      enabled: true
      optional: true
      prompt: "Create Jira issues from tasks?"
      description: "..."
      condition: null
```

### Hook 메시지 형식

```markdown
## Extension Hooks

**Optional Hook**: {extension}
Command: `/{command}`
Description: {description}

Prompt: {prompt}
To execute: `/{command}`
```

또는 필수(mandatory) hook의 경우:

```markdown
**Automatic Hook**: {extension}
Executing: `/{command}`
EXECUTE_COMMAND: {command}
```

---

## CLI 명령어

### extension list

**사용법**: `specify extension list [OPTIONS]`

**옵션**:

- `--available` - 카탈로그에서 사용 가능한 확장 표시
- `--all` - 설치된 확장과 사용 가능한 확장을 모두 표시

**출력**: 메타데이터가 포함된 설치된 확장 목록

### extension catalog list

**사용법**: `specify extension catalog list`

현재 카탈로그 스택에 있는 모든 활성 카탈로그를 나열하며, 이름, 설명, URL, 우선순위, `install_allowed` 상태를 표시합니다.

### extension catalog add

**사용법**: `specify extension catalog add URL [OPTIONS]`

**옵션**:

- `--name NAME` - 카탈로그 이름 (필수)
- `--priority INT` - 우선순위 (값이 낮을수록 우선순위가 높음, 기본값: 10)
- `--install-allowed / --no-install-allowed` - 이 카탈로그에서 설치 허용 여부 (기본값: false)
- `--description TEXT` - 카탈로그에 대한 선택적 설명

**인수**:

- `URL` - 카탈로그 URL (HTTPS를 사용해야 함)

`.specify/extension-catalogs.yml`에 카탈로그 항목을 추가합니다.

### extension catalog remove

**사용법**: `specify extension catalog remove NAME`

**인수**:

- `NAME` - 제거할 카탈로그 이름

`.specify/extension-catalogs.yml`에서 카탈로그 항목을 제거합니다.

### extension add

**사용법**: `specify extension add EXTENSION [OPTIONS]`

**옵션**:

- `--from URL` - 사용자 지정 URL에서 설치
- `--dev PATH` - 로컬 디렉터리에서 설치

**인수**:

- `EXTENSION` - 확장 이름 또는 URL

**참고**: `install_allowed: false`로 설정된 카탈로그의 확장은 이 명령을 통해 설치할 수 없습니다.

### extension remove

**사용법**: `specify extension remove EXTENSION [OPTIONS]`

**옵션**:

- `--keep-config` - 설정 파일 보존
- `--force` - 확인 절차 생략

**인수**:

- `EXTENSION` - 확장 ID

### extension search

**사용법**: `specify extension search [QUERY] [OPTIONS]`

모든 활성 카탈로그를 동시에 검색합니다. 결과에는 소스 카탈로그 이름과 install_allowed 상태가 포함됩니다.

**옵션**:

- `--tag TAG` - 태그로 필터링
- `--author AUTHOR` - 작성자로 필터링
- `--verified` - 검증된 확장만 표시

**인수**:

- `QUERY` - 선택적 검색어

### extension info

**사용법**: `specify extension info EXTENSION`

소스 카탈로그와 install_allowed 상태를 표시합니다.

**인수**:

- `EXTENSION` - 확장 ID

### extension update

**사용법**: `specify extension update [EXTENSION]`

**인수**:

- `EXTENSION` - 선택적, 확장 ID (기본값: 전체)

### extension enable

**사용법**: `specify extension enable EXTENSION`

**인수**:

- `EXTENSION` - 확장 ID

### extension disable

**사용법**: `specify extension disable EXTENSION`

**인수**:

- `EXTENSION` - 확장 ID

---

## 예외

### ValidationError

확장 매니페스트 검증이 실패했을 때 발생합니다.

```python
from specify_cli.extensions import ValidationError

try:
    manifest = ExtensionManifest(path)
except ValidationError as e:
    print(f"Invalid manifest: {e}")
```

### CompatibilityError

확장이 현재 spec-kit 버전과 호환되지 않을 때 발생합니다.

```python
from specify_cli.extensions import CompatibilityError

try:
    manager.check_compatibility(manifest, "0.1.0")
except CompatibilityError as e:
    print(f"Incompatible: {e}")
```

### ExtensionError

확장 관련 모든 오류의 기본 예외입니다.

```python
from specify_cli.extensions import ExtensionError

try:
    manager.install_from_directory(path, "0.1.0")
except ExtensionError as e:
    print(f"Extension error: {e}")
```

---

## 버전 함수

### version_satisfies

버전이 지정자를 만족하는지 확인합니다.

```python
from specify_cli.extensions import version_satisfies

# True if 1.2.3 satisfies >=1.0.0,<2.0.0
satisfied = version_satisfies("1.2.3", ">=1.0.0,<2.0.0")  # bool
```

---

## 파일 시스템 레이아웃

```text
.specify/
├── extensions/
│   ├── .registry               # Extension registry (JSON)
│   ├── .cache/                 # Catalog cache
│   │   ├── catalog.json
│   │   └── catalog-metadata.json
│   ├── .backup/                # Config backups
│   │   └── {ext}-{config}.yml
│   ├── {extension-id}/         # Extension directory
│   │   ├── extension.yml       # Manifest
│   │   ├── {ext}-config.yml    # User config
│   │   ├── {ext}-config.local.yml  # Local overrides (gitignored)
│   │   ├── {ext}-config.template.yml  # Template
│   │   ├── commands/           # Command files
│   │   │   └── *.md
│   │   ├── scripts/            # Helper scripts
│   │   │   └── *.sh
│   │   ├── docs/               # Documentation
│   │   └── README.md
│   └── extensions.yml          # Project extension config
└── scripts/                    # (existing spec-kit)

.claude/
└── commands/
    └── speckit.{ext}.{cmd}.md  # Registered commands
```

---

*Last Updated: 2026-01-28*
*API Version: 1.0*
*Spec Kit Version: 0.1.0*
