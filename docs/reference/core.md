# 핵심 명령어

핵심 `specify` 명령어는 프로젝트 초기화, 시스템 점검, 버전 정보를
처리합니다.

## 프로젝트 초기화하기

```bash
specify init [<project_name>]
```

| 옵션                   | 설명                                                              |
| ------------------------ | ------------------------------------------------------------------------ |
| `--integration <key>`    | 사용할 AI 코딩 에이전트 통합(예: `copilot`, `claude`, `gemini`). 사용 가능한 모든 키는 [통합 레퍼런스](integrations.md)를 참고 |
| `--integration-options`  | 통합에 대한 옵션(예: `--integration-options="--commands-dir .myagent/cmds"`) |
| `--script sh\|ps`        | 스크립트 유형: `sh`(bash/zsh) 또는 `ps`(PowerShell)                       |
| `--here`                 | 새 디렉터리를 만드는 대신 현재 디렉터리에서 초기화        |
| `--force`                | 기존 디렉터리에서 초기화할 때 강제로 병합/덮어쓰기         |
| `--ignore-agent-tools`   | AI 코딩 에이전트 CLI 도구 확인을 건너뜀                                |
| `--preset <id>`          | 초기화 중 프리셋 설치                                   |

필요한 디렉터리 구조, 템플릿, 스크립트, AI 코딩 에이전트 통합 파일과 함께
새로운 Spec Kit 프로젝트를 생성합니다.

> [!NOTE]
> Git 저장소 초기화와 브랜치 작업은 기본적으로 설치되지 않는 **git
> 확장(extension)**이 관리합니다. git 워크플로를 활성화하려면 init 이후에
> `specify extension add git`을 실행하십시오.

새 디렉터리를 만들려면 `<project_name>`을 사용하고, 현재 디렉터리에서
초기화하려면 `--here`(또는 `.`)를 사용하십시오. 디렉터리에 이미 파일이 있는
경우, 확인 없이 병합하려면 `--force`를 사용하십시오.

`--integration`을 생략하면, 대화형 터미널에서는 통합을 선택하라는 메시지가
표시됩니다. CI나 파이프 실행과 같은 비대화형 세션에서는 기본적으로 GitHub
Copilot이 사용됩니다. 다른 통합을 명시적으로 선택하려면 `--integration
<key>`를 전달하십시오.

### 예시

```bash
# Create a new project with an integration
specify init my-project --integration copilot

# Initialize in the current directory
specify init --here --integration copilot

# Force merge into a non-empty directory
specify init --here --force --integration copilot

# Use PowerShell scripts (Windows/cross-platform)
specify init my-project --integration copilot --script ps

# Install a preset during initialization
specify init my-project --integration copilot --preset compliance
```

### 환경 변수

