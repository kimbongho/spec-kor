# Presets

Presets는 Spec Kit을 위한, 우선순위가 지정되고 스택 가능한 템플릿 및 명령어 오버라이드
모음입니다. 이를 통해 핵심 파일을 포크하거나 수정하지 않고도, Spec-Driven Development
워크플로가 생성하는 산출물(specs, plans, tasks, checklists, constitutions)과 LLM이
이를 생성하도록 안내하는 명령어를 모두 커스터마이즈할 수 있습니다.

## 동작 방식

Spec Kit이 템플릿(예: `spec-template`)을 필요로 할 때, 다음과 같은 해석 스택을
순회합니다.

1. `.specify/templates/overrides/` — 프로젝트 로컬 일회성 오버라이드
2. `.specify/presets/<preset-id>/templates/` — 설치된 프리셋(우선순위로 정렬)
3. `.specify/extensions/<ext-id>/templates/` — 확장이 제공하는 템플릿
4. `.specify/templates/` — Spec Kit에 기본 제공되는 코어 템플릿

설치된 프리셋이 없으면 코어 템플릿이 사용됩니다 — 프리셋이 존재하기 이전과 완전히
동일한 동작입니다.

템플릿 해석은 **런타임에** 이루어집니다 — 설치 과정에서 프리셋 파일이
`.specify/presets/<id>/`로 복사되지만, Spec Kit은 템플릿을 단일 위치로 병합하는
대신 매 템플릿 조회마다 해석 스택을 순회합니다.

자세한 해석 및 명령어 등록 흐름은 [ARCHITECTURE.md](ARCHITECTURE.md)를 참고하십시오.

## 명령어 오버라이드

프리셋은 SDD 워크플로를 안내하는 명령어도 오버라이드할 수 있습니다. 템플릿은
*무엇이* 생성되는지(specs, plans, constitutions)를 정의하고, 명령어는 LLM이
*어떻게* 이를 생성하는지(단계별 지침)를 정의합니다.

템플릿과 달리 명령어 오버라이드는 **설치 시점에** 적용됩니다. 프리셋에
`type: "command"` 항목이 포함되면, 감지된 모든 에이전트 디렉터리
(`.claude/commands/`, `.gemini/commands/` 등)에 올바른 형식(적절한 인자
플레이스홀더가 있는 Markdown 또는 TOML)으로 명령어가 등록됩니다. 프리셋을
제거하면 등록된 명령어도 함께 정리됩니다.

## 빠른 시작

```bash
# 사용 가능한 프리셋 검색
specify preset search

# 카탈로그에서 프리셋 설치
specify preset add healthcare-compliance

# 로컬 디렉터리에서 설치 (개발용)
specify preset add --dev ./my-preset

# 특정 우선순위로 설치 (숫자가 낮을수록 우선순위가 높음)
specify preset add healthcare-compliance --priority 5

# 설치된 프리셋 목록 표시
specify preset list

# 특정 이름이 어떤 템플릿으로 해석되는지 확인
specify preset resolve spec-template

# 프리셋에 대한 상세 정보 확인
specify preset info healthcare-compliance

# 프리셋 제거
specify preset remove healthcare-compliance
```

## 프리셋 스태킹

여러 프리셋을 동시에 설치할 수 있습니다. `--priority` 플래그는 두 프리셋이 동일한
템플릿을 제공할 때 어느 쪽이 우선하는지를 제어합니다(숫자가 낮을수록 우선순위가 높음).

```bash
specify preset add enterprise-safe --priority 10      # base layer
specify preset add healthcare-compliance --priority 5  # overrides enterprise-safe
specify preset add pm-workflow --priority 1            # overrides everything
```

프리셋은 **기본적으로 오버라이드**하며, 병합하지 않습니다. 두 프리셋이 모두 기본
`replace` 전략으로 `spec-template`을 제공하면, 우선순위 숫자가 가장 낮은 쪽이
완전히 승리합니다. 그러나 프리셋은 **조합 전략(composition strategies)**을 사용하여
콘텐츠를 대체하는 대신 보강할 수도 있습니다.

### 조합 전략 (Composition Strategies)

프리셋은 콘텐츠를 결합하는 방식을 제어하기 위해 템플릿별로 `strategy`를 선언할 수
있습니다. `name` 필드는 우선순위 스택 내에서 어떤 템플릿과 조합할지를 식별하고,
`file`은 실제 콘텐츠 파일을 가리킵니다(관례 경로인 `templates/<name>.md`와
다를 수 있음).

```yaml
provides:
  templates:
    - type: "template"
      name: "spec-template"
      file: "templates/spec-addendum.md"
      strategy: "append"        # adds content after the core template
```

