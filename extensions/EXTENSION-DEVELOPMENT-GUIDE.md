# Extension Development Guide

Spec Kit 확장(extension)을 만들기 위한 가이드입니다.

---

## 빠른 시작

### 1. 확장 디렉터리 생성

```bash
mkdir my-extension
cd my-extension
```

### 2. `extension.yml` 매니페스트 생성

```yaml
schema_version: "1.0"

extension:
  id: "my-ext"                          # Lowercase, alphanumeric + hyphens only
  name: "My Extension"
  version: "1.0.0"                      # Semantic versioning
  description: "My custom extension"
  author: "Your Name"
  repository: "https://github.com/you/spec-kit-my-ext"
  license: "MIT"

requires:
  speckit_version: ">=0.1.0"            # Minimum spec-kit version
  tools:                                # Optional: External tools required
    - name: "my-tool"
      required: true
      version: ">=1.0.0"
  commands:                             # Optional: Core commands needed
    - "speckit.tasks"

provides:
  commands:
    - name: "speckit.my-ext.hello"      # Must follow pattern: speckit.{ext-id}.{cmd}
      file: "commands/hello.md"
      description: "Say hello"
      aliases: ["speckit.my-ext.hi"]    # Optional aliases, same pattern

  config:                               # Optional: Config files
    - name: "my-ext-config.yml"
      template: "my-ext-config.template.yml"
      description: "Extension configuration"
      required: false

hooks:                                  # Optional: Integration hooks
  after_tasks:
    command: "speckit.my-ext.hello"
    optional: true
    prompt: "Run hello command?"

tags:                                   # Optional: For catalog search
  - "example"
  - "utility"
```

### 3. 명령 디렉터리 생성

```bash
mkdir commands
```

### 4. 명령 파일 생성

**파일**: `commands/hello.md`

```markdown
---
description: "Say hello command"
tools:                              # Optional: AI tools this command uses
  - 'some-tool/function'
scripts:                            # Optional: Helper scripts
  sh: ../../scripts/bash/helper.sh
  ps: ../../scripts/powershell/helper.ps1
---

# Hello Command

This command says hello!

## User Input

$ARGUMENTS

## Steps

1. Greet the user
2. Show extension is working

```bash
echo "Hello from my extension!"
echo "Arguments: $ARGUMENTS"
```

## Extension Configuration

Load extension config from `.specify/extensions/my-ext/my-ext-config.yml`.

### 5. 로컬에서 테스트

```bash
cd /path/to/spec-kit-project
specify extension add --dev /path/to/my-extension
```

### 6. 설치 확인

```bash
specify extension list

