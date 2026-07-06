# Preset System Architecture

이 문서는 프리셋 시스템의 내부 아키텍처 — 템플릿 해석, 명령어 등록, 카탈로그 관리가
내부적으로 어떻게 동작하는지 — 를 설명합니다.

사용법에 대해서는 [README.md](README.md)를 참고하십시오.

## 템플릿 해석 (Template Resolution)

Spec Kit이 템플릿(예: `spec-template`)을 필요로 할 때, `PresetResolver`는 우선순위
스택을 순회하며 첫 번째로 일치하는 항목을 반환합니다.

```mermaid
flowchart TD
    A["resolve_template('spec-template')"] --> B{Override exists?}
    B -- Yes --> C[".specify/templates/overrides/spec-template.md"]
    B -- No --> D{Preset provides it?}
    D -- Yes --> E[".specify/presets/‹preset-id›/templates/spec-template.md"]
    D -- No --> F{Extension provides it?}
    F -- Yes --> G[".specify/extensions/‹ext-id›/templates/spec-template.md"]
    F -- No --> H[".specify/templates/spec-template.md"]

    E -- "multiple presets?" --> I["lowest priority number wins"]
    I --> E

    style C fill:#4caf50,color:#fff
    style E fill:#2196f3,color:#fff
    style G fill:#ff9800,color:#fff
    style H fill:#9e9e9e,color:#fff
```

| 우선순위 | 출처 | 경로 | 사용 사례 |
|----------|--------|------|----------|
| 1 (최고) | Override | `.specify/templates/overrides/` | 일회성 프로젝트 로컬 수정 |
| 2 | Preset | `.specify/presets/<id>/templates/` | 공유 가능하고 조합 가능한 커스터마이징 |
| 3 | Extension | `.specify/extensions/<id>/templates/` | 확장이 제공하는 템플릿 |
| 4 (최저) | Core | `.specify/templates/` | 기본 제공(shipped) 기본값 |

여러 프리셋이 설치된 경우, `priority` 필드(숫자가 낮을수록 우선순위가 높음)에 따라
정렬됩니다. 이는 `specify preset add`의 `--priority`를 통해 설정됩니다.

이 해석 로직은 일관성을 보장하기 위해 세 번 구현되어 있습니다.
- **Python**: `src/specify_cli/presets.py`의 `PresetResolver`
- **Bash**: `scripts/bash/common.sh`의 `resolve_template()`
- **PowerShell**: `scripts/powershell/common.ps1`의 `Resolve-Template`

### 조합 전략 (Composition Strategies)

템플릿, 명령어, 스크립트는 프리셋의 콘텐츠를 완전히 대체하는 대신 하위 우선순위
콘텐츠와 결합하는 방식을 제어하는 `strategy` 필드를 지원합니다.

| 전략 | 설명 | Templates | Commands | Scripts |
|----------|-------------|-----------|----------|---------|
| `replace` (기본값) | 하위 우선순위 콘텐츠를 완전히 대체합니다 | ✓ | ✓ | ✓ |
| `prepend` | 콘텐츠를 하위 우선순위 콘텐츠 앞에 배치합니다(빈 줄로 구분) | ✓ | ✓ | — |
| `append` | 콘텐츠를 하위 우선순위 콘텐츠 뒤에 배치합니다(빈 줄로 구분) | ✓ | ✓ | — |
| `wrap` | 콘텐츠에 포함된 `{CORE_TEMPLATE}`(템플릿/명령어) 또는 `$CORE_SCRIPT`(스크립트) 플레이스홀더가 하위 우선순위 콘텐츠로 치환됩니다 | ✓ | ✓ | ✓ |

조합은 재귀적으로 이루어집니다 — 조합을 수행하는 여러 프리셋이 연쇄적으로 적용됩니다.
`PresetResolver.resolve_content()` 메서드는 전체 우선순위 스택을 아래에서 위로 순회하며
각 계층의 전략을 적용합니다.

조합을 위한 콘텐츠 해석 함수:
- **Python**: `src/specify_cli/presets.py`의 `PresetResolver.resolve_content()` (템플릿, 명령어, 스크립트)
- **Bash**: `scripts/bash/common.sh`의 `resolve_template_content()` (템플릿만 해당; 명령어/스크립트 조합은 Python 리졸버가 처리)
- **PowerShell**: `scripts/powershell/common.ps1`의 `Resolve-TemplateContent` (템플릿만 해당; 명령어/스크립트 조합은 Python 리졸버가 처리)

## 명령어 등록 (Command Registration)

`type: "command"` 항목을 포함한 프리셋이 설치되면, `PresetManager`는
`src/specify_cli/agents.py`의 공유 `CommandRegistrar`를 사용하여 감지된 모든
에이전트 디렉터리에 해당 명령어를 등록합니다.

