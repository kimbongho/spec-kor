# Lean Workflow

Spec Kit 워크플로를 핵심만 남기고 최소화한 프리셋입니다 — 프롬프트만, 산출물만 남깁니다.

## 사용 시점

전체 템플릿의 격식 없이, 구조화된 specify → plan → tasks → implement 파이프라인을
원할 때 Lean을 사용하십시오. 각 명령어는 채워야 할 보일러플레이트 섹션 없이,
하나의 집중된 Markdown 파일을 생성합니다.

## 포함된 명령어

| 명령어 | 출력 | 설명 |
|---------|--------|-------------|
| `speckit.specify` | `spec.md` | 기능 설명으로부터 명세를 작성합니다 |
| `speckit.plan` | `plan.md` | 명세로부터 구현 계획을 작성합니다 |
| `speckit.tasks` | `tasks.md` | 명세와 계획으로부터 의존성 순서가 정해진 작업을 작성합니다 |
| `speckit.implement` | *(코드)* | 모든 작업을 순서대로 실행하고 진행 상황을 표시합니다 |
| `speckit.constitution` | `constitution.md` | 프로젝트 헌장을 생성하거나 갱신합니다 |

## 대체되는 항목

Lean은 다섯 개의 핵심 워크플로 명령어를, 각 산출물을 별도의 템플릿 파일 없이
직접 생성하는 독립형 프롬프트로 교체합니다. 그 결과 더 짧고 직접적인 워크플로가 됩니다.

## 설치

```bash
# Lean은 번들로 제공되는 프리셋이므로 별도 다운로드가 필요 없습니다
specify preset add lean
```

## 개발

```bash
# 로컬 디렉터리에서 테스트
specify preset add --dev ./presets/lean

# 명령어가 올바르게 해석되는지 확인
specify preset resolve speckit.specify

# 테스트가 끝나면 제거
specify preset remove lean
```

## 라이선스

MIT