| 전략 | 설명 |
|----------|-------------|
| `replace` (기본값) | 하위 우선순위 템플릿을 완전히 대체합니다 |
| `prepend` | 해석된 하위 우선순위 템플릿 **앞에** 콘텐츠를 배치하며, 빈 줄로 구분합니다 |
| `append` | 해석된 하위 우선순위 템플릿 **뒤에** 콘텐츠를 배치하며, 빈 줄로 구분합니다 |
| `wrap` | 콘텐츠에 포함된 `{CORE_TEMPLATE}` 플레이스홀더(스크립트의 경우 `$CORE_SCRIPT`)가 하위 우선순위 콘텐츠로 치환됩니다 |

**지원되는 조합:**

| Type | `replace` | `prepend` | `append` | `wrap` |
|------|-----------|-----------|----------|--------|
| **template** | ✓ (기본값) | ✓ | ✓ | ✓ |
| **command** | ✓ (기본값) | ✓ | ✓ | ✓ |
| **script** | ✓ (기본값) | — | — | ✓ |

조합을 수행하는 여러 프리셋은 재귀적으로 연쇄 적용됩니다. 예를 들어, `prepend`를
사용하는 보안 프리셋과 `append`를 사용하는 컴플라이언스 프리셋이 있다면, 다음과
같은 결과가 생성됩니다: 보안 헤더 + 코어 콘텐츠 + 컴플라이언스 푸터.

## 카탈로그 관리

프리셋은 카탈로그를 통해 검색됩니다. 기본적으로 Spec Kit은 공식 카탈로그와
커뮤니티 카탈로그를 사용합니다.

> [!NOTE]
> 커뮤니티 프리셋은 각 저자가 독립적으로 제작하고 유지 관리합니다. 관리자는 카탈로그
> 항목이 완전하고 올바른 형식으로 되어 있는지만 확인하며, **프리셋 코드 자체를
> 검토, 감사, 보증, 또는 지원하지 않습니다**. 설치 전에 프리셋 소스 코드를 검토하고
> 사용은 본인의 판단에 따라 진행하십시오.

```bash
# 활성 카탈로그 목록 표시
specify preset catalog list

# 커스텀 카탈로그 추가
specify preset catalog add https://example.com/catalog.json --name my-org --install-allowed

# 카탈로그 제거
specify preset catalog remove my-org
```

## 프리셋 만들기

나만의 프리셋을 만들기 위해 복사할 수 있는 스캐폴드는 [scaffold/](scaffold/)를
참고하십시오.

1. `scaffold/`를 새 디렉터리로 복사합니다
2. 프리셋의 메타데이터로 `preset.yml`을 편집합니다
3. `templates/`에 템플릿을 추가하거나 교체합니다
4. `specify preset add --dev .`로 로컬에서 테스트합니다
5. `specify preset resolve spec-template`으로 확인합니다

## 환경 변수

| Variable | Description | Default |
|----------|-------------|---------|
| `SPECKIT_PRESET_CATALOG_URL` | 전체 카탈로그 스택을 단일 URL로 오버라이드합니다(모든 기본값을 대체) | 내장 기본 스택 |
| `GH_TOKEN` / `GITHUB_TOKEN` | GitHub에 호스팅된 URL(`raw.githubusercontent.com`, `github.com`, `api.github.com`, `codeload.github.com`)에 대한 인증 요청을 위한 GitHub 토큰입니다. 카탈로그 JSON이나 프리셋 ZIP이 비공개 GitHub 저장소에 호스팅된 경우 필요합니다. | 없음 |

#### 예시: 비공개 GitHub 호스팅 카탈로그 사용하기

```bash
# 토큰으로 인증합니다 (gh CLI, PAT, 또는 CI의 GITHUB_TOKEN)
export GITHUB_TOKEN=$(gh auth token)

# `specify preset catalog add`로 추가한 비공개 카탈로그를 검색합니다
specify preset search my-template

# 비공개 카탈로그에서 설치합니다
specify preset add my-template
```

토큰은 GitHub 도메인을 대상으로 하는 요청에 자동으로 첨부됩니다. GitHub가 아닌
카탈로그 URL은 항상 자격 증명 없이 가져옵니다.

## 설정 파일

| File | Scope | Description |
|------|-------|-------------|
| `.specify/preset-catalogs.yml` | Project | 이 프로젝트를 위한 커스텀 카탈로그 스택 |
| `~/.specify/preset-catalogs.yml` | User | 모든 프로젝트를 위한 커스텀 카탈로그 스택 |

## 향후 고려 사항

다음 개선 사항들이 향후 릴리스를 위해 검토 중입니다.

- **구조적 병합 전략** — 섹션 단위의 세밀함(예: "## Security만 대체")을 위해 Markdown
  섹션을 파싱합니다.
- **충돌 감지** — 조합 충돌을 감지하기 위한 `specify preset lint` / `specify preset doctor`.