```mermaid
flowchart TD
    A["specify preset add my-preset"] --> B{Preset has type: command?}
    B -- No --> Z["done (templates only)"]
    B -- Yes --> C{Extension command?}
    C -- "speckit.myext.cmd\n(3+ dot segments)" --> D{Extension installed?}
    D -- No --> E["skip (extension not active)"]
    D -- Yes --> F["register command"]
    C -- "speckit.specify\n(core command)" --> F
    F --> G["detect agent directories"]
    G --> H[".claude/commands/"]
    G --> I[".gemini/commands/"]
    G --> J[".github/agents/"]
    G --> K["... (17+ agents)"]
    H --> L["write .md (Markdown format)"]
    I --> M["write .toml (TOML format)"]
    J --> N["write .agent.md + .prompt.md"]

    style E fill:#ff5722,color:#fff
    style L fill:#4caf50,color:#fff
    style M fill:#4caf50,color:#fff
    style N fill:#4caf50,color:#fff
```

### 확장 안전성 검사 (Extension safety check)

명령어 이름은 `speckit.<ext-id>.<cmd-name>` 패턴을 따릅니다. 명령어에 점(dot)으로
구분된 세그먼트가 3개 이상인 경우, 시스템은 확장 ID를 추출하고
`.specify/extensions/<ext-id>/`가 존재하는지 확인합니다. 확장이 설치되어 있지 않으면
해당 명령어는 건너뜁니다 — 존재하지 않는 확장을 참조하는 고아 파일이 생기는 것을 방지합니다.

코어 명령어(예: 세그먼트가 2개뿐인 `speckit.specify`)는 항상 등록됩니다.

### 에이전트 형식 렌더링 (Agent format rendering)

`CommandRegistrar`는 에이전트별로 명령어를 다르게 렌더링합니다.

| Agent | Format | Extension | Arg placeholder |
|-------|--------|-----------|-----------------|
| Claude, Kilo Code, opencode 등 | Markdown | `.md` | `$ARGUMENTS` |
| Copilot | Markdown | `.agent.md` + `.prompt.md` | `$ARGUMENTS` |
| Gemini, Qwen, Tabnine | TOML | `.toml` | `{{args}}` |

### 제거 시 정리 (Cleanup on removal)

`specify preset remove`가 호출되면, 등록된 명령어들은 레지스트리 메타데이터에서
읽혀와 각 에이전트 디렉터리에서 해당 파일이 삭제됩니다. 여기에는 Copilot의
동반 파일인 `.prompt.md`도 포함됩니다.

## 카탈로그 시스템 (Catalog System)

```mermaid
flowchart TD
    A["specify preset search"] --> B["PresetCatalog.get_active_catalogs()"]
    B --> C{SPECKIT_PRESET_CATALOG_URL set?}
    C -- Yes --> D["single custom catalog"]
    C -- No --> E{.specify/preset-catalogs.yml exists?}
    E -- Yes --> F["project-level catalog stack"]
    E -- No --> G{"~/.specify/preset-catalogs.yml exists?"}
    G -- Yes --> H["user-level catalog stack"]
    G -- No --> I["built-in defaults"]
    I --> J["default (install allowed)"]
    I --> K["community (discovery only)"]

    style D fill:#ff9800,color:#fff
    style F fill:#2196f3,color:#fff
    style H fill:#2196f3,color:#fff
    style J fill:#4caf50,color:#fff
    style K fill:#9e9e9e,color:#fff
```

카탈로그는 1시간 캐시(URL별로 SHA256 해시된 캐시 파일)로 가져옵니다. 각 카탈로그
항목에는 (병합 순서를 위한) `priority`와 `install_allowed` 플래그가 있습니다.

## 저장소 레이아웃 (Repository Layout)

```
presets/
├── ARCHITECTURE.md                         # This file
├── PUBLISHING.md                           # Guide for submitting presets to the catalog
├── README.md                               # User guide
├── catalog.json                            # Official preset catalog
├── catalog.community.json                  # Community preset catalog
├── scaffold/                               # Scaffold for creating new presets
│   ├── preset.yml                          # Example manifest
│   ├── README.md                           # Guide for customizing the scaffold
│   ├── commands/
│   │   ├── speckit.specify.md              # Core command override example
│   │   └── speckit.myext.myextcmd.md       # Extension command override example
│   └── templates/
│       ├── spec-template.md                # Core template override example
│       └── myext-template.md               # Extension template override example
└── self-test/                              # Self-test preset (overrides all core templates)
    ├── preset.yml
    ├── commands/
    │   └── speckit.specify.md
    └── templates/
        ├── spec-template.md
        ├── plan-template.md
        ├── tasks-template.md
        ├── checklist-template.md
        ├── constitution-template.md
        └── agent-file-template.md
```

## 모듈 구조 (Module Structure)

```
src/specify_cli/
├── agents.py       # CommandRegistrar — shared infrastructure for writing
│                    #   command files to agent directories
├── presets.py       # PresetManifest, PresetRegistry, PresetManager,
│                    #   PresetCatalog, PresetCatalogEntry, PresetResolver
└── __init__.py      # CLI commands: specify preset list/add/remove/search/
                     #   resolve/info, specify preset catalog list/add/remove
```
