<div align="center">
    <img src="./media/logo_large.webp" alt="Spec Kit Logo" width="200" height="200"/>
    <h1>🌱 Spec Kit</h1>
    <h3><em>고품질 소프트웨어를 더 빠르게 만드세요.</em></h3>
</div>

<p align="center">
    <strong>모든 것을 처음부터 즉흥적으로(vibe coding) 작성하는 대신, 제품 시나리오와 예측 가능한 결과에 집중할 수 있게 해주는 오픈소스 툴킷입니다.</strong>
</p>

<p align="center">
    <a href="https://github.com/github/spec-kit/releases/latest"><img src="https://img.shields.io/github/v/release/github/spec-kit" alt="Latest Release"/></a>
    <a href="https://github.com/github/spec-kit/stargazers"><img src="https://img.shields.io/github/stars/github/spec-kit?style=social" alt="GitHub stars"/></a>
    <a href="https://github.com/github/spec-kit/blob/main/LICENSE"><img src="https://img.shields.io/github/license/github/spec-kit" alt="License"/></a>
    <a href="https://github.github.io/spec-kit/"><img src="https://img.shields.io/badge/docs-GitHub_Pages-blue" alt="Documentation"/></a>
</p>

---

## 목차

- [🤔 Spec-Driven Development란?](#spec-driven-development란)
- [⚡ 시작하기](#시작하기)
- [📽️ 영상 개요](#️-영상-개요)
- [🌍 커뮤니티](#커뮤니티)
- [🤖 지원되는 AI 코딩 에이전트 통합](#지원되는-ai-코딩-에이전트-통합)
- [🔧 Specify CLI 레퍼런스](#specify-cli-레퍼런스)
- [🧩 Spec Kit을 나만의 것으로 만들기: 확장 & 프리셋](#spec-kit을-나만의-것으로-만들기-확장-프리셋)
- [📦 번들: 역할 기반 설정](#번들-역할-기반-설정)
- [📚 핵심 철학](#핵심-철학)
- [🌟 개발 단계](#개발-단계)
- [🎯 실험적 목표](#실험적-목표)
- [🔧 사전 준비 사항](#사전-준비-사항)
- [📖 더 알아보기](#더-알아보기)
- [📋 상세 프로세스](#상세-프로세스)
- [💬 지원](#지원)
- [🙏 감사의 말](#감사의-말)
- [📄 라이선스](#라이선스)

## 🤔 Spec-Driven Development란?

Spec-Driven Development는 전통적인 소프트웨어 개발의 각본을 **뒤집습니다**. 수십 년간 코드가 왕이었습니다 - 스펙은 코딩이라는 "진짜 작업"이 시작되면 버려지는 발판에 불과했습니다. Spec-Driven Development는 이를 바꿉니다: **스펙이 실행 가능해지며**, 단지 구현을 안내하는 것을 넘어 직접 작동하는 구현을 생성합니다.

## ⚡ 시작하기

### 1. Specify CLI 설치

**[uv](https://docs.astral.sh/uv/)**가 필요합니다 ([uv 설치](./docs/install/uv.md)). `vX.Y.Z`를 [Releases](https://github.com/github/spec-kit/releases)의 최신 태그로 교체하십시오:

```bash
uv tool install specify-cli --from git+https://github.com/github/spec-kit.git@vX.Y.Z
```

대체 설치 방법, 검증, 업그레이드, 문제 해결에 대해서는 [설치 가이드](./docs/installation.md)를 참고하십시오.

### 2. 프로젝트 초기화

```bash
specify init my-project --integration copilot
cd my-project
```

업데이트를 확인하거나 설치된 CLI를 업그레이드하려면 자체 관리 명령을 사용하십시오. 자세한 시나리오와 커스터마이즈 옵션은 [업그레이드 가이드](./docs/upgrade.md)를 참고하십시오.

```bash
# Check whether a newer release is available (read-only — does not modify anything)
specify self check

# Preview what would run, without actually upgrading
specify self upgrade --dry-run

# Upgrade in place to the latest stable release (auto-detects uv tool vs pipx install)
specify self upgrade

# Or pin a specific release tag (replace vX.Y.Z[suffix] with your desired release tag)
specify self upgrade --tag vX.Y.Z[suffix]
```

단독으로 `specify self upgrade`를 실행하면 `pip install -U`나 `npm update` 같은 명령의 프롬프트 없는(no-prompt) 동작과 마찬가지로 즉시 실행됩니다. `uv tool` 설치의 경우, 내부적으로 `uv tool install specify-cli --force --from <git ref>`를 실행하므로 dev, alpha/beta/rc, 빌드 메타데이터 접미사를 포함한 고정된 릴리스 태그도 동작합니다. `uvx`(임시 실행) 실행과 소스 체크아웃은 감지되어 설치 프로그램을 실행하는 대신 경로별 안내를 제공합니다. 설치 프로그램 서브프로세스가 실행될 수 있는 시간을 제한하려면 `SPECIFY_UPGRADE_TIMEOUT_SECS`를 설정하십시오 (기본값: 타임아웃 없음 - 필요하면 `Ctrl+C`로 중단).

### 3. 프로젝트 원칙 수립

프로젝트 디렉터리에서 코딩 에이전트를 실행하십시오. 대부분의 에이전트는 spec-kit을 `/speckit.*` 슬래시 커맨드로 노출합니다; 스킬 모드의 Codex CLI는 대신 `$speckit-*`를 사용합니다; GitHub Copilot CLI는 `/agents`로 에이전트를 선택하거나 프롬프트에서 직접 지정합니다.

**`/speckit.constitution`** 커맨드를 사용하여 이후의 모든 개발을 이끌 프로젝트의 지배 원칙과 개발 가이드라인을 만드십시오.

```bash
/speckit.constitution Create principles focused on code quality, testing standards, user experience consistency, and performance requirements
```

### 4. 스펙 작성

**`/speckit.specify`** 커맨드를 사용하여 만들고자 하는 것을 설명하십시오. 기술 스택이 아니라 **무엇을(what)**과 **왜(why)**에 집중하십시오.

```bash
/speckit.specify Build an application that can help me organize my photos in separate photo albums. Albums are grouped by date and can be re-organized by dragging and dropping on the main page. Albums are never in other nested albums. Within each album, photos are previewed in a tile-like interface.
```

### 5. 기술 구현 계획 작성

**`/speckit.plan`** 커맨드를 사용하여 기술 스택과 아키텍처 선택을 제공하십시오.

```bash
/speckit.plan The application uses Vite with minimal number of libraries. Use vanilla HTML, CSS, and JavaScript as much as possible. Images are not uploaded anywhere and metadata is stored in a local SQLite database.
```

### 6. 작업으로 분해

**`/speckit.tasks`**를 사용하여 구현 계획으로부터 실행 가능한 작업 목록을 만드십시오.

```bash
/speckit.tasks
```

### 7. 구현 실행

**`/speckit.implement`**를 사용하여 모든 작업을 실행하고 계획에 따라 기능을 구축하십시오.

```bash
/speckit.implement
```

자세한 단계별 안내는 [종합 가이드](./spec-driven.md)를 참고하십시오.

## 📽️ 영상 개요

실제로 동작하는 Spec Kit을 보고 싶으신가요? [영상 개요](https://www.youtube.com/watch?v=a9eR1xsfvHg&pp=0gcJCckJAYcqIYzv)를 시청해 보십시오!

[![Spec Kit 영상 헤더](/media/spec-kit-video-header.jpg)](https://www.youtube.com/watch?v=a9eR1xsfvHg&pp=0gcJCckJAYcqIYzv)

## 🌍 커뮤니티

[Spec Kit 문서 사이트](https://github.github.io/spec-kit/)에서 커뮤니티가 기여한 리소스를 살펴보십시오:

- [Extensions](https://github.github.io/spec-kit/community/extensions.html) — 커맨드, 훅, 기능
- [Presets](https://github.github.io/spec-kit/community/presets.html) — 템플릿 및 용어 재정의
- [Bundles](https://github.github.io/spec-kit/community/bundles.html) — 기존 컴포넌트로 구성된 역할 및 팀 스택
- [Walkthroughs](https://github.github.io/spec-kit/community/walkthroughs.html) — 엔드투엔드 SDD 시나리오
- [Friends](https://github.github.io/spec-kit/community/friends.html) — Spec Kit을 확장하거나 기반으로 하는 프로젝트

> [!NOTE]
> 커뮤니티 기여물은 각 작성자가 독립적으로 만들고 유지 관리합니다. 설치 전에 소스 코드를 검토하고 각자의 판단에 따라 사용하십시오.

기여하고 싶으신가요? [Extension Publishing Guide](extensions/EXTENSION-PUBLISHING-GUIDE.md), [Presets Publishing Guide](presets/PUBLISHING.md), 또는 [Community Bundles guide](docs/community/bundles.md)를 참고하십시오.

## 🤖 지원되는 AI 코딩 에이전트 통합

Spec Kit은 CLI 도구와 IDE 기반 어시스턴트를 포함해 30개 이상의 AI 코딩 에이전트와 함께 동작합니다. 참고 사항과 사용법이 포함된 전체 목록은 [지원되는 AI 코딩 에이전트 통합](https://github.github.io/spec-kit/reference/integrations.html) 가이드를 참고하십시오.

설치된 버전에서 사용 가능한 모든 통합을 확인하려면 `specify integration list`를 실행하십시오.

## 사용 가능한 슬래시 커맨드

`specify init`을 실행한 후, AI 코딩 에이전트는 구조화된 개발을 위해 다음 슬래시 커맨드에 접근할 수 있습니다. 스킬 모드를 지원하는 통합의 경우, `--integration <agent> --integration-options="--skills"`를 전달하면 슬래시 커맨드 프롬프트 파일 대신 에이전트 스킬이 설치됩니다.

### 핵심 커맨드

Spec-Driven Development 워크플로우의 필수 커맨드:

| 커맨드                  | 에이전트 스킬            | 설명                                                                |
| ------------------------ | ---------------------- | -------------------------------------------------------------------------- |
| `/speckit.constitution`  | `speckit-constitution` | 프로젝트의 지배 원칙과 개발 가이드라인을 생성하거나 업데이트   |
| `/speckit.specify`       | `speckit-specify`      | 만들고자 하는 것을 정의 (요구 사항과 사용자 스토리)              |
| `/speckit.plan`          | `speckit-plan`         | 선택한 기술 스택으로 기술 구현 계획을 작성          |
| `/speckit.tasks`         | `speckit-tasks`        | 구현을 위한 실행 가능한 작업 목록을 생성                          |
| `/speckit.taskstoissues` | `speckit-taskstoissues`| 생성된 작업 목록을 추적 및 실행을 위한 GitHub 이슈로 변환 |
| `/speckit.implement`     | `speckit-implement`    | 계획에 따라 기능을 구축하기 위해 모든 작업을 실행               |
| `/speckit.converge`      | `speckit-converge`     | 스펙/계획/작업 대비 코드베이스를 평가하고 남은 작업을 새 작업으로 추가 |

### 선택적 커맨드

향상된 품질과 검증을 위한 추가 커맨드:

| 커맨드              | 에이전트 스킬            | 설명                                                                                                                          |
| -------------------- | ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| `/speckit.clarify`   | `speckit-clarify`      | 명세가 불충분한 영역을 명확히 함 (`/speckit.plan` 전에 권장; 이전 이름 `/quizme`)                                                |
| `/speckit.analyze`   | `speckit-analyze`      | 아티팩트 간 일관성 및 커버리지 분석 (`/speckit.tasks` 이후, `/speckit.implement` 이전에 실행)                             |
| `/speckit.checklist` | `speckit-checklist`    | 요구 사항의 완전성, 명확성, 일관성을 검증하는 커스텀 품질 체크리스트 생성 (일종의 "영어를 위한 유닛 테스트") |

## 🔧 Specify CLI 레퍼런스

전체 커맨드 세부 사항, 옵션, 예시는 [CLI Reference](https://github.github.io/spec-kit/reference/overview.html)를 참고하십시오.

## 🧩 Spec Kit을 나만의 것으로 만들기: 확장 & 프리셋

Spec Kit은 서로 보완적인 두 가지 시스템 - **확장(extensions)**과 **프리셋(presets)** - 그리고 일회성 조정을 위한 프로젝트 로컬 재정의를 통해 필요에 맞게 조정할 수 있습니다:

| 우선순위 | 컴포넌트 유형                                    | 위치                         |
| -------: | ------------------------------------------------- | -------------------------------- |
|      ⬆ 1 | 프로젝트 로컬 재정의                           | `.specify/templates/overrides/`  |
|        2 | 프리셋 — 코어 & 확장 커스터마이즈             | `.specify/presets/templates/`    |
|        3 | 확장 — 새로운 기능 추가                 | `.specify/extensions/templates/` |
|      ⬇ 4 | Spec Kit 코어 — 내장 SDD 커맨드 & 템플릿 | `.specify/templates/`            |

- **템플릿**은 **런타임**에 해석됩니다 - Spec Kit은 스택을 위에서 아래로 순회하며 첫 번째로 일치하는 것을 사용합니다.
- 프로젝트 로컬 재정의(`.specify/templates/overrides/`)를 사용하면 전체 프리셋을 만들지 않고도 단일 프로젝트에 대한 일회성 조정을 할 수 있습니다.
- **확장/프리셋 커맨드**는 **설치 시점**에 적용됩니다 - `specify extension add` 또는 `specify preset add`를 실행하면, 커맨드 파일이 에이전트 디렉터리(예: `.claude/commands/`)에 작성됩니다.
- 여러 프리셋이나 확장이 동일한 커맨드를 제공하는 경우, 가장 높은 우선순위의 버전이 적용됩니다. 제거 시, 그다음으로 높은 우선순위의 버전이 자동으로 복원됩니다.
- 재정의나 커스터마이즈가 없는 경우, Spec Kit은 코어 기본값을 사용합니다.

### 확장 — 새로운 기능 추가

Spec Kit의 코어를 넘어서는 기능이 필요할 때 **확장**을 사용하십시오. 확장은 새로운 커맨드와 템플릿을 도입합니다 - 예를 들어, 내장 SDD 커맨드에서 다루지 않는 도메인별 워크플로우를 추가하거나, 외부 도구와 통합하거나, 완전히 새로운 개발 단계를 추가하는 것입니다. 확장은 *Spec Kit이 할 수 있는 것*을 확장합니다.

```bash
# Search available extensions
specify extension search

# Install an extension
specify extension add <extension-name>
```

예를 들어, 확장은 Jira 통합, 구현 이후 코드 리뷰, V-모델 테스트 추적성, 또는 프로젝트 상태 진단을 추가할 수 있습니다.

전체 커맨드 가이드는 [Extensions reference](https://github.github.io/spec-kit/reference/extensions.html)를 참고하십시오. 사용 가능한 목록은 [community extensions](https://github.github.io/spec-kit/community/extensions.html)를 둘러보십시오.

### 프리셋 — 기존 워크플로우 커스터마이즈

새로운 기능을 추가하지 않고 Spec Kit이 *동작하는 방식*을 바꾸고 싶을 때 **프리셋**을 사용하십시오. 프리셋은 코어 *및* 설치된 확장과 함께 제공되는 템플릿과 커맨드를 재정의합니다 - 예를 들어, 컴플라이언스 지향 스펙 형식을 강제하거나, 도메인별 용어를 사용하거나, 계획과 작업에 조직 표준을 적용하는 것입니다. 프리셋은 Spec Kit과 그 확장이 생성하는 산출물과 지시 사항을 커스터마이즈합니다.

```bash
# Search available presets
specify preset search

# Install a preset
specify preset add <preset-name>
```

예를 들어, 프리셋은 규제 추적성을 요구하도록 스펙 템플릿을 재구성하거나, 사용 중인 방법론(예: Agile, Kanban, Waterfall, jobs-to-be-done, 또는 도메인 주도 설계)에 맞게 워크플로우를 조정하거나, 계획에 필수 보안 검토 게이트를 추가하거나, 테스트 우선 작업 순서를 강제하거나, 전체 워크플로우를 다른 언어로 지역화할 수 있습니다. [pirate-speak 데모](https://github.com/mnriem/spec-kit-pirate-speak-preset-demo)는 커스터마이즈가 얼마나 깊이 갈 수 있는지 보여줍니다. 여러 프리셋을 우선순위 순서로 쌓을 수 있습니다.

해석 순서와 우선순위 스태킹을 포함한 전체 커맨드 가이드는 [Presets reference](https://github.github.io/spec-kit/reference/presets.html)를 참고하십시오.

## 📦 번들: 역할 기반 설정

확장과 프리셋은 개별적인 빌딩 블록입니다. **번들(bundle)**은 확장, 프리셋, 단계, 워크플로우 등을 엄선하여 하나의
버전 관리되는, 역할 지향적인 설정으로 패키징하므로 팀 전체의 역할(제품 관리자, 비즈니스
분석가, 보안 연구원, 개발자 등)을 명령 하나로 준비할 수 있습니다.

번들은 직접 작성한 `bundle.yml` 매니페스트로 기술됩니다. 이 매니페스트는 각
컴포넌트를 특정 버전에 고정하고, 선택적으로 특정 통합을 대상으로 지정합니다; `integration`이
없는 번들은 **에이전트에 무관(agnostic)**하며 프로젝트가 이미 사용 중인 통합을 그대로 상속합니다.

```bash
# Discover bundles in the active catalog stack
specify bundle search [<query>]

# Inspect the exact component set a bundle will add (equals what install does)
specify bundle info <bundle-id>

# Install a bundle's full component set in one operation
specify bundle install <bundle-id>

# See what's installed, then update or remove non-destructively
specify bundle list
specify bundle update <bundle-id>     # or --all
specify bundle remove <bundle-id>     # removes only this bundle's components
```

번들은 **우선순위가 매겨진 카탈로그 스택**(프로젝트 > 사용자 > 내장)으로부터 해석됩니다.
각 소스는 설치 정책을 가집니다: `install-allowed` 소스에서는 설치할 수 있는 반면,
`discovery-only` 소스는 `search`/`info`에서는 보이지만 설치는 거부됩니다. `specify bundle catalog list|add|remove`로 스택을 관리하십시오.

작성자는 번들을 로컬에서 검증하고 패키징합니다. 배포는 빌드된
아티팩트를 호스팅하고 카탈로그 소스를 추가하는 것입니다; 커뮤니티 번들 제출은
필요한 컴포넌트 카탈로그와 설치 증빙을 검토할 수 있도록 [Bundle Submission](https://github.com/github/spec-kit/issues/new?template=bundle_submission.yml)
이슈 템플릿을 사용합니다:

```bash
specify bundle validate --path ./my-bundle      # structural + reference checks
specify bundle build --path ./my-bundle         # produce a versioned .zip artifact
```

[`examples/bundles/`](examples/bundles/) 아래에 바로 읽어 볼 수 있는 네 가지 예시 매니페스트가
있습니다 (제품 관리자, 비즈니스 분석가,
보안 연구원, 개발자).

핵심 보장 사항: `info`는 `install`이 추가할 내용을 정확히 보여줍니다 (투명성);
설치는 멱등적(idempotent)이며 프로젝트 루트에 국한됩니다; `remove`는 다른 설치된 번들이
여전히 필요로 하는 컴포넌트를 절대 건드리지 않습니다; 그리고 모든 소비/작성 커맨드는
로컬 또는 고정된 소스에 대해 **오프라인**으로 동작합니다.

### 무엇을 언제 사용할지

| 목표 | 사용할 것 |
| --- | --- |
| 완전히 새로운 커맨드나 워크플로우 추가 | 확장(Extension) |
| 스펙, 계획, 작업의 형식 커스터마이즈 | 프리셋(Preset) |
| 외부 도구나 서비스 통합 | 확장(Extension) |
| 조직 또는 규제 표준 강제 | 프리셋(Preset) |
| 재사용 가능한 도메인별 템플릿 배포 | 둘 다 가능 — 템플릿 재정의는 프리셋, 새 커맨드와 함께 번들된 템플릿은 확장 |
| 완전한 역할 기반 설정을 명령 하나로 준비 | 번들(Bundle) |

## 📚 핵심 철학

Spec-Driven Development는 다음을 강조하는 구조화된 프로세스입니다:

- 스펙이 "*어떻게(how)*"보다 먼저 "*무엇을(what)*"을 정의하는 **의도 기반 개발(intent-driven development)**
- 가드레일과 조직의 원칙을 사용한 **풍부한 스펙 작성**
- 프롬프트로부터의 원샷 코드 생성이 아닌 **여러 단계에 걸친 개선**
- 스펙 해석을 위한 고급 AI 모델 역량에 대한 **높은 의존**

## 🌟 개발 단계

| 단계                                    | 초점                    | 핵심 활동                                                                                                                                                     |
| ---------------------------------------- | ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **0-to-1 개발** ("그린필드")    | 처음부터 생성    | <ul><li>높은 수준의 요구 사항으로 시작</li><li>스펙 생성</li><li>구현 단계 계획</li><li>프로덕션 수준의 애플리케이션 구축</li></ul> |
| **창의적 탐색**                 | 병렬 구현 | <ul><li>다양한 솔루션 탐색</li><li>여러 기술 스택 & 아키텍처 지원</li><li>UX 패턴 실험</li></ul>                         |
| **반복적 개선** ("브라운필드") | 브라운필드 현대화 | <ul><li>기능을 반복적으로 추가</li><li>레거시 시스템 현대화</li><li>프로세스 적응</li></ul>                                                                |

기존 프로젝트의 경우, Spec Kit 도구 업데이트와 기능
아티팩트 진화를 분리해서 유지하십시오: 업그레이드 시에는 관리되는 프로젝트 파일을 갱신하고,
의도된 동작이 변경될 때는 `specs/` 아티팩트를 업데이트하십시오.
[Evolving Specs 가이드](./docs/guides/evolving-specs.md)는
권장되는 브라운필드 루프를 설명합니다.

## 🎯 실험적 목표

우리의 연구와 실험은 다음에 초점을 맞춥니다:

### 기술 독립성

- 다양한 기술 스택을 사용하여 애플리케이션 생성
- Spec-Driven Development가 특정 기술, 프로그래밍 언어, 프레임워크에 얽매이지 않는 프로세스라는 가설 검증

### 엔터프라이즈 제약 조건

- 미션 크리티컬 애플리케이션 개발 실증
- 조직의 제약 조건(클라우드 제공자, 기술 스택, 엔지니어링 관행) 반영
- 엔터프라이즈 디자인 시스템과 컴플라이언스 요구 사항 지원

### 사용자 중심 개발

- 서로 다른 사용자 집단과 선호에 맞는 애플리케이션 구축
- 다양한 개발 접근 방식 지원 (즉흥적인 vibe-coding부터 AI 네이티브 개발까지)

### 창의적이고 반복적인 프로세스

- 병렬 구현 탐색이라는 개념 검증
- 견고한 반복적 기능 개발 워크플로우 제공
- 업그레이드와 현대화 작업을 다루도록 프로세스 확장

## 🔧 사전 준비 사항

- **Linux/macOS/Windows**
- [지원되는](#지원되는-ai-코딩-에이전트-통합) AI 코딩 에이전트.
- 패키지 관리를 위한 [uv](https://docs.astral.sh/uv/) (권장) 또는 영구 설치를 위한 [pipx](https://pipx.pypa.io/)
- [Python 3.11+](https://www.python.org/downloads/)
- [Git](https://git-scm.com/downloads)

에이전트 관련 문제가 발생하면, 통합을 개선할 수 있도록 이슈를 열어 주십시오.

## 📖 더 알아보기

- **[완전한 Spec-Driven Development 방법론](./spec-driven.md)** - 전체 프로세스에 대한 심층 탐구
- **[상세 안내](#상세-프로세스)** - 단계별 구현 가이드

---

## 📋 상세 프로세스

<details>
<summary>단계별 상세 안내를 보려면 클릭하십시오</summary>

Specify CLI를 사용하여 프로젝트를 부트스트랩할 수 있으며, 이를 통해 필요한 아티팩트가 환경에 반영됩니다. 다음을 실행하십시오:

```bash
specify init <project_name>
```

또는 현재 디렉터리에서 초기화하십시오:

```bash
specify init .
# or use the --here flag
specify init --here
# Skip confirmation when the directory already has files
specify init . --force
# or
specify init --here --force
```

![Specify CLI bootstrapping a new project in the terminal](./media/specify_cli.gif)

대화형 터미널에서는 사용 중인 코딩 에이전트 통합을 선택하라는 메시지가 표시됩니다. CI나 파이프 실행 같은 비대화형 세션에서는 `--integration`을 전달하지 않으면 `specify init`이 기본적으로 GitHub Copilot을 사용합니다. 터미널에서 직접 통합을 미리 지정할 수도 있습니다:

```bash
specify init <project_name> --integration copilot
specify init <project_name> --integration gemini
specify init <project_name> --integration codex

# Or in current directory:
specify init . --integration copilot
specify init . --integration codex --integration-options="--skills"

# or use --here flag
specify init --here --integration copilot
specify init --here --integration codex --integration-options="--skills"

# Force merge into a non-empty current directory
specify init . --force --integration copilot

# or
specify init --here --force --integration copilot
```

CLI는 선택한 에이전트의 CLI 도구가 설치되어 있는지 확인합니다(CLI가 필요한 통합의 경우). 예를 들어 Claude Code, Gemini CLI, Qwen Code, opencode, Codex CLI, Qoder CLI, Tabnine CLI, Kiro CLI, Pi Coding Agent, Oh My Pi, Forge, Goose, Mistral Vibe, ZCode 등입니다. 필요한 도구가 설치되어 있지 않거나, 적절한 도구 확인 없이 템플릿만 받고 싶다면 명령에 `--ignore-agent-tools`를 사용하십시오:

```bash
specify init <project_name> --integration copilot --ignore-agent-tools
```

### **1단계:** 프로젝트 원칙 수립

프로젝트 폴더로 이동하여 코딩 에이전트를 실행하십시오. 이 예시에서는 `claude`를 사용합니다.

![Bootstrapping Claude Code environment](./media/bootstrap-claude-code.gif)

`/speckit.constitution`, `/speckit.specify`, `/speckit.plan`, `/speckit.tasks`, `/speckit.implement` 커맨드가 사용 가능하다면 올바르게 구성된 것입니다.

첫 번째 단계는 `/speckit.constitution` 커맨드를 사용하여 프로젝트의 지배 원칙을 수립하는 것입니다. 이는 이후의 모든 개발 단계에서 일관된 의사 결정을 보장하는 데 도움이 됩니다:

```text
/speckit.constitution Create principles focused on code quality, testing standards, user experience consistency, and performance requirements. Include governance for how these principles should guide technical decisions and implementation choices.
```

이 단계는 코딩 에이전트가 스펙 작성, 계획 수립, 구현 단계에서 참조할 프로젝트의 기초적인 가이드라인을 담은 `.specify/memory/constitution.md` 파일을 생성하거나 업데이트합니다.

### **2단계:** 프로젝트 스펙 작성

프로젝트 원칙이 수립되었으면, 이제 기능 스펙을 작성할 수 있습니다. `/speckit.specify` 커맨드를 사용한 다음, 개발하고자 하는 프로젝트의 구체적인 요구 사항을 제공하십시오.

> [!IMPORTANT]
> 무엇을(what) 만들려고 하는지, 그리고 왜(why) 만들려고 하는지를 최대한 명시적으로 밝히십시오. **이 시점에서는 기술 스택에 집중하지 마십시오**.

예시 프롬프트:

```text
Develop Taskify, a team productivity platform. It should allow users to create projects, add team members,
assign tasks, comment and move tasks between boards in Kanban style. In this initial phase for this feature,
let's call it "Create Taskify," let's have multiple users but the users will be declared ahead of time, predefined.
I want five users in two different categories, one product manager and four engineers. Let's create three
different sample projects. Let's have the standard Kanban columns for the status of each task, such as "To Do,"
"In Progress," "In Review," and "Done." There will be no login for this application as this is just the very
first testing thing to ensure that our basic features are set up. For each task in the UI for a task card,
you should be able to change the current status of the task between the different columns in the Kanban work board.
You should be able to leave an unlimited number of comments for a particular card. You should be able to, from that task
card, assign one of the valid users. When you first launch Taskify, it's going to give you a list of the five users to pick
from. There will be no password required. When you click on a user, you go into the main view, which displays the list of
projects. When you click on a project, you open the Kanban board for that project. You're going to see the columns.
You'll be able to drag and drop cards back and forth between different columns. You will see any cards that are
assigned to you, the currently logged in user, in a different color from all the other ones, so you can quickly
see yours. You can edit any comments that you make, but you can't edit comments that other people made. You can
delete any comments that you made, but you can't delete comments anybody else made.
```

이 프롬프트를 입력하면, Claude Code가 계획 수립과 스펙 초안 작성 과정을 시작하는 것을 볼 수 있습니다. Claude Code는 저장소를 설정하기 위해 몇몇 내장 스크립트도 실행합니다.

이 단계가 완료되면, 새로운 브랜치(예: `001-create-taskify`)가 생성되고, `specs/001-create-taskify` 디렉터리에 새로운 스펙이 만들어집니다.

생성된 스펙에는 템플릿에서 정의된 대로 사용자 스토리와 기능 요구 사항 집합이 포함되어 있어야 합니다.

이 단계에서 프로젝트 폴더의 내용은 다음과 비슷해야 합니다:

```text
.
├── .specify
│   ├── memory
│   │   └── constitution.md
│   ├── scripts
│   │   └── bash
│   │       ├── check-prerequisites.sh
│   │       ├── common.sh
│   │       ├── create-new-feature.sh
│   │       ├── setup-plan.sh
│   │       └── setup-tasks.sh
│   └── templates
│       ├── plan-template.md
│       ├── spec-template.md
│       └── tasks-template.md
└── specs
    └── 001-create-taskify
        └── spec.md
```

### **3단계:** 기능 스펙 명확화 (계획 수립 전 필수)

기본 스펙이 만들어졌으면, 첫 시도에서 제대로 담기지 않은 요구 사항을 명확히 할 수 있습니다.

이후의 재작업을 줄이기 위해 기술 계획을 세우기 **전에** 구조화된 명확화 워크플로우를 실행해야 합니다.

권장 순서:

1. `/speckit.clarify`(구조화된 방식) 사용 – 순차적이고 커버리지 기반의 질문을 통해 답변을 Clarifications 섹션에 기록합니다.
2. 여전히 모호하게 느껴지는 부분이 있다면 선택적으로 임의 형식의 자유로운 개선을 이어서 진행합니다.

명확화를 의도적으로 건너뛰고 싶다면(예: 스파이크나 탐색적 프로토타입), 에이전트가 누락된 명확화 사항 때문에 막히지 않도록 이를 명시적으로 밝히십시오.

자유 형식 개선 프롬프트 예시 (필요하다면 `/speckit.clarify` 이후에):

```text
For each sample project or project that you create there should be a variable number of tasks between 5 and 15
tasks for each one randomly distributed into different states of completion. Make sure that there's at least
one task in each stage of completion.
```

또한 Claude Code에게 **Review & Acceptance Checklist**를 검증하도록 요청하여, 검증되었거나 요구 사항을 충족하는 항목은 체크하고 그렇지 않은 항목은 체크하지 않은 채로 남겨 두어야 합니다. 다음 프롬프트를 사용할 수 있습니다:

```text
Read the review and acceptance checklist, and check off each item in the checklist if the feature spec meets the criteria. Leave it empty if it does not.
```

Claude Code와의 상호작용을 스펙에 대해 명확히 하고 질문할 기회로 활용하는 것이 중요합니다 - **첫 시도를 최종본으로 취급하지 마십시오**.

### **4단계:** 계획 생성

이제 기술 스택과 그 밖의 기술적 요구 사항을 구체적으로 지정할 수 있습니다. 프로젝트 템플릿에 내장된 `/speckit.plan` 커맨드를 다음과 같은 프롬프트와 함께 사용할 수 있습니다:

```text
We are going to generate this using .NET Aspire, using Postgres as the database. The frontend should use
Blazor server with drag-and-drop task boards, real-time updates. There should be a REST API created with a projects API,
tasks API, and a notifications API.
```

이 단계의 출력에는 여러 구현 세부 사항 문서가 포함되며, 디렉터리 트리는 다음과 비슷해집니다:

```text
.
├── CLAUDE.md
├── .specify
│   ├── memory
│   │   └── constitution.md
│   ├── scripts
│   │   └── bash
│   │       ├── check-prerequisites.sh
│   │       ├── common.sh
│   │       ├── create-new-feature.sh
│   │       ├── setup-plan.sh
│   │       └── setup-tasks.sh
│   └── templates
│       ├── CLAUDE-template.md
│       ├── plan-template.md
│       ├── spec-template.md
│       └── tasks-template.md
└── specs
    └── 001-create-taskify
        ├── contracts
        │   ├── api-spec.json
        │   └── signalr-spec.md
        ├── data-model.md
        ├── plan.md
        ├── quickstart.md
        ├── research.md
        └── spec.md
```

`research.md` 문서를 확인하여 지시 사항에 따라 올바른 기술 스택이 사용되었는지 확인하십시오. 눈에 띄는 구성 요소가 있다면 Claude Code에게 다듬어 달라고 요청하거나, 사용하려는 플랫폼/프레임워크(예: .NET)의 로컬에 설치된 버전을 확인하도록 요청할 수도 있습니다.

또한, 선택한 기술 스택이 빠르게 변화하는 것(예: .NET Aspire, JS 프레임워크)이라면, 다음과 같은 프롬프트로 Claude Code에게 해당 기술 스택에 대한 세부 사항을 조사하도록 요청할 수 있습니다:

```text
I want you to go through the implementation plan and implementation details, looking for areas that could
benefit from additional research as .NET Aspire is a rapidly changing library. For those areas that you identify that
require further research, I want you to update the research document with additional details about the specific
versions that we are going to be using in this Taskify application and spawn parallel research tasks to clarify
any details using research from the web.
```

이 과정에서 Claude Code가 엉뚱한 것을 조사하는 데 갇혀 있는 것을 발견할 수도 있습니다 - 다음과 같은 프롬프트로 올바른 방향으로 유도할 수 있습니다:

```text
I think we need to break this down into a series of steps. First, identify a list of tasks
that you would need to do during implementation that you're not sure of or would benefit
from further research. Write down a list of those tasks. And then for each one of these tasks,
I want you to spin up a separate research task so that the net results is we are researching
all of those very specific tasks in parallel. What I saw you doing was it looks like you were
researching .NET Aspire in general and I don't think that's gonna do much for us in this case.
That's way too untargeted research. The research needs to help you solve a specific targeted question.
```

> [!NOTE]
> Claude Code가 지나치게 의욕적으로 요청하지 않은 구성 요소를 추가할 수 있습니다. 그 변경의 근거와 출처를 명확히 설명해 달라고 요청하십시오.

### **5단계:** Claude Code에게 계획 검증 요청

계획이 준비되었으면, Claude Code가 이를 살펴보며 빠진 부분이 없는지 확인하도록 해야 합니다. 다음과 같은 프롬프트를 사용할 수 있습니다:

```text
Now I want you to go and audit the implementation plan and the implementation detail files.
Read through it with an eye on determining whether or not there is a sequence of tasks that you need
to be doing that are obvious from reading this. Because I don't know if there's enough here. For example,
when I look at the core implementation, it would be useful to reference the appropriate places in the implementation
details where it can find the information as it walks through each step in the core implementation or in the refinement.
```

이는 구현 계획을 다듬는 데 도움이 되며, Claude Code가 계획 수립 과정에서 놓친 잠재적인 사각지대를 피하는 데 도움을 줍니다. 초기 개선 작업이 완료되면, 구현으로 넘어가기 전에 Claude Code에게 체크리스트를 한 번 더 검토하도록 요청하십시오.

또한 ([GitHub CLI](https://docs.github.com/en/github-cli/github-cli)가 설치되어 있다면) Claude Code에게 현재 브랜치에서 `main`으로 상세한 설명이 담긴 풀 리퀘스트를 생성하도록 요청하여, 작업이 제대로 추적되도록 할 수 있습니다.

> [!NOTE]
> 에이전트에게 구현을 맡기기 전에, Claude Code에게 과도하게 설계된 부분이 있는지 세부 사항을 교차 확인하도록 요청하는 것도 좋습니다(기억하십시오 - 지나치게 의욕적일 수 있습니다). 과도하게 설계된 구성 요소나 결정이 있다면, Claude Code에게 이를 해결하도록 요청할 수 있습니다. Claude Code가 계획을 수립할 때 반드시 준수해야 할 기초 자료로서 `.specify/memory/constitution.md`의 헌법을 따르는지 확인하십시오.

### **6단계:** /speckit.tasks로 작업 분해 생성

구현 계획이 검증되었으면, 이제 계획을 올바른 순서로 실행할 수 있는 구체적이고 실행 가능한 작업으로 분해할 수 있습니다. `/speckit.tasks` 커맨드를 사용하여 구현 계획으로부터 상세한 작업 분해를 자동으로 생성하십시오:

```text
/speckit.tasks
```

이 단계는 기능 스펙 디렉터리에 다음을 포함하는 `tasks.md` 파일을 생성합니다:

- **사용자 스토리별로 정리된 작업 분해** - 각 사용자 스토리는 고유한 작업 집합을 가진 별도의 구현 단계가 됨
- **의존성 관리** - 작업은 컴포넌트 간 의존성을 준수하도록 순서가 매겨짐 (예: 서비스 이전에 모델, 엔드포인트 이전에 서비스)
- **병렬 실행 마커** - 병렬로 실행할 수 있는 작업은 개발 워크플로우를 최적화하기 위해 `[P]`로 표시됨
- **파일 경로 명세** - 각 작업은 구현이 이루어져야 할 정확한 파일 경로를 포함함
- **테스트 우선 개발 구조** - 테스트가 요청된 경우, 테스트 작업이 구현보다 먼저 작성되도록 포함되고 순서가 매겨짐
- **체크포인트 검증** - 각 사용자 스토리 단계는 독립적인 기능을 검증하기 위한 체크포인트를 포함함

생성된 tasks.md는 `/speckit.implement` 커맨드를 위한 명확한 로드맵을 제공하여, 코드 품질을 유지하고 사용자 스토리의 점진적인 전달을 가능하게 하는 체계적인 구현을 보장합니다.

### **7단계:** 구현

준비가 되면, `/speckit.implement` 커맨드를 사용하여 구현 계획을 실행하십시오:

```text
/speckit.implement
```

`/speckit.implement` 커맨드는 다음을 수행합니다:

- 모든 선행 조건(헌법, 스펙, 계획, 작업)이 갖춰져 있는지 검증
- `tasks.md`로부터 작업 분해를 파싱
- 의존성과 병렬 실행 마커를 준수하며 올바른 순서로 작업을 실행
- 작업 계획에서 정의된 TDD 접근 방식을 따름
- 진행 상황 업데이트를 제공하고 오류를 적절히 처리

> [!IMPORTANT]
> 코딩 에이전트는 로컬 CLI 명령(예: `dotnet`, `npm` 등)을 실행합니다 - 머신에 필요한 도구가 설치되어 있는지 확인하십시오.

구현이 완료되면, 애플리케이션을 테스트하고 CLI 로그에는 나타나지 않을 수 있는 런타임 오류(예: 브라우저 콘솔 오류)를 해결하십시오. 이러한 오류는 복사하여 코딩 에이전트에게 다시 붙여 넣어 해결을 요청할 수 있습니다.

</details>

---

## 💬 지원

지원이 필요하면 [GitHub 이슈](https://github.com/github/spec-kit/issues/new)를 열어 주십시오. 버그 리포트, 기능 요청, Spec-Driven Development 사용에 관한 질문을 환영합니다.

## 🙏 감사의 말

이 프로젝트는 [John Lam](https://github.com/jflam)의 작업과 연구에 크게 영향을 받았으며 이를 기반으로 합니다.

## 📄 라이선스

이 프로젝트는 MIT 오픈소스 라이선스 조건에 따라 라이선스가 부여됩니다. 전체 조건은 [LICENSE](./LICENSE) 파일을 참고하십시오.
