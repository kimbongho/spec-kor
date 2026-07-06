# Workflow Publishing Guide

이 가이드는 워크플로를 Spec Kit 워크플로 카탈로그에 게시하여 `specify workflow
search`로 검색 가능하게 만드는 방법을 설명합니다.

## 목차

1. [사전 준비 사항](#사전-준비-사항)
2. [워크플로 준비하기](#워크플로-준비하기)
3. [카탈로그에 제출하기](#카탈로그에-제출하기)
4. [검증 절차](#검증-절차)
5. [릴리스 워크플로](#릴리스-워크플로)
6. [모범 사례](#모범-사례)

---

## 사전 준비 사항

워크플로를 게시하기 전에 다음을 준비하십시오.

1. **유효한 워크플로**: `specify workflow run` 검증을 통과하는 동작하는 `workflow.yml`
2. **Git 저장소**: GitHub(또는 다른 공개 git 호스팅)에 호스팅된 워크플로
3. **문서**: 설명, 입력, 단계 그래프가 포함된 README.md
4. **라이선스**: 오픈소스 라이선스 파일(MIT, Apache 2.0 등)
5. **버전 관리**: `workflow.version` 필드에 명시된 시맨틱 버전
6. **테스트**: 실제 프로젝트에서 테스트된 워크플로

---

## 워크플로 준비하기

### 1. 워크플로 구조

다음과 같은 구조의 저장소에 워크플로를 호스팅하십시오.

```text
your-workflow/
├── workflow.yml               # Required: Workflow definition
├── README.md                  # Required: Documentation
├── LICENSE                    # Required: License file
└── CHANGELOG.md               # Recommended: Version history
```

### 2. workflow.yml 검증

정의가 유효한지 확인하십시오.

```yaml
schema_version: "1.0"

workflow:
  id: "your-workflow"              # Unique lowercase-hyphenated ID
  name: "Your Workflow Name"       # Human-readable name
  version: "1.0.0"                 # Semantic version
  author: "Your Name or Organization"
  description: "Brief description (one sentence)"
  integration: claude              # Default integration (optional)
  model: "claude-sonnet-4-20250514"         # Default model (optional)

requires:
  speckit_version: ">=0.6.1"
  integrations:
    any: ["claude", "gemini"]      # At least one required

inputs:
  spec:
    type: string
    required: true
    prompt: "Describe what you want to build"
  scope:
    type: string
    default: "full"
    enum: ["full", "backend-only", "frontend-only"]

steps:
  - id: specify
    command: speckit.specify
    input:
      args: "{{ inputs.spec }}"

  - id: review
    type: gate
    message: "Review the output."
    options: [approve, reject]
    on_reject: abort
```

**검증 체크리스트**:

- ✅ `id`는 하이픈이 포함된 소문자 영숫자입니다(한 글자 ID도 허용됨)
- ✅ `version`은 시맨틱 버전(X.Y.Z)을 따릅니다
- ✅ `description`은 간결합니다
- ✅ 모든 단계 ID는 고유합니다
- ✅ 단계 유형이 유효합니다: `command`, `prompt`, `shell`, `gate`, `if`, `switch`,
  `while`, `do-while`, `fan-out`, `fan-in`
- ✅ 단계 유형별로 필수 필드가 존재합니다(예: `if`의 경우 `condition`, `switch`의
  경우 `expression`)
- ✅ 입력 타입이 유효합니다: `string`, `number`, `boolean`
- ✅ 단계 ID에 `:`가 포함되어 있지 않습니다(`parentId:childId`와 같은
  엔진 생성 중첩 ID를 위해 예약됨)

### 3. 로컬에서 테스트

```bash
# Run with required inputs
specify workflow run ./workflow.yml --input spec="Build a user authentication system with OAuth support"

# Check validation
specify workflow info ./workflow.yml

# Resume after a gate pause
specify workflow resume <run_id>

# Check run status
specify workflow status <run_id>
```

### 4. GitHub Release 생성

워크플로 버전에 대한 GitHub 릴리스를 생성하십시오.

```bash
git tag v1.0.0
git push origin v1.0.0
```

원본 YAML URL은 다음과 같습니다.

```text
https://raw.githubusercontent.com/your-org/spec-kit-workflow-your-workflow/v1.0.0/workflow.yml
```

### 5. URL로부터 설치 테스트

```bash
specify workflow add your-workflow
# (once published to catalog)
```

---

## 카탈로그에 제출하기

### 카탈로그 이해하기

Spec Kit은 이중 카탈로그 시스템을 사용합니다.

- **`catalog.json`** — 공식적으로 검증된 워크플로 (기본적으로 설치 허용)
- **`catalog.community.json`** — 커뮤니티가 기여한 워크플로 (기본적으로 검색 전용)

모든 커뮤니티 워크플로는 `catalog.community.json`에 제출되어야 합니다.

### 1. spec-kit 저장소 포크하기

```bash
git clone https://github.com/YOUR-USERNAME/spec-kit.git
cd spec-kit
```

### 2. 커뮤니티 카탈로그에 워크플로 추가하기

`workflows/catalog.community.json`을 편집하여 워크플로를 추가하십시오.

> **⚠️ 항목은 워크플로 ID를 기준으로 알파벳순으로 정렬되어야 합니다.**
> `"workflows"` 객체 내에서 올바른 위치에 워크플로를 삽입하십시오.

```json
{
  "schema_version": "1.0",
  "updated_at": "2026-04-10T00:00:00Z",
  "catalog_url": "https://raw.githubusercontent.com/github/spec-kit/main/workflows/catalog.community.json",
  "workflows": {
    "your-workflow": {
      "id": "your-workflow",
      "name": "Your Workflow Name",
      "description": "Brief description of what your workflow automates",
      "author": "Your Name",
      "version": "1.0.0",
      "url": "https://raw.githubusercontent.com/your-org/spec-kit-workflow-your-workflow/v1.0.0/workflow.yml",
      "repository": "https://github.com/your-org/spec-kit-workflow-your-workflow",
      "license": "MIT",
      "requires": {
        "speckit_version": ">=0.15.0"
      },
      "tags": [
        "category",
        "automation"
      ],
      "created_at": "2026-04-10T00:00:00Z",
      "updated_at": "2026-04-10T00:00:00Z"
    }
  }
}
```

### 3. Pull Request 제출하기

```bash
git checkout -b add-your-workflow
git add workflows/catalog.community.json
git commit -m "Add your-workflow to community catalog

- Workflow ID: your-workflow
- Version: 1.0.0
- Author: Your Name
- Description: Brief description
"
git push origin add-your-workflow
```

**Pull Request 체크리스트**:

```markdown
## Workflow Submission

**Workflow Name**: Your Workflow Name
**Workflow ID**: your-workflow
**Version**: 1.0.0
**Repository**: https://github.com/your-org/spec-kit-workflow-your-workflow

### Checklist
- [ ] Valid workflow.yml (passes `specify workflow info`)
- [ ] README.md with description, inputs, and step graph
- [ ] LICENSE file included
- [ ] GitHub release created with raw YAML URL
- [ ] Workflow tested end-to-end with `specify workflow run`
- [ ] All gate steps have clear review messages
- [ ] Input prompts are descriptive
- [ ] Added to workflows/catalog.community.json (alphabetical order)
```

---

## 검증 절차

제출 후, 관리자는 다음 사항을 검토합니다.

1. **정의 검증** — 유효한 `workflow.yml`, 올바른 스키마
2. **단계 정확성** — 모든 단계 유형이 올바르게 사용되고, 유효하지 않은 참조가 없는지
3. **입력 설계** — 명확한 프롬프트, 합리적인 기본값과 열거형
4. **보안** — 악성 셸 명령어가 없고 안전한 작업인지
5. **문서** — 워크플로가 무엇을 하는지, 언제 사용해야 하는지 설명하는 명확한 README

검증이 완료되면 워크플로가 `specify workflow search`에 나타납니다.

---

## 릴리스 워크플로

새 버전을 릴리스할 때:

1. `workflow.yml`에서 `version`을 갱신합니다
2. CHANGELOG.md를 갱신합니다
3. 태그를 지정하고 푸시합니다: `git tag v1.1.0 && git push origin v1.1.0`
4. `workflows/catalog.community.json`의 `version`과 `url`을 갱신하는 PR을
   제출합니다

---

## 모범 사례

### 단계 설계

- **결정 지점에 게이트를 사용하십시오** — 사용자가 진행하기 전에 검토할 수
  있도록 각 주요 산출물 뒤에 `gate` 단계를 배치하십시오
- **단계를 집중되게 유지하십시오** — 각 단계는 한 가지 일을 해야 합니다;
  복잡한 단일 단계보다는 더 많은 단계를 선호하십시오
- **명확한 게이트 메시지를 제공하십시오** — 무엇을 검토해야 하는지, approve/reject가
  무엇을 의미하는지 설명하십시오

### 입력

- **설명적인 프롬프트를 사용하십시오** — `prompt` 필드는 워크플로 실행 시
  사용자에게 표시됩니다
- **합리적인 기본값을 설정하십시오** — 선택적 입력에는 일반적인 경우에 맞는
  기본값이 있어야 합니다
- **enum으로 제약하십시오** — 고정된 유효 값 집합이 있는 경우 검증을 위해
  `enum`을 사용하십시오
- **적절하게 타입을 지정하십시오** — 개수에는 `number`를, 플래그에는 `boolean`을,
  이름에는 `string`을 사용하십시오

### Shell 단계

- **셸은 사용자 권한으로 실행됩니다** — `shell` 단계는 로컬 명령어를 직접
  실행합니다; 기능 샌드박스는 없습니다. `requires`는 자문 성격의 사전 조건
  블록(인식되는 키: `speckit_version`, `integrations`)이며, **런타임 권한
  게이트가 아닙니다** — `requires.permissions`는 존재하지 않습니다. 민감한
  명령어는 `gate` 단계로 명시적으로 게이트하십시오.
- **파괴적인 명령어를 피하십시오** — 게이트를 통한 명시적 확인 없이 파일이나
  디렉터리를 삭제하지 마십시오
- **변수를 인용 부호로 감싸십시오** — 공백을 처리하기 위해 셸 명령어에서 올바른
  인용 부호를 사용하십시오
- **종료 코드를 확인하십시오** — 셸 단계 실패는 워크플로를 중단시킵니다; 명령어가
  견고한지 확인하십시오

#### 보안: shell 단계는 임의의 코드를 실행합니다

워크플로의 `shell` 단계는 `run` 필드를 `/bin/sh`(POSIX) 또는 플랫폼 셸을 통해
실행합니다. 단계와 사용자의 머신 사이에는 샌드박스가 없습니다: 악의적이거나
버그가 있는 `run` 블록은 환경 변수를 읽거나, 프로젝트 밖의 파일을 수정하거나,
데이터를 유출하거나, 권한을 상승시킬 수 있습니다.

카탈로그에 등재된 워크플로는 제출 시점에 검토됩니다([검증 절차](#검증-절차)
참고)만, `workflow.yml`을 직접 읽어보기 전까지는 모든 설치를 신뢰할 수 없는
소스로부터의 코드 실행으로 취급해야 합니다.

- **워크플로를 설치하기 전에**, 원본 YAML을 가져와 모든 `shell` 단계의 `run`
  필드를 직접 감사하십시오. `specify workflow info <name>`은 메타데이터(이름,
  버전, 입력, 단계 ID/유형)만 보여줄 뿐, 실제로 실행될 셸 콘텐츠는 보여주지
  않습니다.
- **`run` 블록에서는 보간보다 명시적인 명령어를 선호하십시오**:
  `{{ inputs.something }}` 치환은 인용 부호로 감싸고 `enum`으로 제약하여, 악의적인
  입력이 셸 문법을 삽입할 수 없도록 해야 합니다.
- **권한을 제한하십시오**: 셸 단계는 사용자의 환경을 상속합니다. 상승된 접근
  권한(sudo, 시크릿, GitHub 토큰)이 필요한 워크플로는 README에서 이를 명시적으로
  언급해야 리뷰어가 그 요구 사항을 파악할 수 있습니다.
- **작성자**: 워크플로의 셸 단계가 맥락 없이 봤을 때 위험해 보인다면(삭제,
  네트워크 호출, 자격 증명 읽기), README에 그 근거를 문서화하십시오. 검토 시점에
  정당화할 수 없는 셸 단계가 있는 제출은 관리자가 거부합니다.

### 통합 유연성

- **워크플로 수준에서 `integration`을 설정하십시오** — `workflow.integration`
  필드를 기본값으로 사용하십시오
- **단계별 오버라이드를 허용하십시오** — 필요한 경우 개별 단계가 다른 통합을
  지정할 수 있게 하십시오
- **필요한 통합을 문서화하십시오** — `requires.integrations`에 설치되어야 하는
  통합을 나열하십시오

### 표현식 참조

- **이전 단계만 참조하십시오** — `{{ steps.plan.output.file }}`과 같은 표현식은
  `plan`이 현재 단계 이전에 실행된 경우에만 동작합니다
- **`default` 필터를 사용하십시오** — `{{ val | default('fallback') }}`은 값이
  누락되어 실패하는 것을 방지합니다
- **표현식을 단순하게 유지하십시오** — 복잡한 로직은 표현식이 아니라 셸 단계에
  두어야 합니다
