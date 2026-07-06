# Spec Kit Extensions

핵심 프레임워크를 비대해지지 않게 유지하면서 새로운 기능을 추가할 수 있는 [Spec Kit](https://github.com/github/spec-kit)의 확장 시스템입니다.

## 확장 카탈로그

Spec Kit은 서로 다른 목적을 가진 두 가지 카탈로그 파일을 제공합니다.

### 사용자 카탈로그 (`catalog.json`)

- **목적**: Spec Kit CLI가 사용하는 기본 업스트림 확장 카탈로그
- **기본 상태**: 업스트림 프로젝트에서는 설계상 비어 있으며, 사용자 또는 조직이 신뢰하는 확장으로 채운 포크/사본을 만들어 사용합니다
- **위치(업스트림)**: GitHub에 호스팅된 spec-kit 저장소의 `extensions/catalog.json`
- **CLI 기본값**: 재정의하지 않는 한 `specify extension` 명령은 기본적으로 업스트림 카탈로그 URL을 사용합니다
- **조직 카탈로그**: `SPECKIT_CATALOG_URL`을 조직의 포크 또는 호스팅된 카탈로그 JSON으로 지정하면 업스트림 기본값 대신 이를 사용합니다
- **커스터마이징**: 커뮤니티 카탈로그의 항목을 조직 카탈로그로 복사하거나, 직접 확장을 추가할 수 있습니다

**재정의 예시:**
```bash
# 기본 업스트림 카탈로그를 조직의 카탈로그로 재정의
export SPECKIT_CATALOG_URL="https://your-org.com/spec-kit/catalog.json"
specify extension search  # 이제 업스트림 기본값 대신 조직의 카탈로그를 사용합니다
```

### 커뮤니티 참조 카탈로그 (`catalog.community.json`)

> [!NOTE]
> 커뮤니티 확장은 각 작성자가 독립적으로 만들고 유지 관리합니다. 관리자는 카탈로그 항목이 완전하고 올바른 형식인지만 확인하며, **확장 코드 자체를 검토, 감사, 보증, 지원하지 않습니다**. 설치 전에 확장 소스 코드를 직접 검토하고, 사용은 전적으로 본인의 판단에 따라 이루어져야 합니다.

- **목적**: 커뮤니티가 기여한 확장을 둘러볼 수 있음
- **상태**: 활성 상태 - 커뮤니티에서 제출한 확장을 포함
- **위치**: `extensions/catalog.community.json`
- **용도**: 사용 가능한 확장을 발견하기 위한 참조 카탈로그
- **제출**: [이슈 템플릿](https://github.com/github/spec-kit/issues/new?template=extension_submission.yml)을 통해 커뮤니티 기여를 받습니다

**동작 방식:**

## 확장을 사용 가능하게 만들기

팀이 어떤 확장을 발견하고 설치할 수 있는지는 사용자가 제어합니다.

### 옵션 1: 큐레이션된 카탈로그(조직에 권장)

승인된 확장으로 `catalog.json`을 채웁니다.

1. 다양한 소스에서 확장을 **찾습니다**:
   - `catalog.community.json`에서 커뮤니티 확장을 살펴봅니다
   - 조직 저장소에서 비공개/내부 확장을 찾습니다
   - 신뢰할 수 있는 제3자로부터 확장을 발견합니다
2. 확장을 **검토**하고 제공할 확장을 선택합니다
3. 선택한 확장 항목을 자신의 `catalog.json`에 **추가**합니다
4. 이제 **팀원**이 이를 발견하고 설치할 수 있습니다:
   - `specify extension search`는 큐레이션된 카탈로그를 보여줍니다
   - `specify extension add <name>`은 카탈로그에서 설치합니다

**이점**: 사용 가능한 확장에 대한 완전한 제어, 팀 일관성, 조직 승인 워크플로

**예시**: `catalog.community.json`의 항목을 자신의 `catalog.json`으로 복사하면, 팀원이 이름으로 발견하고 설치할 수 있습니다.

### 옵션 2: 직접 URL(임시 사용에 적합)

카탈로그 큐레이션을 생략하고, 팀원이 URL을 사용해 직접 설치합니다.

```bash
specify extension add <extension-name> --from https://github.com/org/spec-kit-ext/archive/refs/tags/v1.0.0.zip
```

**이점**: 일회성 테스트나 비공개 확장에 빠르게 사용할 수 있습니다

**단점**: 이 방식으로 설치한 확장은 `catalog.json`에도 추가하지 않는 한, 다른 팀원의 `specify extension search`에는 나타나지 않습니다.

## 사용 가능한 커뮤니티 확장

> [!NOTE]
> 커뮤니티 확장은 각 작성자가 독립적으로 만들고 유지 관리합니다. 관리자는 카탈로그 항목이 완전하고 올바른 형식인지만 확인하며, **확장 코드 자체를 검토, 감사, 보증, 지원하지 않습니다**. Community Extensions 웹사이트 또한 제3자 리소스입니다. 설치 전에 확장 소스 코드를 직접 검토하고, 사용은 전적으로 본인의 판단에 따라 이루어져야 합니다.

🔍 **[Community Extensions 웹사이트](https://speckit-community.github.io/extensions/)에서 커뮤니티 확장을 둘러보고 검색하세요.**

사용 가능한 커뮤니티 기여 확장의 전체 목록은 [Community Extensions](https://github.github.io/spec-kit/community/extensions.html) 페이지를 참고하세요.

원본 카탈로그 데이터는 [`catalog.community.json`](catalog.community.json)을 참고하세요.


## 확장 추가하기

### 제출 절차

확장을 커뮤니티 카탈로그에 추가하려면:

1. [Extension Development Guide](EXTENSION-DEVELOPMENT-GUIDE.md)를 따라 확장을 **준비**합니다
2. 확장에 대한 **GitHub 릴리스를 생성**합니다
3. 필요한 모든 메타데이터를 포함해 [Extension Submission](https://github.com/github/spec-kit/issues/new?template=extension_submission.yml) 템플릿으로 **이슈를 등록**합니다
4. **검토를 기다립니다** — 관리자가 제출 내용을 검토하고 카탈로그를 업데이트한 뒤 이슈를 종료합니다

자세한 단계별 안내는 [Extension Publishing Guide](EXTENSION-PUBLISHING-GUIDE.md)를 참고하세요.

### 제출 체크리스트

제출 전에 다음을 확인하세요:

- ✅ 유효한 `extension.yml` 매니페스트
- ✅ 설치 및 사용 지침이 포함된 완전한 README
- ✅ LICENSE 파일 포함
- ✅ 시맨틱 버전(예: v1.0.0)으로 GitHub 릴리스 생성
- ✅ 실제 프로젝트에서 확장을 테스트함
- ✅ 문서화된 대로 모든 명령이 동작함

## 확장 설치하기
확장이 사용 가능해지면(카탈로그에 있든 직접 URL을 통해서든) 다음과 같이 설치합니다.

```bash
# 큐레이션된 카탈로그에서(이름으로)
specify extension search                  # 카탈로그에 무엇이 있는지 확인
specify extension add <extension-name>    # 이름으로 설치

# URL에서 직접(카탈로그를 우회)
specify extension add <extension-name> --from https://github.com/<org>/<repo>/archive/refs/tags/<version>.zip

# 설치된 확장 목록 보기
specify extension list
```

자세한 내용은 [Extension User Guide](EXTENSION-USER-GUIDE.md)를 참고하세요.