# Should show:
#  ✓ My Extension (v1.0.0)
#     My custom extension
#     Commands: 1 | Hooks: 1 | Status: Enabled
```

### 7. 명령 테스트

Claude를 사용하는 경우:

```bash
claude
> /speckit.my-ext.hello world
```

이 명령은 `.claude/commands/speckit.my-ext.hello.md`에서 사용할 수 있습니다.

---

## 매니페스트 스키마 참조

### 필수 필드

#### `schema_version`

확장 매니페스트 스키마 버전입니다. 현재 값: `"1.0"`

#### `extension`

확장 메타데이터 블록입니다.

**필수 하위 필드**:

- `id`: 확장 식별자 (소문자, 영숫자, 하이픈)
- `name`: 사람이 읽을 수 있는 이름
- `version`: 시맨틱 버전 (예: "1.0.0")
- `description`: 짧은 설명

**선택 하위 필드**:

- `author`: 확장 작성자
- `repository`: 소스 코드 URL
- `license`: SPDX 라이선스 식별자
- `homepage`: 확장 홈페이지 URL

#### `requires`

호환성 요구 사항입니다.

**필수 하위 필드**:

- `speckit_version`: 시맨틱 버전 지정자 (예: ">=0.1.0,<2.0.0")

**선택 하위 필드**:

- `tools`: 필요한 외부 도구 (도구 객체 배열)
- `commands`: 필요한 코어 spec-kit 명령 (명령 이름 배열)
- `scripts`: 필요한 코어 스크립트 (스크립트 이름 배열)

#### `provides`

확장이 제공하는 항목입니다.

**선택 하위 필드**:

- `commands`: 명령 객체 배열 (최소 하나의 명령 또는 hook이 필요함)

**명령 객체**:

- `name`: 명령 이름 (`speckit.{ext-id}.{command}`과 일치해야 함)
- `file`: 명령 파일 경로 (확장 루트 기준 상대 경로)
- `description`: 명령 설명 (선택 사항)
- `aliases`: 대체 명령 이름 (선택 사항, 배열; 각각 `speckit.{ext-id}.{command}`과 일치해야 함)

### 선택 필드

#### `hooks`

자동 실행을 위한 통합 hook입니다.

사용 가능한 hook 지점:

- `before_specify` / `after_specify`: 명세 생성 이전/이후
- `before_plan` / `after_plan`: 구현 계획 수립 이전/이후
- `before_tasks` / `after_tasks`: 작업 생성 이전/이후
- `before_implement` / `after_implement`: 구현 이전/이후
- `before_analyze` / `after_analyze`: 교차 아티팩트 분석 이전/이후
- `before_checklist` / `after_checklist`: 체크리스트 생성 이전/이후
- `before_clarify` / `after_clarify`: 명세 명확화 이전/이후
- `before_constitution` / `after_constitution`: 헌장(constitution) 업데이트 이전/이후
- `before_taskstoissues` / `after_taskstoissues`: 작업-이슈 변환 이전/이후

각 이벤트는 단일 hook 객체 또는 hook 객체 목록(하나의 이벤트에 여러 명령)을 받을 수 있습니다.

Hook 객체:

- `command`: 실행할 명령 (일반적으로 `provides.commands`에서 가져오지만, 등록된 임의의 명령을 참조할 수도 있음)
- `priority`: 이벤트 내 실행 순서 (정수 ≥ 1, 기본값 10; 값이 낮을수록 먼저 실행; 우선순위가 같으면 작성 순서를 유지)
- `optional`: true인 경우, 실행 전에 사용자에게 확인을 요청
- `prompt`: 선택적 hook을 위한 프롬프트 텍스트
- `description`: Hook 설명
- `condition`: 실행 조건 (향후 지원 예정)

#### `tags`

카탈로그 검색을 위한 태그 배열입니다.

#### `defaults`

기본 확장 설정 값입니다.

#### `config_schema`

확장 설정을 검증하기 위한 JSON Schema입니다.

---

## 명령 파일 형식

### Frontmatter (YAML)

```yaml
---
description: "Command description"          # Required
tools:                                      # Optional
  - 'tool-name/function'
scripts:                                    # Optional
  sh: ../../scripts/bash/helper.sh
  ps: ../../scripts/powershell/helper.ps1
---
```

### 본문 (Markdown)

특수 플레이스홀더가 포함된 표준 Markdown을 사용합니다:

- `$ARGUMENTS`: 사용자가 제공한 인수
- `{SCRIPT}`: 등록 과정에서 스크립트 경로로 치환됨

**예시**:

````markdown
## Steps

1. Parse arguments
2. Execute logic

```bash
args="$ARGUMENTS"
echo "Running with args: $args"
```
````

### 스크립트 경로 재작성

확장 명령은 등록 과정에서 재작성되는 상대 경로를 사용합니다:

**확장 내부**:

```yaml
scripts:
  sh: ../../scripts/bash/helper.sh
```

**등록 후**:

```yaml
scripts:
  sh: .specify/scripts/bash/helper.sh
```

이를 통해 스크립트가 코어 spec-kit 스크립트를 참조할 수 있습니다.

---

## 설정 파일

### 설정 템플릿

**파일**: `my-ext-config.template.yml`

```yaml
# My Extension Configuration
# Copy this to my-ext-config.yml and customize

# Example configuration
api:
  endpoint: "https://api.example.com"
  timeout: 30

features:
  feature_a: true
  feature_b: false

credentials:
  # DO NOT commit credentials!
  # Use environment variables instead
  api_key: "${MY_EXT_API_KEY}"
```

### 설정 로딩

명령 내에서 다음과 같은 계층적 우선순위로 설정을 로드합니다:

1. 확장 기본값 (`extension.yml` → `defaults`)
2. 프로젝트 설정 (`.specify/extensions/my-ext/my-ext-config.yml`)
3. 로컬 재정의 (`.specify/extensions/my-ext/my-ext-config.local.yml` - gitignore 처리됨)
4. 환경 변수 (`SPECKIT_MY_EXT_*`)

**로딩 스크립트 예시**:

```bash
#!/usr/bin/env bash
EXT_DIR=".specify/extensions/my-ext"

# Load and merge config
config=$(yq eval '.' "$EXT_DIR/my-ext-config.yml" -o=json)

