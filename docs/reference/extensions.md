# 확장(Extensions)

확장은 Spec Kit에 새로운 기능, 즉 도메인별 명령, 외부 도구 통합, 품질
게이트 등을 추가합니다. 확장은 내장된 Spec-Driven Development 워크플로를
넘어서는 새로운 명령과 템플릿을 도입합니다.

## 사용 가능한 확장 검색하기

```bash
specify extension search [query]
```

| 옵션       | 설명                          |
| ------------ | ------------------------------------ |
| `--tag`      | 태그로 필터링                        |
| `--author`   | 작성자로 필터링                     |
| `--verified` | 검증된 확장만 표시        |

활성 카탈로그 전체에서 쿼리와 일치하는 확장을 검색합니다. 쿼리가 없으면
사용 가능한 모든 확장을 나열합니다.

## 확장 설치하기

```bash
specify extension add <name>
```

| 옵션          | 설명                                              |
| --------------- | -------------------------------------------------------- |
| `--dev`         | 로컬 디렉터리에서 설치(개발용)         |
| `--from <url>`  | 카탈로그 대신 사용자 지정 URL에서 설치         |
| `--force`       | 이미 설치되어 있으면 덮어쓰기                           |
| `--priority <N>`| 해석 우선순위(기본값: 10; 낮을수록 우선순위 높음) |

카탈로그, URL, 또는 로컬 디렉터리에서 확장을 설치합니다. 확장 명령은
현재 설치된 AI 코딩 에이전트 통합에 자동으로 등록됩니다.

> **참고:** 모든 확장 명령은 이미 `specify init`으로 초기화된 프로젝트가
> 필요합니다.

## 확장 제거하기

```bash
specify extension remove <name>
```

| 옵션          | 설명                                    |
| --------------- | ---------------------------------------------- |
| `--keep-config` | 제거 중 구성 파일 보존    |
| `--force`       | 확인 프롬프트 건너뛰기                       |

설치된 확장을 제거합니다. 기본적으로 구성 파일은 백업됩니다. 그대로
두려면 `--keep-config`를, 확인을 건너뛰려면 `--force`를 사용하십시오.

## 설치된 확장 목록 보기

```bash
specify extension list
```

| 옵션        | 설명                                        |
| ------------- | -------------------------------------------------- |
| `--available` | 사용 가능한(설치되지 않은) 확장 표시            |
| `--all`       | 설치된 확장과 사용 가능한 확장 모두 표시       |

설치된 확장들을 상태, 버전, 명령 개수와 함께 나열합니다.

## 확장 정보

```bash
specify extension info <name>
```

설명, 버전, 명령, 구성을 포함하여 설치되었거나 사용 가능한 확장에 대한
상세 정보를 표시합니다.

## 확장 업데이트하기

```bash
specify extension update [<name>]
```

특정 확장을 업데이트하거나, 이름이 주어지지 않으면 설치된 모든 확장을
업데이트합니다.

## 확장 활성화/비활성화하기

```bash
specify extension enable <name>
specify extension disable <name>
```

확장을 제거하지 않고 비활성화합니다. 비활성화된 확장은 로드되지 않으며
해당 명령을 사용할 수 없습니다. `enable`로 다시 활성화할 수 있습니다.

## 확장 우선순위 설정하기

```bash
specify extension set-priority <name> <priority>
```

확장의 해석 우선순위를 변경합니다. 여러 확장이 동일한 이름의 명령을
제공할 때, 우선순위 숫자가 가장 낮은 확장이 우선합니다.

## 카탈로그 관리

확장 카탈로그는 `search`와 `add`가 확장을 찾는 위치를 제어합니다.
카탈로그는 우선순위 순서(낮은 숫자 = 높은 우선순위)로 확인됩니다.

### 카탈로그 목록 보기

```bash
specify extension catalog list
```

우선순위와 설치 권한과 함께 스택에 있는 모든 활성 카탈로그를 표시합니다.

### 카탈로그 추가하기

```bash
specify extension catalog add <url>
```

