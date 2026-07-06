# Spec Kit Integration Catalog

통합 카탈로그를 통해 Spec Kit용 AI 에이전트 통합을 발견, 버전 관리, 배포할 수 있습니다.

## 카탈로그 파일

### 내장 카탈로그 (`catalog.json`)

Spec Kit과 함께 제공되는 통합을 포함합니다. 이는 핵심 팀이 유지 관리하며 항상 설치할 수 있습니다.

### 커뮤니티 카탈로그 (`catalog.community.json`)

커뮤니티가 기여한 통합입니다. 발견을 위한 목록일 뿐이며, 사용자는 소스 저장소에서 직접 설치합니다.

## 카탈로그 구성

카탈로그 스택은 다음 순서로 해석됩니다(먼저 일치하는 것이 우선합니다).

1. **환경 변수** — `SPECKIT_INTEGRATION_CATALOG_URL`이 단일 URL로 모든 카탈로그를 재정의합니다
2. **프로젝트 설정** — 프로젝트 루트의 `.specify/integration-catalogs.yml`
3. **사용자 설정** — 사용자 홈 디렉터리의 `~/.specify/integration-catalogs.yml`
4. **내장 기본값** — `catalog.json` + `catalog.community.json`

`integration-catalogs.yml` 예시:

```yaml
catalogs:
  - url: "https://example.com/my-catalog.json"
    name: "my-catalog"
    priority: 1
    install_allowed: true
```

## CLI 명령

```bash
# 내장 통합 목록 보기(기본값)
specify integration list

# 전체 카탈로그 둘러보기(내장 + 커뮤니티)
specify integration list --catalog

# 통합 설치
specify integration install copilot

# 현재 통합 업그레이드(diff 인식)
specify integration upgrade

# 강제 업그레이드(수정된 파일을 덮어씀)
specify integration upgrade --force
```

## 통합 디스크립터 (`integration.yml`)

각 통합은 메타데이터, 요구 사항, 제공하는 명령/스크립트를 문서화하는 `integration.yml` 디스크립터를 포함할 수 있습니다.

```yaml
schema_version: "1.0"
integration:
  id: "my-agent"
  name: "My Agent"
  version: "1.0.0"
  description: "Integration for My Agent"
  author: "my-org"
  repository: "https://github.com/my-org/speckit-my-agent"
  license: "MIT"
requires:
  speckit_version: ">=0.6.0"
  tools:
    - name: "my-agent"
      version: ">=1.0.0"
      required: true
provides:
  commands:
    - name: "speckit.specify"
      file: "templates/speckit.specify.md"
    - name: "speckit.plan"
      file: "templates/speckit.plan.md"
  scripts:
    - update-context.sh
    - update-context.ps1
```

## 카탈로그 스키마

두 카탈로그 파일 모두 동일한 JSON 스키마를 따릅니다.

```json
{
  "schema_version": "1.0",
  "updated_at": "2026-04-08T00:00:00Z",
  "catalog_url": "https://...",
  "integrations": {
    "my-agent": {
      "id": "my-agent",
      "name": "My Agent",
      "version": "1.0.0",
      "description": "Integration for My Agent",
      "author": "my-org",
      "repository": "https://github.com/my-org/speckit-my-agent",
      "tags": ["cli"]
    }
  }
}
```

### 필수 필드

| 필드 | 타입 | 설명 |
|-------|------|-------------|
| `schema_version` | string | `"1.0"`이어야 합니다 |
| `updated_at` | string | ISO 8601 타임스탬프 |
| `integrations` | object | 통합 ID → 메타데이터 맵 |

### 통합 항목 필드

| 필드 | 타입 | 필수 여부 | 설명 |
|-------|------|----------|-------------|
| `id` | string | Yes | 고유 ID(소문자 영숫자 + 하이픈) |
| `name` | string | Yes | 사람이 읽을 수 있는 표시 이름 |
| `version` | string | Yes | PEP 440 버전(예: `1.0.0`, `1.0.0a1`) |
| `description` | string | Yes | 한 줄 설명 |
| `author` | string | No | 작성자 이름 또는 조직 |
| `repository` | string | No | 소스 저장소 URL |
| `tags` | array | No | 검색 가능한 태그(예: `["cli", "ide"]`) |

## 기여하기

커뮤니티 카탈로그에 통합을 추가하는 방법은 [CONTRIBUTING.md](CONTRIBUTING.md)를 참고하세요.
