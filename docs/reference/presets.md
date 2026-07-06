# 프리셋(Presets)

프리셋은 어떤 도구 변경도 없이 템플릿, 명령, 용어를 재정의하여 Spec Kit의
동작 방식을 커스터마이징합니다. 프리셋을 통해 조직 표준을 강제하거나,
워크플로를 여러분의 방법론에 맞게 조정하거나, 전체 경험을 현지화할 수
있습니다. 여러 프리셋을 우선순위 순서로 쌓을 수 있습니다.

## 사용 가능한 프리셋 검색하기

```bash
specify preset search [query]
```

| 옵션     | 설명          |
| ---------- | -------------------- |
| `--tag`    | 태그로 필터링        |
| `--author` | 작성자로 필터링     |

활성 카탈로그 전체에서 쿼리와 일치하는 프리셋을 검색합니다. 쿼리가 없으면
사용 가능한 모든 프리셋을 나열합니다.

## 프리셋 설치하기

```bash
specify preset add [<preset_id>]
```

| 옵션           | 설명                                              |
| ---------------- | -------------------------------------------------------- |
| `--dev <path>`   | 로컬 디렉터리에서 설치(개발용)         |
| `--from <url>`   | 카탈로그 대신 사용자 지정 URL에서 설치         |
| `--priority <N>` | 해석 우선순위(기본값: 10; 낮을수록 우선순위 높음) |

카탈로그, URL, 또는 로컬 디렉터리에서 프리셋을 설치합니다. 프리셋 명령은
현재 설치된 AI 코딩 에이전트 통합에 자동으로 등록됩니다.

> **참고:** 모든 프리셋 명령은 이미 `specify init`으로 초기화된 프로젝트가
> 필요합니다.

## 프리셋 제거하기

```bash
specify preset remove <preset_id>
```

설치된 프리셋을 제거하고 등록된 명령을 정리합니다.

## 설치된 프리셋 목록 보기

```bash
specify preset list
```

설치된 프리셋들을 버전, 설명, 템플릿 개수, 현재 상태와 함께 나열합니다.

## 프리셋 정보

```bash
specify preset info <preset_id>
```

템플릿, 메타데이터, 태그를 포함하여 설치되었거나 사용 가능한 프리셋에
대한 상세 정보를 표시합니다.

## 파일 해석하기

```bash
specify preset resolve <name>
```

전체 해석 스택을 추적하여 주어진 이름에 어떤 파일이 사용될지 표시합니다.
여러 프리셋이 동일한 파일을 제공할 때 디버깅에 유용합니다.

## 프리셋 활성화/비활성화하기

```bash
specify preset enable <preset_id>
specify preset disable <preset_id>
```

프리셋을 제거하지 않고 비활성화합니다. 비활성화된 프리셋은 파일 해석
과정에서 제외되지만 해당 명령은 계속 등록된 상태로 남습니다. `enable`로
다시 활성화할 수 있습니다.

## 프리셋 우선순위 설정하기

```bash
specify preset set-priority <preset_id> <priority>
```

설치된 프리셋의 해석 우선순위를 변경합니다. 숫자가 낮을수록 우선합니다.
여러 프리셋이 같은 파일을 제공할 때, 우선순위 숫자가 가장 낮은 것이
이깁니다.

## 카탈로그 관리

프리셋 카탈로그는 `search`와 `add`가 프리셋을 찾는 위치를 제어합니다.
카탈로그는 우선순위 순서(낮은 숫자 = 높은 우선순위)로 확인됩니다.

### 카탈로그 목록 보기

```bash
specify preset catalog list
```

우선순위와 설치 권한과 함께 모든 활성 카탈로그를 표시합니다.

### 카탈로그 추가하기

```bash
specify preset catalog add <url>
```

| 옵션                                       | 설명                                        |
| -------------------------------------------- | -------------------------------------------------- |
| `--name <name>`                              | 필수. 카탈로그의 고유한 이름              |
| `--priority <N>`                             | 우선순위(기본값: 10; 낮을수록 우선순위 높음)  |
| `--install-allowed / --no-install-allowed`   | 이 카탈로그에서 프리셋을 설치할 수 있는지 여부(기본값: 검색 전용) |
| `--description <text>`                       | 선택적 설명                               |

프로젝트의 `.specify/preset-catalogs.yml`에 카탈로그를 추가합니다.

### 카탈로그 제거하기

```bash
specify preset catalog remove <name>
```

프로젝트 구성에서 카탈로그를 제거합니다.

### 카탈로그 해석 순서

카탈로그는 다음 순서로 해석됩니다(먼저 일치하는 것이 우선).

1. **환경 변수** — `SPECKIT_PRESET_CATALOG_URL`이 모든 카탈로그를 재정의
2. **프로젝트 구성** — `.specify/preset-catalogs.yml`
3. **사용자 구성** — `~/.specify/preset-catalogs.yml`
4. **내장 기본값** — 공식 카탈로그 + 커뮤니티 카탈로그

`.specify/preset-catalogs.yml` 예시:

```yaml
catalogs:
  - name: "my-org-presets"
    url: "https://example.com/preset-catalog.json"
    priority: 5
    install_allowed: true
    description: "Our approved presets"
```

## 파일 해석

프리셋은 명령 파일, 템플릿 파일(예: `plan-template.md`), 스크립트 파일을
제공할 수 있습니다. 각 파일 이름은 우선순위 스택에 대해 독립적으로
평가되므로, 서로 다른 파일이 서로 다른 계층에서 올 수 있습니다.

