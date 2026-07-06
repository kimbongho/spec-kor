# AGENTS.md

## Spec Kit와 Specify 소개

**GitHub Spec Kit**은 Spec-Driven Development(SDD, 스펙 기반 개발)를 구현하기 위한 종합 툴킷입니다. SDD는 구현에 앞서 명확한 스펙을 작성하는 것을 강조하는 방법론입니다. 이 툴킷은 개발 팀이 구조화된 접근 방식으로 소프트웨어를 구축하도록 안내하는 템플릿, 스크립트, 워크플로우를 포함합니다.

**Specify CLI**는 Spec Kit 프레임워크로 프로젝트를 부트스트랩하는 명령줄 인터페이스입니다. Spec-Driven Development 워크플로우를 지원하는 데 필요한 디렉터리 구조, 템플릿, AI 에이전트 통합을 설정합니다.

이 툴킷은 여러 AI 코딩 어시스턴트를 지원하므로, 팀은 일관된 프로젝트 구조와 개발 관행을 유지하면서 선호하는 도구를 사용할 수 있습니다.

---

## 통합 아키텍처

각 AI 에이전트는 `src/specify_cli/integrations/<key>/` 아래에 있는 독립적인 **통합 서브패키지(integration subpackage)**입니다. 이 서브패키지는 모든 메타데이터를 선언하고 베이스 클래스로부터 설정/해제 로직을 상속받는 단일 클래스를 노출합니다. 내장 통합은 `src/specify_cli/integrations/__init__.py`의 `_register_builtins()`를 통해 인스턴스화되어 전역 `INTEGRATION_REGISTRY`에 추가됩니다.

```text
src/specify_cli/integrations/
├── __init__.py            # INTEGRATION_REGISTRY + _register_builtins()
├── base.py                # IntegrationBase, MarkdownIntegration, TomlIntegration, YamlIntegration, SkillsIntegration
├── manifest.py            # IntegrationManifest (file tracking)
├── claude/                # Example: SkillsIntegration subclass
│   └── __init__.py        #   ClaudeIntegration class
├── gemini/                # Example: TomlIntegration subclass
│   └── __init__.py
├── kilocode/              # Example: MarkdownIntegration subclass
│   └── __init__.py
├── copilot/               # Example: IntegrationBase subclass (custom setup)
│   └── __init__.py
└── ...                    # One subpackage per supported agent
```

이 레지스트리는 **Python 통합 메타데이터의 단일 진실 공급원(single source of truth)**입니다. 지원되는 에이전트, 해당 디렉터리, 형식, 기능, 컨텍스트 파일은 Python 통합 계층을 위한 통합 클래스로부터 파생됩니다.

---

## 새 통합 추가하기

### 1. 베이스 클래스 선택

| 에이전트에 필요한 것 | 서브클래스 |
|---|---|
| 표준 마크다운 커맨드 (`.md`) | `MarkdownIntegration` |
| TOML 형식 커맨드 (`.toml`) | `TomlIntegration` |
| YAML 레시피 파일 (`.yaml`) | `YamlIntegration` |
| 스킬 디렉터리 (`speckit-<name>/SKILL.md`) | `SkillsIntegration` |
| 완전히 커스텀한 출력 (동반 파일, 설정 병합 등) | `IntegrationBase`를 직접 사용 |

대부분의 에이전트는 `MarkdownIntegration`만 있으면 되며, 메서드 재정의 없이도 사용할 수 있는 최소 서브클래스입니다.

### 2. 서브패키지 생성

