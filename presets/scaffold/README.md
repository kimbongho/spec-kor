# My Preset

Spec Kit을 위한 커스텀 프리셋입니다. 이 디렉터리를 복사하고 커스터마이즈하여 나만의
프리셋을 만드십시오.

## 포함된 템플릿

| 템플릿 | 유형 | 설명 |
|----------|------|-------------|
| `spec-template` | template | 커스텀 기능 명세 템플릿 (코어 및 확장을 오버라이드) |
| `myext-template` | template | myext 확장의 보고서 템플릿에 대한 오버라이드 |
| `speckit.specify` | command | 커스텀 명세 명령어 (코어를 오버라이드) |
| `speckit.myext.myextcmd` | command | myext 확장의 myextcmd 명령어에 대한 오버라이드 |

## 개발

1. 이 디렉터리를 복사합니다: `cp -r presets/scaffold my-preset`
2. `preset.yml`을 편집합니다 — 프리셋의 ID, 이름, 설명, 템플릿을 설정합니다
3. `templates/`에 템플릿을 추가하거나 수정합니다
4. 로컬에서 테스트합니다: `specify preset add --dev ./my-preset`
5. 해석 결과를 확인합니다: `specify preset resolve spec-template`
6. 테스트가 끝나면 제거합니다: `specify preset remove my-preset`

## 매니페스트 참조 (`preset.yml`)

필수 필드:
- `schema_version` — 항상 `"1.0"`
- `preset.id` — 하이픈이 포함된 소문자 영숫자
- `preset.name` — 사람이 읽을 수 있는 이름
- `preset.version` — 시맨틱 버전 (예: `1.0.0`)
- `preset.description` — 간단한 설명
- `requires.speckit_version` — 버전 제약 조건 (예: `>=0.1.0`)
- `provides.templates` — `type`, `name`, `file`을 가진 템플릿 목록

## 템플릿 유형

- **template** — 문서 스캐폴드 (spec-template.md, plan-template.md, tasks-template.md 등)
- **command** — AI 에이전트 워크플로 프롬프트 (예: speckit.specify, speckit.plan)
- **script** — 커스텀 스크립트 (향후 사용을 위해 예약됨)

## 게시

카탈로그에 제출하는 방법에 대한 자세한 내용은 [Preset Publishing Guide](../PUBLISHING.md)를
참고하십시오.

## 라이선스

MIT
