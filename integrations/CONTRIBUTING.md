# 통합(Integration) 카탈로그 기여 가이드

이 가이드는 **내장(built-in)** 및 **커뮤니티(community)** 카탈로그 양쪽에 통합을 추가하는 방법을 다룹니다.

## 내장 통합 추가하기

내장 통합은 Spec Kit 코어 팀이 유지관리하며 CLI와 함께 제공됩니다.

### 체크리스트

1. `src/specify_cli/integrations/<package_dir>/` 아래에 **통합 서브패키지 생성**
   — `<package_dir>`은 통합 키에 하이픈이 없을 경우 그대로 사용하고(예: `gemini`), 하이픈이 있을 경우 밑줄로 치환합니다(예: 키 `cursor-agent` → 디렉터리 `cursor_agent/`, 키 `kiro-cli` → 디렉터리 `kiro_cli/`). Python 패키지 이름에는 하이픈을 사용할 수 없기 때문입니다.
2. `MarkdownIntegration`, `TomlIntegration`, 또는 `SkillsIntegration`을 확장하는 **통합 클래스 구현**
3. `src/specify_cli/integrations/__init__.py`에 **통합 등록**
4. `tests/integrations/test_integration_<package_dir>.py` 아래에 **테스트 추가**
5. `integrations/catalog.json`에 **카탈로그 항목 추가**
6. `AGENTS.md` 및 `README.md`에서 **문서 업데이트**

### 카탈로그 항목 형식

`integrations/catalog.json`의 최상위 `integrations` 키 아래에 통합을 추가하십시오.

```json
{
  "schema_version": "1.0",
  "integrations": {
    "my-agent": {
      "id": "my-agent",
      "name": "My Agent",
      "version": "1.0.0",
      "description": "Integration for My Agent",
      "author": "spec-kit-core",
      "repository": "https://github.com/github/spec-kit",
      "tags": ["cli"]
    }
  }
}
```

## 커뮤니티 통합 추가하기

커뮤니티 통합은 외부 개발자가 기여하며, 검색을 위해 `integrations/catalog.community.json`에 나열됩니다.

### 사전 준비 사항

1. **동작하는 통합** — `specify integration install`로 테스트됨
2. **공개 저장소** — GitHub 또는 유사한 곳에 호스팅됨
3. **`integration.yml` 디스크립터** — 유효한 디스크립터 파일 (아래 참고)
4. **문서** — 사용 방법을 담은 README
5. **라이선스** — 오픈소스 라이선스 파일

### `integration.yml` 디스크립터

모든 커뮤니티 통합은 반드시 `integration.yml`을 포함해야 합니다.

```yaml
schema_version: "1.0"
integration:
  id: "my-agent"
  name: "My Agent"
  version: "1.0.0"
  description: "Integration for My Agent"
  author: "your-name"
  repository: "https://github.com/your-name/speckit-my-agent"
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
  scripts:
    - update-context.sh
```

### 디스크립터 검증 규칙

| 필드 | 규칙 |
|-------|------|
| `schema_version` | 반드시 `"1.0"`이어야 함 |
| `integration.id` | 소문자 영숫자 + 하이픈 (`^[a-z0-9-]+$`) |
| `integration.version` | 유효한 PEP 440 버전 (`packaging.version.Version()`으로 파싱됨) |
| `requires.speckit_version` | 필수 필드; `>=0.6.0`과 같은 버전 제약을 명시 (현재 검증은 존재 여부만 확인) |
| `provides` | 최소 하나의 커맨드 또는 스크립트를 포함해야 함 |
| `provides.commands[].name` | 문자열 식별자 |
| `provides.commands[].file` | 템플릿 파일에 대한 상대 경로 |

### 커뮤니티 카탈로그에 제출하기

1. [spec-kit 저장소](https://github.com/github/spec-kit) **포크**
2. `integrations/catalog.community.json`의 `integrations` 키 아래에 **항목 추가**:

```json
{
  "schema_version": "1.0",
  "integrations": {
    "my-agent": {
      "id": "my-agent",
      "name": "My Agent",
      "version": "1.0.0",
      "description": "Integration for My Agent",
      "author": "your-name",
      "repository": "https://github.com/your-name/speckit-my-agent",
      "tags": ["cli"]
    }
  }
}
```

3. 다음 내용을 담아 **풀 리퀘스트 열기**:
   - 카탈로그 항목
   - 통합 저장소 링크
   - `integration.yml`이 유효함을 확인

### 버전 업데이트

카탈로그에서 통합 버전을 업데이트하려면:

1. 통합의 새 버전 릴리스
2. `catalog.community.json`의 `version` 필드를 업데이트하는 PR 열기
3. 하위 호환성을 보장하거나 호환성이 깨지는 변경 사항을 문서화

## 업그레이드 워크플로우

`specify integration upgrade` 커맨드는 diff 기반 업그레이드를 지원합니다.

1. **해시 비교** — 매니페스트는 설치된 모든 파일의 SHA-256 해시를 기록합니다
2. **수정된 파일 감지** — 설치 이후 변경된 파일이 표시됩니다
3. **안전한 기본 동작** — 설치 이후 수정된 파일이 있으면 업그레이드가 차단됩니다
4. **강제 재설치** — `--force`를 전달하면 수정된 파일을 최신 버전으로 덮어씁니다

```bash
# 현재 통합 업그레이드 (파일이 수정된 경우 차단됨)
specify integration upgrade

# 강제 업그레이드 (수정된 파일을 덮어씀)
specify integration upgrade --force
```