템플릿과 스크립트는 Spec Kit이 필요로 할 때 스택에서 조회됩니다. 명령은
치환과 구성에 동일한 스택을 사용하지만, 에이전트가 매번 다시 해석하는
대신 감지된 에이전트 디렉터리로 구체화(materialize)됩니다. 프리셋 설치
중, Spec Kit은 설치 중인 프리셋의 명령 파일을 등록합니다. 이후 설치 후 /
제거 후 조정(reconciliation)이 활성 스택을 기반으로 영향을 받는 명령
이름들의 유효한 명령 내용을 다시 계산하고 기록합니다. 에이전트는 명령을
실행할 때마다 스택을 다시 해석하지 않습니다.

기본적으로 파일은 **replace(교체)** 전략을 사용합니다. 우선순위 스택에서
첫 번째로 일치하는 것이 이기며 전체가 그대로 사용됩니다. 템플릿과 명령은
구성(composition) 전략도 사용할 수 있습니다. **prepend**는 프리셋
내용을 더 낮은 우선순위 내용 앞에 배치하고, **append**는 더 낮은 우선순위
내용 뒤에 배치하며, **wrap**은 `{CORE_TEMPLATE}`을 더 낮은 우선순위
내용으로 대체합니다. 스크립트는 **replace**와 **wrap**을 지원하며,
스크립트 래퍼는 자리표시자로 `$CORE_SCRIPT`를 사용합니다.

해석 스택은 우선순위가 높은 것부터 낮은 것 순으로 다음과 같습니다.

1. **프로젝트 로컬 재정의** — `.specify/templates/overrides/`
2. **설치된 프리셋** — 우선순위로 정렬(낮을수록 먼저 확인)
3. **설치된 확장** — 우선순위로 정렬
4. **Spec Kit 코어** — `.specify/templates/`

### 해석 스택

```mermaid
flowchart TB
    subgraph stack [" "]
        direction TB
        A["⬆ Highest precedence<br/><br/>1. Project-local overrides<br/>.specify/templates/overrides/"]
        B["2. Presets — by priority<br/>.specify/presets/‹id›/"]
        C["3. Extensions — by priority<br/>.specify/extensions/‹id›/"]
        D["4. Spec Kit core<br/>.specify/templates/<br/><br/>⬇ Lowest precedence"]
    end

    A --> B --> C --> D

    style A fill:#4a9,color:#fff
    style B fill:#49a,color:#fff
    style C fill:#a94,color:#fff
    style D fill:#999,color:#fff
```

각 계층 내에서 파일은 유형별로 구성됩니다.

| 유형      | 하위 디렉터리   | 재정의 경로                              |
| --------- | -------------- | ------------------------------------------ |
| 템플릿 | `templates/`   | `.specify/templates/overrides/`            |
| 명령  | `commands/`    | `.specify/templates/overrides/`            |
| 스크립트   | `scripts/`     | `.specify/templates/overrides/scripts/`    |

### 실제 동작 중인 해석

```mermaid
flowchart TB
    A["File requested:<br/>plan-template.md"] --> B{"Project-local override?"}
    B -- Found --> Z["✓ Use this file"]
    B -- Not found --> C{"Preset: compliance<br/>(priority 5)"}
    C -- Found --> Z
    C -- Not found --> D{"Preset: team-workflow<br/>(priority 10)"}
    D -- Found --> Z
    D -- Not found --> E{"Extension files?"}
    E -- Found --> Z
    E -- Not found --> F["Spec Kit core"]
    F --> Z
```

### 예시

```bash
specify preset add compliance --priority 5
specify preset add team-workflow --priority 10
```

둘 다 제공하는 파일의 경우 `compliance`가 이깁니다(우선순위 5 < 10).
하나만 제공하는 파일은 그것이 사용됩니다. 어느 쪽도 제공하지 않는
파일은 코어 기본값이 사용됩니다.

## FAQ

### 여러 프리셋을 동시에 사용할 수 있나요?

가능합니다. 프리셋은 우선순위에 따라 쌓입니다. 각 파일은 그것을
제공하는 가장 높은 우선순위의 소스로부터 독립적으로 해석됩니다.
`specify preset set-priority`를 사용해 순서를 제어하십시오.

### 실제로 어떤 파일이 사용되고 있는지 어떻게 확인하나요?

`specify preset resolve <name>`을 실행하여 해석 스택을 추적하고 어떤
파일이 이기는지 확인하십시오.

### 프리셋을 비활성화하는 것과 제거하는 것의 차이는 무엇인가요?

**비활성화**(`specify preset disable`)는 프리셋을 설치된 상태로 유지하되
향후 템플릿과 스크립트 해석에서 제외합니다. 이전에 등록된 명령은 프리셋을
제거할 때까지 AI 코딩 에이전트에서 계속 사용 가능하므로, 명령 변경 사항이
적용되지 않도록 하려면 제거를 사용하십시오. 비활성화는 프리셋 없이
템플릿/스크립트 동작을 임시로 테스트하거나, 있을 때와 없을 때의 템플릿/
스크립트 출력을 비교하는 데 유용합니다. `specify preset enable`로 언제든
다시 활성화할 수 있습니다.

**제거**(`specify preset remove`)는 프리셋을 완전히 제거합니다. 파일을
삭제하고, AI 코딩 에이전트에서 명령 등록을 해제하며, 레지스트리에서
제거합니다.

### 프리셋은 누가 유지 관리하나요?

대부분의 프리셋은 각 작성자가 독립적으로 만들고 유지 관리합니다. Spec
Kit 관리자는 프리셋 코드를 검토, 감사, 보증, 또는 지원하지 않습니다.
설치하기 전에 프리셋의 소스 코드를 검토하고, 사용은 각자의 판단에
맡깁니다. 특정 프리셋에 문제가 있으면 해당 작성자에게 문의하거나
프리셋의 저장소에 이슈를 등록하십시오.
