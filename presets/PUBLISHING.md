# Preset Publishing Guide

이 가이드는 프리셋을 Spec Kit 프리셋 카탈로그에 게시하여 `specify preset search`로
검색 가능하게 만드는 방법을 설명합니다.

## 목차

1. [사전 준비 사항](#사전-준비-사항)
2. [프리셋 준비하기](#프리셋-준비하기)
3. [카탈로그에 제출하기](#카탈로그에-제출하기)
4. [검증 절차](#검증-절차)
5. [릴리스 워크플로](#릴리스-워크플로)
6. [모범 사례](#모범-사례)

---

## 사전 준비 사항

프리셋을 게시하기 전에 다음을 준비하십시오.

1. **유효한 프리셋**: 유효한 `preset.yml` 매니페스트를 가진 동작하는 프리셋
2. **Git 저장소**: GitHub(또는 다른 공개 git 호스팅)에 호스팅된 프리셋
3. **문서**: **이 프리셋**의 사용법을 설명하는, 프리셋 범위의 README.md — 유효한
   `specify preset add ...` 설치 명령어를 포함해야 함 (자세한 내용은
   [Usage README Requirements](#usage-readme-요구-사항) 참고)
4. **라이선스**: 오픈소스 라이선스 파일(MIT, Apache 2.0 등)
5. **버전 관리**: 시맨틱 버전(예: 1.0.0)
6. **테스트**: `specify preset add --dev`로 실제 프로젝트에서 테스트된 프리셋

---

## 프리셋 준비하기

### 1. 프리셋 구조

프리셋이 표준 구조를 따르는지 확인하십시오.

```text
your-preset/
├── preset.yml                 # Required: Preset manifest
├── README.md                  # Required: Documentation
├── LICENSE                    # Required: License file
├── CHANGELOG.md               # Recommended: Version history
│
├── templates/                 # Template overrides
│   ├── spec-template.md
│   ├── plan-template.md
│   └── ...
│
└── commands/                  # Command overrides (optional)
    └── speckit.specify.md
```

새 프리셋을 만드는 경우 [scaffold](scaffold/)에서 시작하십시오.

### 2. preset.yml 검증

매니페스트가 유효한지 확인하십시오.

```yaml
schema_version: "1.0"

preset:
  id: "your-preset"               # Unique lowercase-hyphenated ID
  name: "Your Preset Name"        # Human-readable name
  version: "1.0.0"                # Semantic version
  description: "Brief description (one sentence)"
  author: "Your Name or Organization"
  repository: "https://github.com/your-org/spec-kit-preset-your-preset"
  license: "MIT"

requires:
  speckit_version: ">=0.1.0"      # Required spec-kit version

provides:
  templates:
    - type: "template"
      name: "spec-template"
      file: "templates/spec-template.md"
      description: "Custom spec template"
      replaces: "spec-template"

tags:                              # 2-5 relevant tags
  - "category"
  - "workflow"
```

**검증 체크리스트**:

- ✅ `id`는 하이픈만 사용한 소문자입니다(언더스코어, 공백, 특수문자 금지)
- ✅ `version`은 시맨틱 버전(X.Y.Z)을 따릅니다
- ✅ `description`은 간결합니다(200자 미만)
- ✅ `repository` URL이 유효하고 공개되어 있습니다
- ✅ 모든 템플릿 및 명령어 파일이 프리셋 디렉터리에 존재합니다
- ✅ 템플릿 이름은 하이픈만 사용한 소문자입니다
- ✅ 명령어 이름은 점 표기법을 사용합니다(예: `speckit.specify`)
- ✅ 태그는 소문자이며 설명적입니다

### 3. 로컬에서 테스트

```bash
# Install from local directory
specify preset add --dev /path/to/your-preset

# Verify templates resolve from your preset
specify preset resolve spec-template

# Verify preset info
specify preset info your-preset

# List installed presets
specify preset list

# Remove when done testing
specify preset remove your-preset
```

프리셋에 명령어 오버라이드가 포함된 경우, 에이전트 디렉터리에 표시되는지 확인하십시오.

```bash
# Check Claude commands (if using Claude)
ls .claude/commands/speckit.*.md

# Check Copilot commands (if using Copilot)
ls .github/agents/speckit.*.agent.md

# Check Gemini commands (if using Gemini)
ls .gemini/commands/speckit.*.toml
```

### 4. GitHub Release 생성

프리셋 버전에 대한 GitHub 릴리스를 생성하십시오.

```bash
# Tag the release
git tag v1.0.0
git push origin v1.0.0
```

릴리스 아카이브 URL은 다음과 같습니다.

```text
https://github.com/your-org/spec-kit-preset-your-preset/archive/refs/tags/v1.0.0.zip
```

### 5. 아카이브로부터 설치 테스트

```bash
specify preset add --from https://github.com/your-org/spec-kit-preset-your-preset/archive/refs/tags/v1.0.0.zip
```

### Usage README 요구 사항

카탈로그의 `documentation` 필드는 더 넓은 프레임워크나 별도 CLI를 홍보하는 문서가
아니라, **이 프리셋**의 사용법을 설명하는 README를 가리켜야 합니다.

제출 워크플로는 연결된 README가 GitHub에 호스팅된, 경로가 `README.md`로 끝나는,
읽기 가능한 파일로 해석되며, 유효한 `specify preset add ...` 명령어를 최소 하나
포함하는지를 **기계적으로 강제**합니다. 나머지 항목들(모노레포에서 프리셋 범위의
README를 우선하는 것, 최소한의 구조를 다루는 것)은 사람인 리뷰어가 확인하는
기대 사항이므로, 변경 요청으로 반려되지 않도록 이를 준수하십시오.

- **`documentation`을 프리셋 범위의 README로 지정하십시오.** 프리셋이 하위
  디렉터리(예: `presets/<id>/`)에 위치한 모노레포에서는, 저장소 루트 README가
  아니라 해당 디렉터리 내부의 README(`presets/<id>/README.md`)를 링크하십시오.
  루트 README는 종종 마케팅/개요 페이지이며, 카탈로그는 대신 프리셋 사용법을
  보여줘야 합니다. 핵심 요구 사항은 이 README가 `documentation` URL에서 도달
  가능해야 한다는 것입니다 — 그래야 사용자가 릴리스 아티팩트를 다운로드하기
  *전에* 읽을 수 있습니다. 동일한 파일이 릴리스 ZIP 내부에도 함께 포함되어도
  무방합니다.
- **유효한 Spec Kit CLI 설치 명령어를 포함하십시오** *(강제됨)*. 연결된 README는
  최소 하나의 `specify preset add ...` 호출을 포함해야 합니다. 가급적 Download
  URL과 일치하는 카탈로그 설치 형식을 사용하십시오.

  ```bash
  # <download-url> is the same URL you submit as the catalog Download URL —
  # either the tag archive or a release asset, e.g.:
  specify preset add --from https://github.com/<org>/<repo>/archive/refs/tags/vX.Y.Z.zip
  specify preset add --from https://github.com/<org>/<repo>/releases/download/vX.Y.Z/<id>-X.Y.Z.zip
  ```

  `specify preset add <id>`와 `specify preset add --dev <path>`도 허용되지만,
  `--from <download-url>` 형식이 README가 정확히 이 프리셋 릴리스를 문서화하고
  있음을 보여주는 가장 명확한 신호입니다.
- **최소한의 구조를 다루어** 독자가 이 프리셋이 적합한지 판단할 수 있게 하십시오.
  - 프리셋이 무엇을 하는지 / 무엇을 제공하는지
  - 위의 Spec Kit CLI 문법을 사용한 설치 명령어
  - 언제 사용해야 하는지 / 언제 사용하지 말아야 하는지

연결된 README에 유효한 `specify preset add ...` 명령어가 없는 제출은 **검증에
실패**하며(워크플로 검사 2d), 수정되기 전까지 추가되지 않습니다.

---

## 카탈로그에 제출하기

### 카탈로그 이해하기

Spec Kit은 이중 카탈로그 시스템을 사용합니다.

- **`catalog.json`** — 공식적으로 검증된 프리셋 (기본적으로 설치 허용)
- **`catalog.community.json`** — 커뮤니티가 기여한 프리셋 (기본적으로 검색 전용)

모든 커뮤니티 프리셋은 `catalog.community.json`에 제출되어야 합니다.

### 1. spec-kit 저장소 포크하기

```bash
git clone https://github.com/YOUR-USERNAME/spec-kit.git
cd spec-kit
```

### 2. 커뮤니티 카탈로그에 프리셋 추가하기

`presets/catalog.community.json`을 편집하여 프리셋을 추가하십시오.

> **⚠️ 항목은 프리셋 ID를 기준으로 알파벳순으로 정렬되어야 합니다.** `"presets"`
> 객체 내에서 올바른 위치에 프리셋을 삽입하십시오.

```json
{
  "schema_version": "1.0",
  "updated_at": "2026-03-10T00:00:00Z",
  "catalog_url": "https://raw.githubusercontent.com/github/spec-kit/main/presets/catalog.community.json",
  "presets": {
    "your-preset": {
      "name": "Your Preset Name",
      "id": "your-preset",
      "description": "Brief description of what your preset provides",
      "author": "Your Name",
      "version": "1.0.0",
      "download_url": "https://github.com/your-org/spec-kit-preset-your-preset/archive/refs/tags/v1.0.0.zip",
      "sha256": "OPTIONAL: SHA-256 hex digest of the archive above; verified before install",
      "repository": "https://github.com/your-org/spec-kit-preset-your-preset",
      "documentation": "https://github.com/your-org/spec-kit-preset-your-preset/blob/main/README.md",
      "license": "MIT",
      "requires": {
        "speckit_version": ">=0.1.0"
      },
      "provides": {
        "templates": 3,
        "commands": 1
      },
      "tags": [
        "category",
        "workflow"
      ],
      "created_at": "2026-03-10T00:00:00Z",
      "updated_at": "2026-03-10T00:00:00Z"
    }
  }
}
```

### 3. 커뮤니티 프리셋 테이블 갱신하기

`docs/community/presets.md`의 docs 사이트에 있는 Community Presets 테이블에
프리셋을 추가하십시오.

```markdown
| Your Preset Name | Brief description of what your preset does | N templates, M commands[, P scripts] | — | [repo-name](https://github.com/your-org/spec-kit-preset-your-preset) |
```

프리셋 **이름**(테이블의 첫 번째 열)을 기준으로 알파벳순으로 행을 삽입하십시오.

### 4. Pull Request 제출하기

```bash
git checkout -b add-your-preset
git add presets/catalog.community.json docs/community/presets.md
git commit -m "Add your-preset to community catalog

- Preset ID: your-preset
- Version: 1.0.0
- Author: Your Name
- Description: Brief description
"
git push origin add-your-preset
```

**Pull Request 체크리스트**:

```markdown
## Preset Submission

**Preset Name**: Your Preset Name
**Preset ID**: your-preset
**Version**: 1.0.0
**Repository**: https://github.com/your-org/spec-kit-preset-your-preset

### Checklist
- [ ] Valid preset.yml manifest
- [ ] Usage README with a valid `specify preset add ...` command, linked from `documentation` (preset-scoped README recommended for monorepos)
- [ ] LICENSE file included
- [ ] GitHub release created
- [ ] Preset tested with `specify preset add --dev`
- [ ] Templates resolve correctly (`specify preset resolve`)
- [ ] Commands register to agent directories (if applicable)
- [ ] Commands match template sections (command + template are coherent)
- [ ] Added to presets/catalog.community.json
- [ ] Added row to docs/community/presets.md table
```

---

## 검증 절차

제출 후, 관리자는 다음 사항을 검토합니다.

1. **매니페스트 검증** — 유효한 `preset.yml`, 모든 파일이 존재하는지 여부
2. **템플릿 품질** — 템플릿이 유용하고 잘 구조화되어 있는지
3. **명령어 일관성** — 명령어가 템플릿에 존재하는 섹션을 참조하는지
4. **보안** — 악성 콘텐츠가 없고 파일 작업이 안전한지
5. **문서** — `documentation`에 연결된 README가 *이* 프리셋의 사용법을 설명하고,
   유효한 `specify preset add ...` 명령어를 포함하는지

> **리뷰어 참고 사항:** 워크플로는 *구조*를 기계적으로 확인할 수 있습니다(연결된
> README가 해석되고 유효한 `specify preset add ...` 스니펫을 포함하는지; 이
> 스니펫이 `--from <url>` 형식을 사용하는 경우, 그 URL이 제출된 다운로드 URL과
> 정확히 일치해야 함 — `specify preset add <id>`와 같은 다른 허용 형식은 다운로드
> URL을 전혀 참조하지 않음). README가 *이* 프리셋을 진정으로 문서화하고 있는지는
> 부분적으로 콘텐츠에 대한 판단이므로, 승인 전에 연결된 문서가 별도 제품이나
> CLI로의 단순한 유도 통로가 아닌지 사람인 리뷰어가 여전히 확인해야 합니다.

검증이 완료되면 `verified: true`가 설정되고 프리셋이 `specify preset search`에
나타납니다.

---

## 릴리스 워크플로

새 버전을 릴리스할 때:

1. `preset.yml`에서 `version`을 갱신합니다
2. CHANGELOG.md를 갱신합니다
3. 태그를 지정하고 푸시합니다: `git tag v1.1.0 && git push origin v1.1.0`
4. `presets/catalog.community.json`의 `version`과 `download_url`을 갱신하는
   PR을 제출합니다

---

## 모범 사례

### 템플릿 설계

- **섹션을 명확하게 유지하십시오** — LLM이 대체할 수 있는 제목과 플레이스홀더
  텍스트를 사용하십시오
- **명령어를 템플릿과 일치시키십시오** — 프리셋이 명령어를 오버라이드하는 경우,
  해당 명령어가 템플릿의 섹션을 참조하도록 하십시오
- **커스터마이징 지점을 문서화하십시오** — HTML 주석을 사용하여 사용자가 무엇을
  변경해야 하는지 안내하십시오

### 이름 지정

- 프리셋 ID는 설명적이어야 합니다: `healthcare-compliance`, `enterprise-safe`,
  `startup-lean`
- 일반적인 이름은 피하십시오: `my-preset`, `custom`, `test`

### 스태킹

- 다른 프리셋과 함께 스택될 때 잘 동작하도록 설계하십시오
- 변경이 필요한 템플릿만 오버라이드하십시오
- 프리셋이 어떤 템플릿과 명령어를 수정하는지 문서화하십시오

### 명령어 오버라이드

- 출력 형식뿐 아니라 워크플로 자체가 변경되어야 할 때만 명령어를 오버라이드하십시오
- 템플릿 섹션만 다르면 되는 경우, 템플릿 오버라이드로 충분합니다
- 여러 에이전트(Claude, Gemini, Copilot)로 명령어 오버라이드를 테스트하십시오
