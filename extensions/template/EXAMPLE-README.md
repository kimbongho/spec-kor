# 예시: 확장 프로그램 README

이 문서는 커스터마이징 후 확장 프로그램의 README가 어떤 모습이어야 하는지를 보여주는 예시입니다.
**이 파일을 삭제하고 README.md를 이와 유사한 내용으로 대체하십시오.**

---

# My Extension

<!-- CUSTOMIZE: Replace with your extension description -->

확장 프로그램이 무엇을 하는지, 그리고 왜 유용한지에 대한 간단한 설명.

## 기능

<!-- CUSTOMIZE: List key features -->

- 기능 1: 설명
- 기능 2: 설명
- 기능 3: 설명

## 설치

```bash
# 카탈로그에서 설치
specify extension add my-extension

# 또는 로컬 개발 디렉터리에서 설치
specify extension add --dev /path/to/my-extension
```

## 설정

1. 설정 파일 생성:

   ```bash
   cp .specify/extensions/my-extension/config-template.yml \
      .specify/extensions/my-extension/my-extension-config.yml
   ```

2. 설정 편집:

   ```bash
   vim .specify/extensions/my-extension/my-extension-config.yml
   ```

3. 필수 값 설정:
   <!-- CUSTOMIZE: List required configuration -->
   ```yaml
   connection:
     url: "https://api.example.com"
     api_key: "your-api-key"

   project:
     id: "your-project-id"
   ```

## 사용법

<!-- CUSTOMIZE: Add usage examples -->

### 커맨드: example

이 커맨드가 수행하는 작업에 대한 설명.

```bash
# Claude Code 안에서
> /speckit.my-extension.example
```

**사전 요구사항**:

- 사전 요구사항 1
- 사전 요구사항 2

**출력**:

- 이 커맨드가 생성하는 결과물
- 결과가 저장되는 위치

## 설정 참고

<!-- CUSTOMIZE: Document all configuration options -->

### 연결 설정

| 설정 | 타입 | 필수 여부 | 설명 |
|---------|------|----------|-------------|
| `connection.url` | string | 예 | API 엔드포인트 URL |
| `connection.api_key` | string | 예 | API 인증 키 |

### 프로젝트 설정

| 설정 | 타입 | 필수 여부 | 설명 |
|---------|------|----------|-------------|
| `project.id` | string | 예 | 프로젝트 식별자 |
| `project.workspace` | string | 아니오 | 워크스페이스 또는 조직 |

## 환경 변수

환경 변수를 사용해 설정을 재정의할 수 있습니다.

```bash
# 연결 설정 재정의
export SPECKIT_MY_EXTENSION_CONNECTION_URL="https://custom-api.com"
export SPECKIT_MY_EXTENSION_CONNECTION_API_KEY="custom-key"
```

## 예시

<!-- CUSTOMIZE: Add real-world examples -->

### 예시 1: 기본 워크플로우

```bash
# 1단계: 명세 생성
> /speckit.spec

# 2단계: 작업 생성
> /speckit.tasks

# 3단계: 확장 프로그램 사용
> /speckit.my-extension.example
```

## 문제 해결

<!-- CUSTOMIZE: Add common issues -->

### 문제: 설정을 찾을 수 없음

**해결 방법**: 템플릿에서 설정 파일 생성 (설정 섹션 참고)

### 문제: 커맨드를 사용할 수 없음

**해결 방법**:

1. 확장 프로그램이 설치되어 있는지 확인: `specify extension list`
2. AI 에이전트 재시작
3. 확장 프로그램 재설치

## 라이선스

MIT 라이선스 - LICENSE 파일 참고

## 지원

- **이슈**: <https://github.com/your-org/spec-kit-my-extension/issues>
- **Spec Kit 문서**: <https://github.com/statsperform/spec-kit>

## 변경 이력

버전 이력은 [CHANGELOG.md](CHANGELOG.md)를 참고하십시오.

---

*확장 프로그램 버전: 1.0.0*
*Spec Kit: >=0.1.0*