`src/specify_cli/integrations/<package_dir>/__init__.py`를 생성합니다. 여기서 `<package_dir>`는 `<key>`로부터 파생된 Python에 안전한 디렉터리 이름입니다: 하이픈이 없는 경우 키를 그대로 사용하고(예: 키 `"gemini"` → `gemini/`), 하이픈이 있는 경우 하이픈을 밑줄로 대체합니다(예: 키 `"kiro-cli"` → `kiro_cli/`). `IntegrationBase.key` 클래스 속성은 항상 하이픈이 포함된 원래 값을 유지하는데, 이는 CLI와 레지스트리가 사용하는 값이기 때문입니다. CLI 기반 통합(`requires_cli: True`)의 경우, `key`는 실제 CLI 도구 이름(사용자가 설치하고 실행하는 실행 파일)과 일치해야 CLI 검사가 올바르게 해석할 수 있습니다. IDE 기반 통합(`requires_cli: False`)의 경우, 대신 정식 통합 식별자를 사용하십시오.

**최소 예시 — 마크다운 에이전트 (Kilo Code):**

```python
"""Kilo Code IDE integration."""

from ..base import MarkdownIntegration


class KilocodeIntegration(MarkdownIntegration):
    key = "kilocode"
    config = {
        "name": "Kilo Code",
        "folder": ".kilocode/",
        "commands_subdir": "workflows",
        "install_url": None,
        "requires_cli": False,
    }
    registrar_config = {
        "dir": ".kilocode/workflows",
        "format": "markdown",
        "args": "$ARGUMENTS",
        "extension": ".md",
    }
```

**TOML 에이전트 (Gemini):**

```python
"""Gemini CLI integration."""

from ..base import TomlIntegration


class GeminiIntegration(TomlIntegration):
    key = "gemini"
    config = {
        "name": "Gemini CLI",
        "folder": ".gemini/",
        "commands_subdir": "commands",
        "install_url": "https://github.com/google-gemini/gemini-cli",
        "requires_cli": True,
    }
    registrar_config = {
        "dir": ".gemini/commands",
        "format": "toml",
        "args": "{{args}}",
        "extension": ".toml",
    }
```

**스킬 에이전트 (Codex):**

```python
"""Codex CLI integration — skills-based agent."""

from __future__ import annotations

from ..base import IntegrationOption, SkillsIntegration


class CodexIntegration(SkillsIntegration):
    key = "codex"
    config = {
        "name": "Codex CLI",
        "folder": ".agents/",
        "commands_subdir": "skills",
        "install_url": "https://github.com/openai/codex",
        "requires_cli": True,
    }
    registrar_config = {
        "dir": ".agents/skills",
        "format": "markdown",
        "args": "$ARGUMENTS",
        "extension": "/SKILL.md",
    }

    @classmethod
    def options(cls) -> list[IntegrationOption]:
        return [
            IntegrationOption(
                "--skills",
                is_flag=True,
                default=True,
                help="Install as agent skills (default for Codex)",
            ),
        ]
```

#### 필수 필드

| 필드 | 위치 | 목적 |
|---|---|---|
| `key` | 클래스 속성 | 고유 식별자; CLI 기반 통합(`requires_cli: True`)의 경우 CLI 실행 파일 이름과 일치해야 함 |
| `config` | 클래스 속성 (dict) | 에이전트 메타데이터: `name`, `folder`, `commands_subdir`, `install_url`, `requires_cli` |
| `registrar_config` | 클래스 속성 (dict) | 커맨드 출력 설정: `dir`, `format`, `args` 플레이스홀더, 파일 `extension` |

**핵심 설계 규칙:** CLI 기반 통합(`requires_cli: True`)의 경우, `key`는 실제 실행 파일 이름이어야 합니다(예: `"cursor"`가 아니라 `"cursor-agent"`). 이렇게 하면 특별한 매핑 없이 `shutil.which(key)`가 CLI 도구 검사에 정상적으로 동작합니다. IDE 기반 통합(`requires_cli: False`)은 정식 식별자를 사용해야 합니다(예: `"kilocode"`, `"copilot"`).

### 3. 등록하기

`src/specify_cli/integrations/__init__.py`에서 `_register_builtins()` 내부에 import 하나와 `_register()` 호출 하나를 추가합니다. 두 목록 모두 알파벳순입니다:

