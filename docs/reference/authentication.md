# 인증

Specify CLI는 카탈로그 소스, 확장 다운로드, 릴리스 확인에 대한 HTTP 요청에
**옵트인(opt-in) 인증**을 사용합니다. 명시적으로 구성하지 않는 한 자격
증명은 전송되지 않습니다.

## 구성

인증을 활성화하려면 `~/.specify/auth.json`을 생성하십시오.

```json
{
  "providers": [
    {
      "hosts": ["github.com", "api.github.com", "raw.githubusercontent.com", "codeload.github.com"],
      "provider": "github",
      "auth": "bearer",
      "token_env": "GH_TOKEN"
    }
  ]
}
```

> **보안:** 파일을 소유자만 접근 가능하도록 제한하십시오.
> ```bash
> chmod 600 ~/.specify/auth.json
> ```

이 파일이 없으면 모든 HTTP 요청은 인증되지 않은 상태로 전송됩니다.

## 필드

`providers` 배열의 각 항목은 다음 필드를 가집니다.

| 필드 | 필수 | 설명 |
|---|---|---|
| `hosts` | 예 | 이 항목이 적용되는 호스트명 배열입니다. 정확한 호스트명, 또는 서브도메인 전용 선행 `*.` 와일드카드(예: `*.visualstudio.com`)를 지원합니다. `*.visualstudio.com`은 `foo.visualstudio.com`과 일치하지만 `visualstudio.com`과는 일치하지 않습니다. `*github.com`이나 `gith?b.com` 같은 다른 glob 패턴은 지원되지 않습니다. |
| `provider` | 예 | 내장 provider 키: `github` 또는 `azure-devops`. |
| `auth` | 예 | 인증 스킴(아래 참고). |
| `token` | 아니오 | 토큰 값(인라인). 가능하면 `token_env`를 대신 사용하십시오. |
| `token_env` | 아니오 | 토큰을 읽어올 환경 변수 이름. |

`azure-ad` 인증의 경우, 다음 필드가 추가로 필요합니다.

| 필드 | 필수 | 설명 |
|---|---|---|
| `tenant_id` | 예 | Azure AD 테넌트 ID. |
| `client_id` | 예 | 서비스 프린시펄 클라이언트 ID. |
| `client_secret_env` | 예 | 클라이언트 시크릿을 담고 있는 환경 변수. |

`bearer`와 `basic-pat` 스킴에는 `token` 또는 `token_env` 중 하나가
설정되어야 합니다.

## Provider와 인증 스킴

### GitHub (`github`)

| 스킴 | 헤더 | 용도 |
|---|---|---|
| `bearer` | `Authorization: Bearer <token>` | PAT, 세분화된(fine-grained) PAT, OAuth 토큰, GitHub App 토큰 |

**예시 — 환경 변수를 통한 PAT:**

```json
{
  "hosts": ["github.com", "api.github.com", "raw.githubusercontent.com", "codeload.github.com"],
  "provider": "github",
  "auth": "bearer",
  "token_env": "GH_TOKEN"
}
```

### GitHub Enterprise Server (GHES)

GitHub Enterprise Server 인스턴스에 호스팅된 프라이빗 카탈로그나 확장을
사용하려면, 여러분의 GHES 호스트를 나열하는 `github` 항목을 추가하십시오.
동일한 항목이 카탈로그 JSON 가져오기 **및** 프라이빗 릴리스 에셋 다운로드
모두를 인증합니다. Specify는 나열된 호스트를 GitHub Enterprise로 인식하고
GHES REST API(`/api/v3`)를 통해 릴리스 다운로드를 해석합니다.

```json
{
  "providers": [
    {
      "hosts": ["ghes.example.com", "raw.ghes.example.com", "codeload.ghes.example.com"],
      "provider": "github",
      "auth": "bearer",
      "token_env": "GH_ENTERPRISE_TOKEN"
    }
  ]
}
```