| 옵션                               | 설명                                        |
| ------------------------------------ | -------------------------------------------------- |
| `--name <name>`                      | 필수. 카탈로그의 고유한 이름              |
| `--priority <N>`                     | 우선순위(기본값: 10; 낮을수록 우선순위 높음)  |
| `--install-allowed / --no-install-allowed` | 이 카탈로그에서 확장을 설치할 수 있는지 여부 |
| `--description <text>`               | 선택적 설명                               |

프로젝트의 `.specify/extension-catalogs.yml`에 카탈로그를 추가합니다.

### 카탈로그 제거하기

```bash
specify extension catalog remove <name>
```

프로젝트 구성에서 카탈로그를 제거합니다.

### 카탈로그 해석 순서

카탈로그는 다음 순서로 해석됩니다(먼저 일치하는 것이 우선).

1. **환경 변수** — `SPECKIT_CATALOG_URL`이 모든 카탈로그를 재정의
2. **프로젝트 구성** — `.specify/extension-catalogs.yml`
3. **사용자 구성** — `~/.specify/extension-catalogs.yml`
4. **내장 기본값** — 공식 카탈로그 + 커뮤니티 카탈로그

`.specify/extension-catalogs.yml` 예시:

```yaml
catalogs:
  - name: "my-org-catalog"
    url: "https://example.com/catalog.json"
    priority: 5
    install_allowed: true
    description: "Our approved extensions"
```

## 확장 구성

대부분의 확장은 설치 디렉터리에 구성 파일을 포함합니다.

```text
.specify/extensions/<ext>/
├── <ext>-config.yml           # 프로젝트 구성(버전 관리됨)
├── <ext>-config.local.yml     # 로컬 재정의(gitignore 처리됨)
└── <ext>-config.template.yml  # 템플릿 참조
```

구성은 다음 순서로 병합됩니다(우선순위가 가장 높은 것이 마지막).

1. **확장 기본값**(`extension.yml`에서)
2. **프로젝트 구성**(`<ext>-config.yml`)
3. **로컬 재정의**(`<ext>-config.local.yml`)
4. **환경 변수**(`SPECKIT_<EXT>_*`)

새로 설치한 확장에 대한 구성을 설정하려면 템플릿을 복사하십시오.

```bash
cp .specify/extensions/<ext>/<ext>-config.template.yml \
   .specify/extensions/<ext>/<ext>-config.yml
```

## FAQ

### `search`로 확장을 찾을 수 없는 이유는 무엇인가요?

확장 이름의 철자를 확인하십시오. 확장이 아직 게시되지 않았거나, 추가하지
않은 카탈로그에 있을 수 있습니다. `specify extension catalog list`를
사용해 어떤 카탈로그가 활성 상태인지 확인하십시오.

### AI 코딩 에이전트에 확장 명령이 나타나지 않는 이유는 무엇인가요?

`specify extension list`로 확장이 설치되어 있고 활성화되어 있는지
확인하십시오. 설치된 것으로 표시되면 AI 코딩 에이전트를 재시작하십시오.
적용되려면 다시 로드해야 할 수 있습니다.

### 확장 구성은 어떻게 설정하나요?

확장에 포함된 구성 템플릿을 복사하십시오.

```bash
cp .specify/extensions/<ext>/<ext>-config.template.yml \
   .specify/extensions/<ext>/<ext>-config.yml
```

구성 레이어와 재정의에 대한 자세한 내용은 [확장 구성](#확장-구성)을
참고하십시오.

### 호환되지 않는 버전 오류는 어떻게 해결하나요?

Spec Kit을 확장이 요구하는 버전으로 업데이트하십시오.

### 확장은 누가 유지 관리하나요?

대부분의 확장은 각 작성자가 독립적으로 만들고 유지 관리합니다. Spec Kit
관리자는 확장 코드를 검토, 감사, 보증, 또는 지원하지 않습니다. 설치하기
전에 확장의 소스 코드를 검토하고, 사용은 각자의 판단에 맡깁니다. 특정
확장에 문제가 있으면 해당 작성자에게 문의하거나 확장의 저장소에 이슈를
등록하십시오.