```python
def _register_builtins() -> None:
    # -- Imports (alphabetical) -------------------------------------------
    from .claude import ClaudeIntegration
    # ...
    from .newagent import NewAgentIntegration   # ← add import
    # ...

    # -- Registration (alphabetical) --------------------------------------
    _register(ClaudeIntegration())
    # ...
    _register(NewAgentIntegration())            # ← add registration
    # ...
```

### 4. 컨텍스트 파일 동작

Specify CLI는 **에이전트 컨텍스트 상태를 전혀 유지하지 않습니다**. 통합 클래스는 `context_file`을 선언하지 **않으며**, CLI는 컨텍스트/지시 파일(`CLAUDE.md`, `AGENTS.md`, `.github/copilot-instructions.md` 등)을 생성, 업데이트, 제거, 해석, 마이그레이션하지 않습니다. 새 통합은 컨텍스트 처리와 관련해 아무것도 추가하지 않습니다.

컨텍스트 파일 내 "Spec Kit" 섹션 관리는 전적으로 번들된 `agent-context` 확장(`extensions/agent-context/`)이 담당하며, 이는 **완전한 옵트인(opt-in)** 방식입니다: `specify init`은 이를 설치하지 않습니다. 사용자는 표준 확장 명령을 통해 이를 추가/활성화하며, 그 이후로는 확장 자체의 번들 스크립트가 컨텍스트 섹션을 유지 관리합니다. 확장이 없거나 비활성화된 경우, Spec Kit의 어떤 것도 컨텍스트 파일을 건드리지 않습니다.

확장은 `.specify/extensions/agent-context/agent-context-config.yml`에 있는 자체 설정 파일을 읽습니다:

```yaml
# Path to the coding agent context file managed by this extension
context_file: CLAUDE.md

# Delimiters for the managed Spec Kit section
context_markers:
  start: "<!-- SPECKIT START -->"
  end: "<!-- SPECKIT END -->"
```

- Specify CLI는 이 설정을 작성하지 **않습니다**. `context_file`이 비어 있으면, 확장의 번들 스크립트(`extensions/agent-context/scripts/bash/update-agent-context.sh` 및 `.ps1`)가 확장 자체의 `agent-context-defaults.json` 맵에서 활성 통합의 키를 조회하여 스스로 값을 채웁니다. CLI 레지스트리는 전혀 참조되지 않으며 - 에이전트→컨텍스트 파일에 대한 모든 지식은 확장 내부에 존재합니다.
- `context_markers.{start,end}`는 확장의 스크립트에서만 읽히며, 기본값은 위에 표시된 Spec Kit 마커이고 `agent-context-config.yml`을 직접 편집하여 커스터마이즈할 수 있습니다.

이전 버전의 Spec Kit으로 생성된 기존 프로젝트도 계속 정상 동작합니다: 이전에 작성된 관리 섹션이나 확장 설정은 그대로 유지되며, 확장이 실행될 때만 업데이트됩니다.

에이전트가 표준과 다른 동작을 필요로 할 때만 커스텀 설정 로직을 추가하십시오. 통합은 더 이상 에이전트별 얇은 래퍼 스크립트나 공유 컨텍스트 업데이트 디스패처 스크립트를 필요로 하지 않습니다 - `agent-context` 확장은 완전히 범용적입니다.

### 5. 테스트하기

```bash
# Install into a test project
specify init my-project --integration <key>

# Verify files were created in the commands directory configured by
# config["folder"] + config["commands_subdir"] (for example, .kilocode/workflows/)
ls -R my-project/.kilocode/workflows/

# Uninstall cleanly
cd my-project && specify integration uninstall <key>
```

각 통합에는 `tests/integrations/test_integration_<key>.py`에 전용 테스트 파일도 있습니다. 키에 포함된 하이픈은 파일 이름에서 밑줄로 대체된다는 점에 유의하십시오(예: 키 `cursor-agent` → `test_integration_cursor_agent.py`, 키 `kiro-cli` → `test_integration_kiro_cli.py`). 다음과 같이 실행합니다:

```bash
pytest tests/integrations/test_integration_<key_with_underscores>.py -v
```

### 6. 선택적 재정의