**단독(bare)** 웹 호스트(예: `ghes.example.com`)를 나열하십시오. 릴리스
다운로드 URL은 그곳에 있습니다. 인스턴스가 서브도메인 격리를 사용한다면,
카탈로그/확장 URL이 사용하는 `raw.` 및 `codeload.` 서브도메인도 함께
나열하십시오. `*.ghes.example.com` 와일드카드는 서브도메인과는 일치하지만
단독 호스트와는 **일치하지 않으므로**, 항상 단독 호스트를 명시적으로
포함하십시오.

### Azure DevOps (`azure-devops`)

| 스킴 | 헤더 | 용도 |
|---|---|---|
| `basic-pat` | `Authorization: Basic base64(:<PAT>)` | Personal Access Token |
| `bearer` | `Authorization: Bearer <token>` | 미리 발급받은 OAuth / Azure AD 토큰 |
| `azure-cli` | `Authorization: Bearer <token>` | `az account get-access-token`으로 발급받은 토큰 |
| `azure-ad` | `Authorization: Bearer <token>` | OAuth2 클라이언트 자격 증명 플로우로 발급받은 토큰 |

**예시 — 환경 변수를 통한 PAT:**

```json
{
  "hosts": ["dev.azure.com"],
  "provider": "azure-devops",
  "auth": "basic-pat",
  "token_env": "AZURE_DEVOPS_PAT"
}
```

**예시 — Azure CLI (대화형 로그인):**

```json
{
  "hosts": ["dev.azure.com"],
  "provider": "azure-devops",
  "auth": "azure-cli"
}
```

사전에 `az login`이 실행되어 있어야 합니다.

**예시 — Azure AD 서비스 프린시펄 (CI/자동화):**

```json
{
  "hosts": ["dev.azure.com"],
  "provider": "azure-devops",
  "auth": "azure-ad",
  "tenant_id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "client_id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "client_secret_env": "AZURE_CLIENT_SECRET"
}
```

## 여러 항목

서로 다른 호스트나 조직에 대해 여러 항목을 구성할 수 있습니다.

```json
{
  "providers": [
    {
      "hosts": ["github.com", "api.github.com", "raw.githubusercontent.com", "codeload.github.com"],
      "provider": "github",
      "auth": "bearer",
      "token_env": "GH_TOKEN"
    },
    {
      "hosts": ["dev.azure.com"],
      "provider": "azure-devops",
      "auth": "basic-pat",
      "token_env": "AZURE_DEVOPS_PAT"
    }
  ]
}
```

## 동작 방식

1. 각 외부 HTTP 요청마다, URL의 호스트명이 `auth.json`의 `hosts` 패턴과
   대조됩니다.
2. 일치하는 항목이 발견되면, 해당 provider가 토큰을 해석하고 적절한
   `Authorization` 헤더를 첨부합니다.
3. 요청이 401 또는 403을 받으면, 다음으로 일치하는 항목이 시도됩니다.
4. 일치하는 모든 항목이 소진되면, 최종 대체 수단으로 인증되지 않은 요청이
   시도됩니다.
5. 리다이렉트 시, 리다이렉트 대상이 항목에 선언된 호스트를 벗어나면
   `Authorization` 헤더가 제거되어 CDN이나 서드파티 서비스로의 자격 증명
   유출을 방지합니다.

## 템플릿

GitHub가 미리 구성된 참조용 `auth.json`:

```json
{
  "providers": [
    {
      "hosts": [
        "github.com",
        "api.github.com",
        "raw.githubusercontent.com",
        "codeload.github.com"
      ],
      "provider": "github",
      "auth": "bearer",
      "token_env": "GH_TOKEN"
    }
  ]
}
```

사용 방법:

```bash
mkdir -p ~/.specify
# Copy the JSON above into ~/.specify/auth.json
chmod 600 ~/.specify/auth.json
```
