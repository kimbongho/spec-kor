# 확장 프로그램 배포 가이드

이 가이드는 확장 프로그램을 Spec Kit 확장 카탈로그에 배포하여 `specify extension search`로 검색 가능하게 만드는 방법을 설명합니다.

## 목차

1. [사전 준비 사항](#사전-준비-사항)
2. [확장 프로그램 준비하기](#확장-프로그램-준비하기)
3. [카탈로그에 제출하기](#카탈로그에-제출하기)
4. [릴리스 워크플로우](#릴리스-워크플로우)
5. [모범 사례](#모범-사례)

---

## 사전 준비 사항

확장 프로그램을 배포하기 전에 다음 사항을 확인하십시오.

1. **유효한 확장 프로그램**: 유효한 `extension.yml` 매니페스트를 갖춘 동작하는 확장 프로그램
2. **Git 저장소**: GitHub(또는 기타 공개 git 호스팅)에 호스팅된 확장 프로그램
3. **문서**: 설치 및 사용 방법을 담은 README.md
4. **라이선스**: 오픈소스 라이선스 파일 (MIT, Apache 2.0 등)
5. **버전 관리**: 시맨틱 버전 관리 (예: 1.0.0)
6. **테스트**: 실제 프로젝트에서 테스트된 확장 프로그램

---

## 확장 프로그램 준비하기

### 1. 확장 프로그램 구조

확장 프로그램이 표준 구조를 따르는지 확인하십시오.

```text
your-extension/
├── extension.yml              # 필수: 확장 프로그램 매니페스트
├── README.md                  # 필수: 문서
├── LICENSE                    # 필수: 라이선스 파일
├── CHANGELOG.md               # 권장: 버전 이력
├── .gitignore                 # 권장: Git 무시 규칙
│
├── commands/                  # 확장 프로그램 커맨드
│   ├── command1.md
│   └── command2.md
│
├── config-template.yml        # 설정 템플릿 (필요한 경우)
│
└── docs/                      # 추가 문서
    ├── usage.md
    └── examples/
```

### 2. extension.yml 검증

매니페스트가 유효한지 확인하십시오.

```yaml
schema_version: "1.0"

extension:
  id: "your-extension"           # 고유한 소문자-하이픈 ID
  name: "Your Extension Name"     # 사람이 읽을 수 있는 이름
  version: "1.0.0"                # 시맨틱 버전
  description: "Brief description (one sentence)"
  author: "Your Name or Organization"
  repository: "https://github.com/your-org/spec-kit-your-extension"
  license: "MIT"
  homepage: "https://github.com/your-org/spec-kit-your-extension"

requires:
  speckit_version: ">=0.1.0"    # 필요한 spec-kit 버전

provides:
  commands:                       # 모든 커맨드 나열
    - name: "speckit.your-extension.command"
      file: "commands/command.md"
      description: "Command description"

tags:                             # 2~5개의 관련 태그
  - "category"
  - "tool-name"
```

**검증 체크리스트**:

- ✅ `id`는 하이픈만 사용한 소문자로 구성 (밑줄, 공백, 특수문자 불가)
- ✅ `version`은 시맨틱 버전 형식(X.Y.Z)을 따름
- ✅ `description`은 간결함 (100자 이내)
- ✅ `repository` URL이 유효하고 공개되어 있음
- ✅ 모든 커맨드 파일이 확장 프로그램 디렉터리에 존재함
- ✅ 태그는 소문자이며 설명적임

### 3. GitHub 릴리스 생성

확장 프로그램 버전에 대한 GitHub 릴리스를 생성하십시오.

```bash
# 릴리스 태그 지정
git tag v1.0.0
git push origin v1.0.0

# GitHub에서 릴리스 생성
# 이동: https://github.com/your-org/spec-kit-your-extension/releases/new
# - Tag: v1.0.0
# - Title: v1.0.0 - Release Name
# - Description: Changelog/release notes
```

릴리스 아카이브 URL은 다음과 같습니다.

```text
https://github.com/your-org/spec-kit-your-extension/archive/refs/tags/v1.0.0.zip
```

### 4. 설치 테스트

사용자가 릴리스에서 설치할 수 있는지 테스트하십시오.

```bash
# 개발용 설치 테스트
specify extension add --dev /path/to/your-extension

# GitHub 아카이브에서 테스트
specify extension add <extension-name> --from https://github.com/your-org/spec-kit-your-extension/archive/refs/tags/v1.0.0.zip
```

---

## 카탈로그에 제출하기

### 카탈로그 이해하기

Spec Kit은 이중 카탈로그 시스템을 사용합니다. 카탈로그의 동작 방식에 대한 자세한 내용은 메인 [Extensions README](README.md#extension-catalogs)를 참고하십시오.

**확장 프로그램 배포의 경우**: 모든 커뮤니티 확장 프로그램은 `extensions/catalog.community.json`에 나열됩니다. 사용자는 이 카탈로그를 둘러보고 신뢰하는 확장 프로그램을 자신의 `catalog.json`에 복사합니다.

### 제출 방법

확장 프로그램을 커뮤니티 카탈로그에 제출하려면 **[Extension Submission](https://github.com/github/spec-kit/issues/new?template=extension_submission.yml)** 템플릿을 사용해 새 이슈를 등록하십시오. 이 템플릿은 다음을 포함한 필요한 모든 메타데이터를 수집합니다.

- 확장 프로그램 ID, 이름, 버전
- 설명, 작성자, 라이선스
- 저장소, 다운로드 URL, 문서 링크
- 필요한 Spec Kit 버전 및 도구 종속성
- 커맨드 및 훅 개수
- 태그 및 주요 기능
- 테스트 확인 여부

> [!IMPORTANT]
> `extensions/catalog.community.json`을 직접 수정하는 풀 리퀘스트를 열지 **마십시오**. 모든 커뮤니티 확장 프로그램 제출은 이슈 템플릿을 통해 진행되어야 유지관리자가 항목을 검토하고 카탈로그를 업데이트할 수 있습니다.

### 제출 후 진행 과정

1. 이슈에는 자동으로 라벨이 지정되고 검토를 위해 유지관리자에게 배정됩니다
2. 유지관리자는 카탈로그 항목이 완전하고 올바른 형식인지 확인합니다
3. 승인되면 유지관리자가 확장 프로그램을 `extensions/catalog.community.json`과 README의 Community Extensions 표에 추가합니다
4. 확장 프로그램이 `specify extension search`를 통해 검색 가능해집니다

### 유지관리자가 확인하는 사항

- 카탈로그 항목 필드가 완전하고 올바른 형식인지 여부
- 다운로드 URL에 접근 가능한지 여부
- 저장소가 존재하고 `extension.yml` 매니페스트를 포함하는지 여부

> [!NOTE]
> 유지관리자는 확장 프로그램 코드 자체를 검토, 감사, 테스트하지 **않습니다**.

### 일반적인 검토 소요 기간

- **검토**: 영업일 기준 3~7일

### 기존 확장 프로그램 업데이트하기

이미 카탈로그에 등록된 확장 프로그램을 업데이트하려면 (예: 새 버전 출시 시), 업데이트된 버전, 다운로드 URL 및 변경된 다른 필드를 포함해 새 **[Extension Submission](https://github.com/github/spec-kit/issues/new?template=extension_submission.yml)** 이슈를 등록하십시오. 이슈에 기존 항목에 대한 업데이트임을 명시하십시오.

---

## 릴리스 워크플로우

### 새 버전 배포하기

새 버전을 릴리스할 때는 다음을 수행하십시오.

1. `extension.yml`에서 **버전 업데이트**:

   ```yaml
   extension:
     version: "1.1.0"  # 업데이트된 버전
   ```

2. **CHANGELOG.md 업데이트**:

   ```markdown
   ## [1.1.0] - 2026-02-15

   ### Added
   - New feature X

   ### Fixed
   - Bug fix Y
   ```

3. **GitHub 릴리스 생성**:

   ```bash
   git tag v1.1.0
   git push origin v1.1.0
   # GitHub에서 릴리스 생성
   ```

4. 새 버전과 다운로드 URL을 담아 [Extension Submission](https://github.com/github/spec-kit/issues/new?template=extension_submission.yml) 템플릿으로 **업데이트 제출 등록**. 이슈에 기존 항목에 대한 업데이트임을 명시하십시오.

---

## 모범 사례

### 확장 프로그램 설계

1. **단일 책임**: 각 확장 프로그램은 하나의 도구/통합에 집중해야 함
2. **명확한 네이밍**: 설명적이고 모호하지 않은 이름 사용
3. **최소 종속성**: 불필요한 종속성 회피
4. **하위 호환성**: 시맨틱 버전 관리를 엄격히 준수

### 문서

1. **README.md 구조**:
   - 개요 및 기능
   - 설치 방법
   - 설정 가이드
   - 사용 예시
   - 문제 해결
   - 기여 가이드라인

2. **커맨드 문서**:
   - 명확한 설명
   - 사전 요구사항 목록
   - 단계별 안내
   - 오류 처리 안내
   - 예시

3. **설정**:
   - 템플릿 파일 제공
   - 모든 옵션 문서화
   - 예시 포함
   - 기본값 설명

### 보안

1. **입력 검증**: 모든 사용자 입력 검증
2. **하드코딩된 비밀정보 금지**: 자격증명을 절대 포함하지 않음
3. **안전한 종속성**: 신뢰할 수 있는 종속성만 사용
4. **정기적인 감사**: 취약점 점검

### 유지보수

1. **이슈 대응**: 1~2주 이내에 이슈 대응
2. **정기적인 업데이트**: 종속성을 최신 상태로 유지
3. **변경 이력**: 상세한 변경 이력 유지
4. **지원 중단(Deprecation)**: 호환성이 깨지는 변경 사항은 사전 공지

### 커뮤니티

1. **라이선스**: 관대한 오픈소스 라이선스 사용 (MIT, Apache 2.0)
2. **기여**: 기여를 환영함
3. **행동 강령**: 존중하고 포용적인 태도 유지
4. **지원**: 도움을 받을 수 있는 방법 제공 (이슈, 토론, 이메일)

---

## FAQ

### Q: 비공개/독점 확장 프로그램을 배포할 수 있나요?

A: 메인 카탈로그는 공개 확장 프로그램 전용입니다. 비공개 확장 프로그램의 경우:

- 자체 catalog.json 파일을 호스팅하십시오
- 사용자가 카탈로그를 추가: `specify extension add-catalog https://your-domain.com/catalog.json`
- 아직 구현되지 않음 - Phase 4에서 제공 예정

### Q: 검토는 얼마나 걸리나요?

A: 일반적으로 영업일 기준 3~7일입니다. 기존 확장 프로그램의 업데이트는 대개 더 빠릅니다.

### Q: 확장 프로그램이 거부되면 어떻게 되나요?

A: 수정해야 할 사항에 대한 피드백을 받게 됩니다. 변경 사항을 반영한 후 다시 제출하십시오.

### Q: 확장 프로그램을 언제든지 업데이트할 수 있나요?

A: 예, 업데이트된 버전과 다운로드 URL을 담아 새 [Extension Submission](https://github.com/github/spec-kit/issues/new?template=extension_submission.yml) 이슈를 등록하십시오. 기존 항목에 대한 업데이트임을 명시하십시오.

### Q: 카탈로그에 등록되려면 인증을 받아야 하나요?

A: 아니요. 모든 커뮤니티 확장 프로그램은 제출이 검토되고 승인되면 카탈로그에 나열됩니다.

### Q: 확장 프로그램에 유료 기능을 포함할 수 있나요?

A: 확장 프로그램은 무료이며 오픈소스여야 합니다. 상업적 지원/서비스는 허용되지만 핵심 기능은 반드시 무료여야 합니다.

---

## 지원

- **카탈로그 관련 이슈**: <https://github.com/statsperform/spec-kit/issues>
- **확장 프로그램 템플릿**: <https://github.com/statsperform/spec-kit-extension-template> (제공 예정)
- **개발 가이드**: EXTENSION-DEVELOPMENT-GUIDE.md 참고
- **커뮤니티**: 토론 및 Q&A

---

## 부록: 카탈로그 스키마

### 전체 카탈로그 항목 스키마

```json
{
  "name": "string (required)",
  "id": "string (required, unique)",
  "description": "string (required, <200 chars)",
  "author": "string (required)",
  "version": "string (required, semver)",
  "download_url": "string (required, valid URL)",
  "sha256": "string (optional, SHA-256 hex digest of the archive at download_url; verified before install)",
  "repository": "string (required, valid URL)",
  "homepage": "string (optional, valid URL)",
  "documentation": "string (optional, valid URL)",
  "changelog": "string (optional, valid URL)",
  "license": "string (required)",
  "requires": {
    "speckit_version": "string (required, version specifier)",
    "tools": [
      {
        "name": "string (required)",
        "version": "string (optional, version specifier)",
        "required": "boolean (default: false)"
      }
    ]
  },
  "provides": {
    "commands": "integer (optional)",
    "hooks": "integer (optional)"
  },
  "tags": ["array of strings (2-10 tags)"],
  "verified": "boolean (default: false, set by maintainers)",
  "downloads": "integer (auto-updated)",
  "stars": "integer (auto-updated)",
  "created_at": "string (ISO 8601 datetime)",
  "updated_at": "string (ISO 8601 datetime)"
}
```

### 유효한 태그

권장 태그 카테고리:

- **통합**: jira, linear, github, gitlab, azure-devops
- **카테고리**: issue-tracking, vcs, ci-cd, documentation, testing
- **플랫폼**: atlassian, microsoft, google
- **기능**: automation, reporting, deployment, monitoring

확장 프로그램을 가장 잘 설명하는 2~5개의 태그를 사용하십시오.

---

*최종 업데이트: 2026-01-28*
*카탈로그 형식 버전: 1.0*