베이스 클래스가 대부분의 작업을 자동으로 처리합니다. 에이전트가 표준 패턴에서 벗어나는 경우에만 재정의하십시오:

| 재정의 | 사용 시점 | 예시 |
|---|---|---|
| `command_filename(template_name)` | 커스텀 파일 이름 또는 확장자 | Copilot → `speckit.{name}.agent.md` |
| `options()` | `--integration-options`를 통한 통합별 CLI 플래그 | Codex → `--skills` 플래그, Copilot → `--skills` 플래그 |
| `setup()` | 커스텀 설치 로직 (동반 파일, 설정 병합) | Copilot → `.agent.md` + `.prompt.md` + `.vscode/settings.json` (기본값) 또는 `speckit-<name>/SKILL.md` (스킬 모드) |
| `teardown()` | 커스텀 제거 로직 | 거의 필요하지 않음; 베이스가 매니페스트에 기록된 파일을 처리 |

**예시 — Copilot (완전 커스텀 `setup`):**

Copilot은 `.agent.md` 커맨드를 생성하고, 동반 `.prompt.md` 파일을 만들고, `.vscode/settings.json`을 병합하기 때문에 `IntegrationBase`를 직접 확장합니다. 또한 내부 `_CopilotSkillsHelper`와의 컴포지션을 사용하여 `.github/skills/` 아래에 `speckit-<name>/SKILL.md`를 스캐폴딩하는 `--skills` 모드도 지원합니다. 전체 구현은 `src/specify_cli/integrations/copilot/__init__.py`를 참고하십시오.

### 7. Devcontainer 파일 업데이트 (선택 사항)

VS Code 확장을 가지고 있거나 CLI 설치가 필요한 에이전트의 경우, devcontainer 구성 파일을 업데이트하십시오:

#### VS Code 확장 기반 에이전트

VS Code 확장으로 제공되는 에이전트의 경우, `.devcontainer/devcontainer.json`에 추가합니다:

```jsonc
{
  "customizations": {
    "vscode": {
      "extensions": [
        // ... existing extensions ...
        "[New Agent Extension ID]"
      ]
    }
  }
}
```

#### CLI 기반 에이전트

CLI 도구가 필요한 에이전트의 경우, `.devcontainer/post-create.sh`에 설치 명령을 추가합니다:

```bash
#!/bin/bash

# Existing installations...

echo -e "\n🤖 Installing [New Agent Name] CLI..."
# run_command "npm install -g [agent-cli-package]@latest"
echo "✅ Done"
```

---

## 커맨드 파일 형식

### 마크다운 형식

**표준 형식:**

```markdown
---
description: "Command description"
---

Command content with {SCRIPT} and $ARGUMENTS placeholders.
```

**GitHub Copilot Chat Mode 형식:**

```markdown
---
description: "Command description"
mode: speckit.command-name
---

Command content with {SCRIPT} and $ARGUMENTS placeholders.
```

### TOML 형식

```toml
description = "Command description"

prompt = """
Command content with {SCRIPT} and {{args}} placeholders.
"""
```

### YAML 형식

사용처: Goose

```yaml
version: 1.0.0
title: "Command Title"
description: "Command description"
author:
  contact: spec-kit
extensions:
  - type: builtin
    name: developer
activities:
  - Spec-Driven Development
prompt: |
  Command content with {SCRIPT} and {{args}} placeholders.
```

## 인자(Argument) 패턴

에이전트마다 서로 다른 인자 플레이스홀더를 사용합니다. 커맨드 파일에서 사용되는 플레이스홀더는 항상 각 통합의 `registrar_config["args"]`에서 가져옵니다 - 확실하지 않을 때는 먼저 그곳을 확인하십시오:

- **마크다운/프롬프트 기반**: `$ARGUMENTS` (대부분의 마크다운 에이전트의 기본값)
- **TOML 기반**: `{{args}}` (예: Gemini)
- **YAML 기반**: `{{args}}` (예: Goose)
- **커스텀**: 일부 에이전트는 기본값을 재정의함 (예: Forge는 `{{parameters}}` 사용)
- **스크립트 플레이스홀더**: `{SCRIPT}` (실제 스크립트 경로로 대체됨)
- **에이전트 플레이스홀더**: `__AGENT__` (에이전트 이름으로 대체됨)

## 특수 처리 요구 사항

일부 에이전트는 표준 템플릿 변환 이상의 커스텀 처리를 필요로 합니다:

### Copilot 통합

GitHub Copilot은 다음과 같은 고유한 요구 사항을 가집니다:

- 커맨드는 `.md`가 아니라 `.agent.md` 확장자를 사용함
- 각 커맨드는 `.github/prompts/`에 동반 `.prompt.md` 파일을 가짐
- 프롬프트 파일 권장 사항이 담긴 `.vscode/settings.json`을 설치함
- 컨텍스트 파일은 `.github/copilot-instructions.md`에 위치함

구현: 다음을 수행하는 커스텀 `setup()` 메서드로 `IntegrationBase`를 확장합니다:

1. `process_template()`으로 템플릿 처리
2. 동반 `.prompt.md` 파일 생성
3. VS Code 설정 병합

**스킬 모드 (`--skills`):** Copilot은 `--integration-options="--skills"`를 통해 대안적인 스킬 기반 레이아웃도 지원합니다. 활성화되면:

- 커맨드는 `.github/skills/` 아래에 `speckit-<name>/SKILL.md`로 스캐폴딩됨
- 동반 `.prompt.md` 파일이 생성되지 않음
- `.vscode/settings.json` 병합이 없음
- `post_process_skill_content()`가 `mode: speckit.<stem>` 프런트매터 필드를 주입함
- `build_command_invocation()`이 단순 인자 대신 `/speckit-<stem>`을 반환함

두 모드는 상호 배타적입니다 - 프로젝트는 둘 중 하나만 사용합니다:

```bash
# Default mode: .agent.md agents + .prompt.md companions + settings merge
specify init my-project --integration copilot

# Skills mode: speckit-<name>/SKILL.md under .github/skills/
specify init my-project --integration copilot --integration-options="--skills"
```

### Forge 통합

Forge는 특별한 프런트매터와 인자 요구 사항을 가집니다:

- `$ARGUMENTS` 대신 `{{parameters}}`를 사용함
- `handoffs` 프런트매터 키를 제거함 (Forge 전용 협업 기능)
- 없는 경우 프런트매터에 `name` 필드를 주입함

구현: 다음을 수행하는 커스텀 `setup()` 메서드로 `MarkdownIntegration`을 확장합니다:

1. `MarkdownIntegration`으로부터 표준 템플릿 처리를 상속
2. 템플릿 처리 후 추가로 `$ARGUMENTS` → `{{parameters}}` 치환을 수행
3. `_apply_forge_transformations()`를 통해 Forge 전용 변환 적용
4. `handoffs` 프런트매터 키 제거
5. 누락된 `name` 필드 주입

### Goose 통합

Goose는 Block의 레시피 시스템을 사용하는 YAML 형식 에이전트입니다:

- YAML 레시피 파일을 위해 `.goose/recipes/` 디렉터리를 사용함
- `{{args}}` 인자 플레이스홀더를 사용함
- 커맨드 내용에 `prompt: |` 블록 스칼라를 사용한 YAML을 생성함

구현: (`TomlIntegration`과 병렬 구조인) `YamlIntegration`을 확장합니다:

1. 표준 플레이스홀더 파이프라인을 통해 템플릿 처리
2. 프런트매터로부터 제목과 설명 추출
3. 출력을 Goose 레시피 YAML로 렌더링 (version, title, description, author, extensions, activities, prompt)
4. 올바른 이스케이프를 보장하기 위해 헤더 필드에 `yaml.safe_dump()` 사용

## 브랜치 이름 규칙

브랜치는 이슈 존재 여부에 따라 다음 두 가지 패턴 중 하나를 따릅니다:

```text
<type>/<number>-<short-slug>   # when an issue is created first
<type>/<short-slug>            # when no issue exists (PR-only changes)
```

이슈가 존재하는 경우, 접두사 바로 뒤에 이슈 번호를 포함합니다 - 이것이 브랜치를 추적 가능하게 만드는 요소입니다. 추적 이슈 없이 바로 PR로 이어지는 작고 독립적인 변경의 경우, 번호를 생략합니다.

| 접두사 | 사용 시점 | 예시 |
|---|---|---|
| `feat/` | 새로운 기능 | `feat/2342-workflow-cli-alignment` |
| `fix/` | 버그 수정 | `fix/2653-paths-only-validation` |
| `docs/` | 문서 변경 | `docs/2677-branch-naming-convention`, `docs/update-landing-stats` |
| `community/` | 커뮤니티 카탈로그 추가 | `community/2492-add-mde-extension` |
| `chore/` | 유지 보수, 도구, CI | `chore/2366-editorconfig` |

**규칙:**

1. 이슈가 존재하는 경우 이슈 번호를 포함합니다 - 이것이 브랜치를 추적 가능하게 만드는 요소입니다
2. 슬러그에는 kebab-case를 사용합니다
3. 슬러그는 짧게 유지합니다 - 이슈를 찾아보지 않고도 작업을 식별할 수 있을 정도면 충분합니다

---

## PR, 댓글, 커밋에서의 에이전트 공개

공개는 한 번으로 끝나는 이벤트가 아니라 **지속적으로** 이루어져야 합니다. PR 본문에 있는 하나의 AI 공개 문단이 리뷰 라운드 중에 추가하는 커밋과 답글까지 포괄하지는 **않습니다**. 아래 각 항목은 독립적으로 에이전트 저작 사실을 증명해야 합니다.

### 커밋

- **작성하는 모든 커밋에는 `Assisted-by:` 트레일러가 있어야 하며**, 에이전트가 무엇인지, 그리고 자율적으로 동작했는지 아니면 인간의 직접적인 감독 하에 동작했는지를 명시해야 합니다. 예:

  ```
  Assisted-by: GitHub Copilot (model: <name-if-known>, autonomous)
  ```

  `autonomous` 대신 `supervised`를 사용하는 것은 인간이 실제로 변경 사항을 커밋하기 전에 직접 작성했거나 한 줄 한 줄 검토한 경우에만 해당합니다.
- **에이전트 저작 사실을 운영자의 git 신원 뒤에 숨긴 단독 저작 커밋을 절대 푸시하지 마십시오.** 에이전트가 변경 사항을 생성했다면, 해당 커밋이 인간 계정으로 귀속되어 있더라도 트레일러에 그 사실을 명시해야 합니다.
- 도구가 생성한 `Co-authored-by:` 트레일러(예: Copilot Autofix)는 보존하십시오 - 커밋을 손으로 작성한 것처럼 보이게 하려고 제거하지 마십시오.

### 댓글

- 인간을 대신해 작업하는 에이전트인 경우, **PR 댓글에서 자신의 신원을 공개**해야 합니다 - 에이전트(및 해당하는 경우 모델)와, 자신이 대신하고 있는 사람을 명시하십시오 (예: "Posted on behalf of @user by GitHub Copilot (model: &lt;name-if-known&gt;)").
- **각 리뷰 라운드 요약 댓글에서 에이전트 신원을 다시 명시하십시오.** 이전 PR 본문의 공개는 이후의 댓글이나 커밋을 포괄하지 않습니다.
- 리뷰 라운드마다 변경 사항과 커밋 SHA를 나열하는 최상위 요약 댓글을 **하나만** 게시하십시오. 개별 댓글마다 답글을 달지 마십시오.
- 인라인 답글은 맥락이 필요한 경우(의견 불일치, 보류, 명확하지 않은 수정)에만 다십시오. 한두 문장으로 유지하십시오.
- **"Resolve conversation"을 절대 클릭하지 마십시오** - 이는 리뷰어나 PR 작성자의 몫입니다.
- 이모지, 축하하는 듯한 표현, 리뷰어의 항목을 그대로 반영한 체크리스트, 리뷰어가 작성한 내용을 그대로 반복하는 것은 금지됩니다.
- 리뷰를 재요청하는 것은 라운드당 한 번(모든 피드백이 반영되었을 때)이며, 중간에 푸시할 때마다 하지 마십시오.