# Apply env overrides
if [ -n "${SPECKIT_MY_EXT_API_KEY:-}" ]; then
  config=$(echo "$config" | jq ".api.api_key = \"$SPECKIT_MY_EXT_API_KEY\"")
fi

echo "$config"
```

---

## `.extensionignore`로 파일 제외하기

확장 작성자는 확장 루트에 `.extensionignore` 파일을 만들어, 사용자가 `specify extension add`로 확장을 설치할 때 특정 파일과 폴더가 복사되지 않도록 제외할 수 있습니다. 이는 개발 전용 파일(테스트, CI 설정, 문서 소스 등)을 설치된 사본에서 제외하는 데 유용합니다.

### 형식

이 파일은 [`pathspec`](https://pypi.org/project/pathspec/) 라이브러리를 기반으로 하는 `.gitignore` 호환 패턴(한 줄에 하나씩)을 사용합니다:

- 빈 줄은 무시됩니다
- `#`으로 시작하는 줄은 주석입니다
- `*`는 `/`를 **제외한** 모든 문자와 일치합니다 (디렉터리 경계를 넘지 않음)
- `**`는 0개 이상의 디렉터리와 일치합니다 (예: `docs/**/*.draft.md`)
- `?`는 `/`를 제외한 임의의 단일 문자와 일치합니다
- 끝에 오는 `/`는 패턴을 디렉터리에만 적용되도록 제한합니다
- `/`를 포함하는 패턴(끝의 슬래시 제외)은 확장 루트를 기준으로 고정됩니다
- `/`가 없는 패턴은 트리 내 임의의 깊이에서 일치합니다
- `!`는 이전에 제외된 패턴을 부정합니다 (파일을 다시 포함시킴)
- 패턴 내 백슬래시는 크로스 플랫폼 호환성을 위해 슬래시로 정규화됩니다
- `.extensionignore` 파일 자체는 항상 자동으로 제외됩니다

### 예시

```gitignore
# .extensionignore

# Development files
tests/
.github/
.gitignore

# Build artifacts
__pycache__/
*.pyc
dist/

# Documentation source (keep only the built README)
docs/
CONTRIBUTING.md
```

### 패턴 매칭

| 패턴 | 일치 대상 | 일치하지 않는 대상 |
|---------|---------|----------------|
| `*.pyc` | 모든 디렉터리 내의 모든 `.pyc` 파일 | — |
| `tests/` | `tests` 디렉터리(및 그 안의 모든 내용) | `tests`라는 이름의 파일 |
| `docs/*.draft.md` | `docs/api.draft.md` (`docs/` 바로 아래) | `docs/sub/api.draft.md` (하위 디렉터리) |
| `.env` | 모든 레벨의 `.env` 파일 | — |
| `!README.md` | 이전 패턴에 의해 제외되었더라도 `README.md`를 다시 포함시킴 | — |
| `docs/**/*.draft.md` | `docs/api.draft.md`, `docs/sub/api.draft.md` | — |

### 지원되지 않는 기능

다음 `.gitignore` 기능은 이 맥락에서는 **적용되지 않습니다**:

- **다중 `.extensionignore` 파일**: 확장 루트에 있는 단일 파일만 지원됩니다 (`.gitignore`는 하위 디렉터리의 파일도 지원함)
- **`$GIT_DIR/info/exclude` 및 `core.excludesFile`**: Git 전용 기능이며, 여기에는 대응되는 기능이 없습니다
- **제외된 디렉터리 내부의 부정(negation)**: 파일 복사에 `shutil.copytree`를 사용하기 때문에, 디렉터리를 제외하면 해당 디렉터리로의 재귀 진입 자체가 완전히 차단됩니다. 부정 패턴으로는 이미 제외된 디렉터리 내부의 파일을 다시 포함시킬 수 없습니다. 예를 들어 `tests/`에 이어 `!tests/important.py`를 조합해도 `tests/important.py`는 **보존되지 않습니다** — `tests/` 디렉터리는 루트 레벨에서 건너뛰어지며 그 내용은 전혀 평가되지 않습니다. 이를 우회하려면 디렉터리 자체를 제외하는 대신 디렉터리 내용을 개별적으로 제외해야 합니다 (예: `tests/`가 아니라 `tests/*.pyc`와 `tests/.cache/`).

---

## 검증 규칙

### 확장 ID

- **패턴**: `^[a-z0-9-]+$`
- **유효한 예**: `my-ext`, `tool-123`, `awesome-plugin`
- **잘못된 예**: `MyExt` (대문자), `my_ext` (밑줄), `my ext` (공백)

