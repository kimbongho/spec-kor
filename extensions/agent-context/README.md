# 코딩 에이전트 컨텍스트 확장

이 번들 확장은 활성 통합을 위한 **코딩 에이전트 컨텍스트/지시 파일**(예: `CLAUDE.md`, `.github/copilot-instructions.md`, `AGENTS.md`, `GEMINI.md` 등)을 관리합니다.

이 확장은 구성 가능한 시작/종료 마커(기본값: `<!-- SPECKIT START -->` / `<!-- SPECKIT END -->`)로 구분되는 관리 구역의 라이프사이클을 소유합니다.

## 왜 확장인가?

모든 Spec Kit 사용자가 Spec Kit이 코딩 에이전트의 컨텍스트 파일에 쓰기를 원하는 것은 아닙니다. 이 동작을 전용 **옵트인** 확장으로 분리해 두면 사용자는 다음을 할 수 있습니다:

- **설치 여부 자체를 선택** — `specify init`은 이를 설치하지 않습니다. Spec Kit이 에이전트 컨텍스트 파일을 관리하기를 원할 때 명시적으로 추가하세요. 확장이 없거나 비활성화되어 있으면 Spec Kit은 해당 파일을 절대 생성하거나 수정하지 않습니다.
- `.specify/extensions/agent-context/agent-context-config.yml`을 편집해 **마커를 사용자 지정** — 번들 스크립트는 `context_markers` 값을 따릅니다.
- 프로젝트가 `AGENTS.md`와 `CLAUDE.md`처럼 둘 이상의 코딩 에이전트 컨텍스트 파일을 의도적으로 사용하는 경우, `context_files`를 설정해 **여러 에이전트 앵커를 동기화**
- 에이전트에서 `speckit.agent-context.update` 명령을 실행하거나, `extension.yml`에 선언된 훅(`after_specify`, `after_plan`)을 통해 자동으로 **필요 시 새로고침** — 점(dot) 구분자를 쓰는 에이전트에서는 `/speckit.agent-context.update`, 하이픈 구분자를 쓰는 에이전트(예: Forge, Cline)에서는 `/speckit-agent-context-update`처럼 에이전트의 슬래시 명령 구분자를 사용해 호출하세요.

## 명령

아래 명령 ID는 정식(canonical) 형태입니다. 슬래시 명령으로 호출할 때는 에이전트의 구분자를 사용하세요. 점 구분자를 쓰는 에이전트에서는 `/speckit.agent-context.update`, 하이픈 구분자를 쓰는 에이전트(예: Forge, Cline)에서는 `/speckit-agent-context-update`를 사용합니다.

| 명령 | 설명 |
|---------|-------------|
| `speckit.agent-context.update` | 현재 계획 경로로 에이전트 컨텍스트 파일 내 관리 구역을 새로고침합니다. |

## 구성

모든 구성은 확장 자체의 구성 파일인
`.specify/extensions/agent-context/agent-context-config.yml`을 통해 이루어집니다.

```yaml
# 이 확장이 관리하는 코딩 에이전트 컨텍스트 파일의 경로
context_file: CLAUDE.md

# 함께 관리할 코딩 에이전트 컨텍스트 파일의 선택적 목록입니다.
# 비어 있지 않으면 이 값이 context_file보다 우선합니다.
context_files:
  - AGENTS.md
  - CLAUDE.md

# 관리되는 Spec Kit 구역의 구분자
context_markers:
  start: "<!-- SPECKIT START -->"
  end: "<!-- SPECKIT END -->"
```

- `context_file` — 코딩 에이전트 컨텍스트 파일의 프로젝트 상대 경로입니다. 비어 있으면 번들 업데이트 스크립트가 이 확장 자체의 `agent-context-defaults.json` 맵에서 활성 통합의 키를 조회해 스스로 값을 채웁니다. Specify CLI는 절대 참조되지 않습니다.
- `context_files` — 여러 코딩 에이전트 컨텍스트 파일에 대한 선택적 프로젝트 상대 경로입니다. 비어 있지 않으면 `context_file`보다 이 목록이 우선합니다. 절대 경로, 백슬래시 구분자, `..` 경로 세그먼트는 거부됩니다.
- `context_markers.start` / `.end` — 관리 구역을 둘러싸는 구분자입니다. 사용자 지정 마커를 사용하려면 이 값을 편집하세요.

## 요구 사항

번들 업데이트 스크립트는 YAML/upsert 처리를 위해 **PyYAML**이 포함된 **Python 3**을 필요로 합니다(PowerShell은 사용 가능한 경우 `ConvertFrom-Yaml`도 사용할 수 있습니다).

PyYAML은 `specify` CLI와 함께 제공되며, 일반적으로 동일한 `python3` 인터프리터를 통해 사용할 수 있습니다. 훅이 *"PyYAML is required … not available in the current Python environment"*라고 보고하면, 이는 시스템 `python3`이 Spec Kit 설치에 사용된 것과 다르다는 의미입니다. 해결하려면 다음을 실행하세요.

```bash
pip install pyyaml
# 또는 Spec Kit이 사용하는 특정 인터프리터를 지정
/path/to/speckit-python -m pip install pyyaml
```

## 비활성화

```bash
specify extension disable agent-context
```

비활성화되어 있거나 설치된 적이 없는 경우, Spec Kit은 에이전트 컨텍스트 파일 생성, 업데이트, 삭제를 전혀 수행하지 않습니다 — 관리 구역을 건드리는 코드는 이 확장의 번들 스크립트뿐입니다. Specify CLI는 에이전트 컨텍스트 상태를 전혀 보유하지 않습니다. 이 구성을 읽지 않고, 컨텍스트 파일을 해석하지 않으며, 어떤 템플릿에 `__CONTEXT_FILE__` 플레이스홀더가 있더라도 그대로 남겨둡니다. `agent-context-defaults.json`의 에이전트별 기본 매핑을 포함한 모든 컨텍스트 파일 관련 지식은 전적으로 이 확장 안에만 존재하므로, 비활성화하면 완전한 옵트아웃이 됩니다.
