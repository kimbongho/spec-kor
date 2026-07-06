# 버그 트리아지 워크플로 확장

Spec Kit을 위한 3단계 버그 트리아지 워크플로: 평가, 수정, 검증. 각 버그는 `.specify/bugs/<slug>/` 아래의 자체 디렉터리에 있으며, 단계별로 하나의 Markdown 보고서가 존재합니다.

## 개요

이 확장은 어떤 AI 코딩 에이전트든 수행할 수 있는, 견해가 뚜렷하고 반복 가능한 버그 워크플로를 제공합니다.

1. **평가(Assess)** — 버그 보고서(붙여넣은 텍스트 또는 URL)를 읽고, 실제 버그인지 판단하고, 의심되는 코드 경로를 찾은 뒤 해결 방안을 제안합니다.
2. **수정(Fix)** — 제안된 해결 방안을 적용하고 정확히 무엇이 변경되었는지 기록합니다.
3. **테스트(Test)** — 재현 절차와 추가된 테스트를 다시 실행한 뒤 검증 결과를 기록합니다.

세 단계는 버그별 단일 디렉터리에 있는 세 개의 Markdown 파일을 통해 소통합니다.

```
.specify/bugs/<slug>/
├── assessment.md   # speckit.bug.assess가 작성
├── fix.md          # speckit.bug.fix가 작성
└── test.md         # speckit.bug.test가 작성
```

## 명령

| 명령 | 설명 | 출력 |
|---------|-------------|--------|
| `speckit.bug.assess` | 코드베이스를 기준으로 버그 보고서(붙여넣은 텍스트 또는 URL)를 트리아지합니다. | `.specify/bugs/<slug>/assessment.md` |
| `speckit.bug.fix` | 평가 결과의 해결 방안을 적용합니다. | `.specify/bugs/<slug>/fix.md` |
| `speckit.bug.test` | 수정 사항을 검증하고 검증 보고서를 기록합니다. | `.specify/bugs/<slug>/test.md` |

## Slug 규칙

*slug*는 `.specify/bugs/` 아래에 있는 버그별 디렉터리 이름입니다. 세 명령이 공유하는 유일한 핸들입니다.

- **사용자 제공**: 사용자가 원하는 어떤 형태든 가능하며, 소문자 kebab-case로 정규화됩니다(예: `login-timeout`, `cve-2026-001`, `oauth-redirect-500`). slug는 정규화된 후 있는 그대로 유지되며, 타임스탬프나 번호가 자동으로 추가되지 않습니다.
- **요청 시**: 대화형 사용에서는 slug가 제공되지 않으면 `speckit.bug.assess`가 slug를 물어보며, 버그 요약에서 도출된 kebab-case 기본값을 제안합니다.
- **자동화**: 답변할 사람이 없을 경우 에이전트가 직접 slug를 생성합니다. 생성된 slug는 반드시 고유한 디렉터리를 만들어야 하며, `.specify/bugs/<slug>/`가 이미 존재하면 에이전트는 필요한 최소한의 구분 접미사(`-2`, `-3`, …)나 짧은 날짜(`-20260605`)를 추가합니다. 기존 버그 디렉터리는 절대 덮어쓰지 않습니다.

## 설치

```bash
# 번들된 bug 확장 설치(네트워크 불필요)
specify extension add bug
```

## 비활성화

```bash
# bug 확장 비활성화
specify extension disable bug

# 다시 활성화
specify extension enable bug
```

## 일반적인 흐름

```bash
# 1. 붙여넣은 스택 트레이스로부터 버그 트리아지
/speckit.bug.assess "TypeError: cannot read properties of undefined (reading 'token') at /auth/callback"

# 2. GitHub 이슈 URL로부터 버그 트리아지
/speckit.bug.assess https://github.com/example/repo/issues/1234 slug=callback-token

# 3. 제안된 수정 적용
/speckit.bug.fix slug=callback-token

# 4. 수정 검증
/speckit.bug.test slug=callback-token
```

## 가드레일

- `speckit.bug.assess`와 `speckit.bug.test`는 **소스 코드를 절대 수정하지 않습니다**. 저장소를 읽기만 하며 `.specify/bugs/<slug>/` 내부에만 씁니다.
- `speckit.bug.fix`는 소스 코드를 수정하는 유일한 명령이며, 새로운 근거로 인해 범위 확장이 필요한 경우(이 경우 `fix.md`의 **Deviations from Assessment**에 기록됨)를 제외하고는 평가에 나열된 파일 내에서만 작업합니다.
- 어떤 명령도 명시적 확인 없이 기존 보고서 파일을 덮어쓰지 않습니다. 자동화 모드에서는 이를 거부하고 대신 새로운 고유 slug를 선택합니다.
- 판정과 검증 결과는 절대 과장되지 않습니다. 실제로 수행되지 않은 재현은 `verified`가 아니라 `partial` 또는 `not-run`으로 보고됩니다.

## 훅

이 확장은 어떤 훅도 등록하지 않습니다. 세 명령은 항상 사용자가 명시적으로 호출합니다.