### 안티패턴 (하지 말아야 할 것)

- 응답이나 커밋이 에이전트에 의해 생성되었음을 공개하지 않은 채로, 리뷰 이벤트 발생 후 몇 초/몇 분 안에 "Done"이라고 답하거나 "fix" 커밋을 푸시하지 **마십시오**. 처리 속도가 빠르다는 것이 공개 의무를 대신할 수는 없습니다 - 거의 즉각적으로 테스트까지 완료된 코드 변경 자체가 자동화의 신호이며, 그러한 사실로 공개되어야 합니다.
- 리뷰 트리거에 대한 응답으로 자동으로 작성되고 푸시된 커밋에 대해 "제가 직접 검토하고 테스트하고 이해했습니다"라고 주장하지 **마십시오**. 루프가 자동화되어 있다면, 자동화되었다고 공개하십시오.

---

## 흔히 저지르는 실수

1. **CLI 기반 통합에 축약 키 사용**: CLI 기반 통합(`requires_cli: True`)의 경우, `key`는 실행 파일 이름과 일치해야 합니다(예: `"cursor"`가 아니라 `"cursor-agent"`). `shutil.which(key)`가 CLI 도구 검사에 사용되므로 - 불일치가 있으면 특별한 매핑이 필요해집니다. IDE 기반 통합(`requires_cli: False`)은 이 제약을 받지 않습니다.
2. **CLI에 컨텍스트 처리를 다시 도입**: 옵트인 방식의 `agent-context` 확장이 컨텍스트 파일에 관한 모든 것을 담당합니다 - `agent-context-defaults.json`의 에이전트별 기본 매핑을 포함합니다. 통합 클래스는 `context_file`을 선언해서는 **안 되며**, 어떤 CLI 코드도 컨텍스트 파일을 읽거나, 쓰거나, 해석하거나, 마이그레이션해서는 안 됩니다. 모든 컨텍스트 파일 로직은 `.specify/extensions/agent-context/`와 그 번들 스크립트에 존재합니다.
3. **잘못된 `requires_cli` 값**: CLI 도구가 있는 에이전트에만 `True`로 설정하고, IDE 기반 에이전트는 `False`로 설정하십시오.
4. **잘못된 인자 형식**: 마크다운 에이전트에는 `$ARGUMENTS`를, TOML 에이전트에는 `{{args}}`를 사용하십시오.
5. **등록 누락**: `_register_builtins()`에 import와 `_register()` 호출을 모두 추가해야 합니다.
6. **잘못된 환경에서 테스트 실행**: 항상 이 작업 트리 자체의 virtualenv 안에서 스위트를 실행하십시오(`uv sync --extra test` 후 `.venv/bin/python -m pytest`, 또는 먼저 venv를 활성화). 단순한 `uv run pytest`는 편집 가능한(editable) `.pth`가 *다른* 워크트리를 가리키는 주변/전역 인터프리터로 해석될 수 있습니다. 이 실패는 은근히 발생합니다: 테스트 수집(collection)은 여전히 `specify_cli`를 성공적으로 임포트하지만, 새로 추가된 서브패키지(예: 새로 만든 `specify_cli/bundler/`)는 오래된 네임스페이스 패키지로 해석되어 `ModuleNotFoundError`를 발생시킵니다. 새로 만든 서브패키지가 `python -c`에서는 임포트되지만 pytest에서는 되지 않는다면, 코드가 아니라 환경 오염을 의심하십시오.

---

*이 문서는 새로운 통합이 추가될 때마다 정확성과 완전성을 유지하기 위해 업데이트되어야 합니다.*