| 변수          | 설명                                                              |
| ----------------- | ------------------------------------------------------------------------ |
| `SPECIFY_INIT_DIR` | `cd` 없이, 비대화형 / CI 용도로 멤버 프로젝트 디렉터리 밖에서 (예: 모노레포 루트에서) 해당 프로젝트를 대상으로 지정합니다. **프로젝트 루트**, 즉 `.specify/`를 *포함하는* 디렉터리로 설정하십시오(상대 경로는 현재 디렉터리를 기준으로 확인됩니다). 경로는 존재해야 하고 `.specify/`를 포함해야 합니다. 그렇지 않으면 명령은 오류를 내며 현재 디렉터리로 대체되지 **않습니다.** 코어 루트 헬퍼(Bash의 `get_repo_root`, PowerShell의 `Get-RepoRoot`)에서 한 번 해석되므로, 이를 상속하는 코어 기능 스크립트(`/speckit.plan`, `/speckit.tasks`, …)와 Git 확장의 기능 브랜치 생성에도 반영됩니다. `specify` CLI는 `.specify/` 프로젝트에서 동작하는 모든 프로젝트 범위 하위 명령(`specify integration …`, `specify extension …`, `specify workflow …`, `specify preset …` 등)에 **동일한** 검증 규칙을 적용하므로, 이들 역시 멤버 프로젝트를 대상으로 지정할 수 있습니다. 설정하지 않으면 Bash/PowerShell 헬퍼는 기존의 상위 방향 탐색을 유지하며, `specify` CLI는 명령이 더 넓은 탐색을 명시적으로 정의하는 경우(예: 번들 명령)를 제외하고는 프로젝트 범위 리졸버를 현재 디렉터리로만 유지합니다. |
| `SPECIFY_FEATURE_DIRECTORY` | 해석된 프로젝트 *내에서* 활성 기능 디렉터리를 재정의합니다(`.specify/feature.json`보다 우선). 상대 경로는 프로젝트 루트를 기준으로 확인됩니다. 프로젝트와 기능 모두를 비대화형으로 선택하려면 `SPECIFY_INIT_DIR`과 함께 사용하십시오. |
| `SPECIFY_FEATURE` | Git을 사용하지 않는 저장소에서 기능 감지를 재정의합니다. Git 브랜치를 사용하지 않을 때 특정 기능을 작업하려면 기능 디렉터리 이름(예: `001-photo-albums`)으로 설정하십시오. `/speckit.plan`이나 후속 명령을 사용하기 전에 에이전트의 컨텍스트에서 설정되어 있어야 합니다. |

> **두 개의 해석 축.** `SPECIFY_INIT_DIR`은 **프로젝트**(어느 디렉터리가
> `.specify/`를 포함하는지)를 선택하고, `SPECIFY_FEATURE_DIRECTORY` /
> `.specify/feature.json`은 그 프로젝트 내의 **기능**을 선택합니다. 이 둘은
> 독립적이며, 프로젝트가 먼저이고 그다음이 기능입니다.

> **심볼릭 링크된 프로젝트 루트.** `SPECIFY_INIT_DIR`은 프로젝트가 *어디에*
> 있는지를 재배치할 뿐, 명령이 심볼릭 링크를 *어떻게* 다루는지는 바꾸지
> 않습니다. 각 명령은 기존의 현재 디렉터리 경로 방침을 유지합니다. 넓은
> 입력 경로를 통해 프로젝트 파일을 순회하고 쓰는 명령들(`bundle`, `workflow
> run <file>`)은 쓰기 범위를 보존하기 위해 심볼릭 링크된 `.specify/`를
> 거부합니다. 다른 프로젝트 범위 명령들은 `SPECIFY_INIT_DIR`이 프로젝트
> 루트를 가리킬 때 기존 동작을 유지하며, 여기에는 심볼릭 링크된 `.specify/`를
> 따라가는 것도 포함될 수 있습니다.

## 설치된 도구 확인하기

```bash
specify check
```

CLI 기반 AI 코딩 에이전트가 시스템에서 사용 가능한지 확인합니다. IDE 기반
에이전트는 CLI 도구가 필요하지 않으므로 건너뜁니다.

이 명령은 오프라인 상태를 유지합니다. 명령이 이전 Spec Kit 버전처럼
동작하거나 예상되는 CLI 기능이 없다면, 로컬 CLI가 최신 릴리스보다 뒤처져
있는지 확인하기 위해 `specify self check`를 실행하십시오.

## 버전 정보

```bash
specify version
```

Spec Kit CLI 버전, Python 버전, 플랫폼, 아키텍처를 표시합니다.

네트워크를 확인하지 않고 로컬 CLI 기능을 살펴보려면:

```bash
specify version --features
specify version --features --json
```

JSON 형식은 설치된 CLI가 지원하는 기능에 따라 워크플로를 선택해야 하는
스크립트와 코딩 에이전트를 위한 것입니다.

빠른 버전 확인은 다음으로도 가능합니다.

```bash
specify --version
specify -V
```