### 확장 버전

- **형식**: 시맨틱 버저닝 (MAJOR.MINOR.PATCH)
- **유효한 예**: `1.0.0`, `0.1.0`, `2.5.3`
- **잘못된 예**: `1.0`, `v1.0.0`, `1.0.0-beta`

### 명령 이름

- **패턴**: `^speckit\.[a-z0-9-]+\.[a-z0-9-]+$`
- **유효한 예**: `speckit.my-ext.hello`, `speckit.tool.cmd`
- **잘못된 예**: `my-ext.hello` (접두사 누락), `speckit.hello` (확장 네임스페이스 없음)

### 명령 파일 경로

- **확장 루트 기준 상대 경로여야 함**
- **유효한 예**: `commands/hello.md`, `commands/subdir/cmd.md`
- **잘못된 예**: `/absolute/path.md`, `../outside.md`

---

## 확장 테스트

### 수동 테스트

1. **테스트 확장 생성**
2. **로컬 설치**:

   ```bash
   specify extension add --dev /path/to/extension
   ```

3. **설치 확인**:

   ```bash
   specify extension list
   ```

4. AI 에이전트로 **명령 테스트**
5. **명령 등록 확인**:

   ```bash
   ls .claude/commands/speckit.my-ext.*
   ```

6. **확장 제거**:

   ```bash
   specify extension remove my-ext
   ```

### 자동화 테스트

확장을 위한 테스트를 작성합니다:

```python
# tests/test_my_extension.py
import pytest
from pathlib import Path
from specify_cli.extensions import ExtensionManifest

def test_manifest_valid():
    """Test extension manifest is valid."""
    manifest = ExtensionManifest(Path("extension.yml"))
    assert manifest.id == "my-ext"
    assert len(manifest.commands) >= 1

def test_command_files_exist():
    """Test all command files exist."""
    manifest = ExtensionManifest(Path("extension.yml"))
    for cmd in manifest.commands:
        cmd_file = Path(cmd["file"])
        assert cmd_file.exists(), f"Command file not found: {cmd_file}"
```

---

## 배포

### 옵션 1: GitHub 저장소

1. **저장소 생성**: `spec-kit-my-ext`
2. **파일 추가**:

   ```text
   spec-kit-my-ext/
   ├── extension.yml
   ├── commands/
   ├── scripts/
   ├── docs/
   ├── README.md
   ├── LICENSE
   └── CHANGELOG.md
   ```

3. **릴리스 생성**: 버전으로 태그 지정 (예: `v1.0.0`)
4. **저장소에서 설치**:

   ```bash
   git clone https://github.com/you/spec-kit-my-ext
   specify extension add --dev spec-kit-my-ext/
   ```

### 옵션 2: ZIP 아카이브 (향후 지원 예정)

ZIP 아카이브를 생성하고 GitHub Releases에서 호스팅합니다:

```bash
zip -r spec-kit-my-ext-1.0.0.zip extension.yml commands/ scripts/ docs/
```

사용자는 다음과 같이 설치합니다:

```bash
specify extension add <extension-name> --from https://github.com/.../spec-kit-my-ext-1.0.0.zip
```

### 옵션 3: 커뮤니티 참조 카탈로그

공개 검색을 위해 커뮤니티 카탈로그에 제출합니다:

1. 확장에 대한 **GitHub 릴리스 생성**
2. [Extension Submission](https://github.com/github/spec-kit/issues/new?template=extension_submission.yml) 템플릿을 사용하여 **이슈 등록**
3. **검토 후**, 관리자가 카탈로그를 업데이트하면 확장을 사용할 수 있게 됩니다:
   - 사용자는 `catalog.community.json`을 탐색하여 확장을 발견할 수 있습니다
   - 사용자는 항목을 자신의 `catalog.json`에 복사합니다
   - 사용자는 다음 명령으로 설치합니다: `specify extension add my-ext` (자신의 카탈로그에서)

자세한 제출 방법은 [Extension Publishing Guide](EXTENSION-PUBLISHING-GUIDE.md)를 참조하십시오.

---

## 모범 사례

### 명명 규칙

- **확장 ID**: 설명적이고 하이픈으로 구분된 이름 사용 (`jira-integration`, `ji`가 아님)
- **명령**: 동사-명사 패턴 사용 (`create-issue`, `sync-status`)
- **설정 파일**: 확장 ID와 일치시킴 (`jira-config.yml`)

### 문서화

- **README.md**: 개요, 설치, 사용법
- **CHANGELOG.md**: 버전 이력
- **docs/**: 상세 가이드
- **명령 설명**: 명확하고 간결하게

### 버전 관리

- **SemVer를 따름**: `MAJOR.MINOR.PATCH`
- **MAJOR**: 호환성이 깨지는 변경
- **MINOR**: 신규 기능
- **PATCH**: 버그 수정

### 보안

- **비밀 정보 커밋 금지**: 환경 변수를 사용
- **입력값 검증**: 사용자 인수를 정제(sanitize)
- **권한 문서화**: 어떤 파일/API에 접근하는지 명시

### 호환성

- **버전 범위 지정**: 정확한 버전을 강제하지 않음
- **여러 버전으로 테스트**: 호환성 보장
- **점진적 성능 저하(graceful degradation)**: 누락된 기능 처리

---

## 확장 예시

### 최소 확장

가능한 가장 작은 확장:

```yaml
# extension.yml
schema_version: "1.0"
extension:
  id: "minimal"
  name: "Minimal Extension"
  version: "1.0.0"
  description: "Minimal example"
requires:
  speckit_version: ">=0.1.0"
provides:
  commands:
    - name: "speckit.minimal.hello"
      file: "commands/hello.md"
```

````markdown
<!-- commands/hello.md -->
---
description: "Hello command"
---

# Hello World

```bash
echo "Hello, $ARGUMENTS!"
```
````

### 설정을 포함한 확장

설정을 사용하는 확장:

```yaml
# extension.yml
# ... metadata ...
provides:
  config:
    - name: "tool-config.yml"
      template: "tool-config.template.yml"
      required: true
```

```yaml
# tool-config.template.yml
api_endpoint: "https://api.example.com"
timeout: 30
```

````markdown
<!-- commands/use-config.md -->
# Use Config

Load config:
```bash
config_file=".specify/extensions/tool/tool-config.yml"
endpoint=$(yq eval '.api_endpoint' "$config_file")
echo "Using endpoint: $endpoint"
```
````

### Hook을 포함한 확장

자동으로 실행되는 확장:

```yaml
# extension.yml
hooks:
  after_tasks:
    command: "speckit.auto.analyze"
    optional: false  # Always run
    description: "Analyze tasks after generation"
```

하나의 이벤트에 등록된 여러 명령이 `priority`(값이 낮을수록 먼저 실행) 순서로 실행됩니다:

```yaml
# extension.yml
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

---

## 문제 해결

### 확장이 설치되지 않는 경우

**오류**: `Invalid extension ID`

- **해결**: 소문자, 영숫자, 하이픈만 사용

**오류**: `Extension requires spec-kit >=0.2.0`

- **해결**: `uv tool install specify-cli --force --from git+https://github.com/github/spec-kit.git`로 spec-kit을 업데이트하십시오. PyPI에 있는 단독 `specify-cli` 패키지는 이와 무관한 별개의 프로젝트입니다 — `--from git+...` 없이 설치하면 `extension`, `preset` 등의 spec-kit 명령이 포함되지 않은 스텁 CLI가 설치됩니다.

**오류**: `Command file not found`

- **해결**: 매니페스트에 명시된 경로에 명령 파일이 존재하는지 확인

### 명령이 등록되지 않는 경우

**증상**: AI 에이전트에 명령이 나타나지 않음

**확인 사항**:

1. `.claude/commands/` 디렉터리가 존재하는지
2. 확장이 성공적으로 설치되었는지
3. 명령이 레지스트리에 등록되었는지:

   ```bash
   cat .specify/extensions/.registry
   ```

**해결**: 등록을 다시 트리거하기 위해 확장을 재설치

### 설정이 로드되지 않는 경우

**확인 사항**:

1. 설정 파일이 존재하는지: `.specify/extensions/{ext-id}/{ext-id}-config.yml`
2. YAML 구문이 유효한지: `yq eval '.' config.yml`
3. 환경 변수가 올바르게 설정되었는지

---

## 도움 받기

- **이슈**: GitHub 저장소에 버그를 신고하십시오
- **토론**: GitHub Discussions에서 질문하십시오
- **예시**: 전체 기능을 갖춘 예시는 `spec-kit-jira`를 참조하십시오 (Phase B)

---

## 다음 단계

1. 이 가이드를 따라 **확장 생성**
2. `--dev` 플래그로 **로컬 테스트**
3. 커뮤니티와 **공유** (GitHub, 카탈로그)
4. 피드백을 바탕으로 **반복 개선**

Happy extending! 🚀
