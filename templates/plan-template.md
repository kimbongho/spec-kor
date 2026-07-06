# 구현 계획: [FEATURE]

**브랜치**: `[###-feature-name]` | **날짜**: [DATE] | **명세**: [link]

**입력**: `/specs/[###-feature-name]/spec.md`의 기능 명세

**참고**: 이 템플릿은 `__SPECKIT_COMMAND_PLAN__` 명령에 의해 채워집니다. 실행 워크플로우는 `.specify/templates/plan-template.md`를 참조하세요.

## 요약

[기능 명세에서 추출: 주요 요구사항 + 리서치에서 도출한 기술적 접근 방식]

## 기술 컨텍스트

<!--
  조치 필요: 이 섹션의 내용을 프로젝트에 맞는 기술적 세부사항으로 교체하세요.
  여기 제시된 구조는 반복 작업을 안내하기 위한 참고용입니다.
-->

**언어/버전**: [예: Python 3.11, Swift 5.9, Rust 1.75 또는 NEEDS CLARIFICATION]

**주요 의존성**: [예: FastAPI, UIKit, LLVM 또는 NEEDS CLARIFICATION]

**저장소**: [해당하는 경우, 예: PostgreSQL, CoreData, files 또는 N/A]

**테스트**: [예: pytest, XCTest, cargo test 또는 NEEDS CLARIFICATION]

**대상 플랫폼**: [예: Linux 서버, iOS 15+, WASM 또는 NEEDS CLARIFICATION]

**프로젝트 유형**: [예: library/cli/web-service/mobile-app/compiler/desktop-app 또는 NEEDS CLARIFICATION]

**성능 목표**: [도메인별, 예: 1000 req/s, 10k lines/sec, 60 fps 또는 NEEDS CLARIFICATION]

**제약사항**: [도메인별, 예: <200ms p95, <100MB memory, offline-capable 또는 NEEDS CLARIFICATION]

**규모/범위**: [도메인별, 예: 10k users, 1M LOC, 50 screens 또는 NEEDS CLARIFICATION]

## 헌장 검토

*게이트: Phase 0 리서치 전에 통과해야 함. Phase 1 설계 후 재확인.*

[헌장 파일을 기반으로 결정된 게이트]

## 프로젝트 구조

### 문서 (이 기능)

```text
specs/[###-feature]/
├── plan.md              # 이 파일 (__SPECKIT_COMMAND_PLAN__ 명령 출력)
├── research.md          # Phase 0 출력 (__SPECKIT_COMMAND_PLAN__ 명령)
├── data-model.md        # Phase 1 출력 (__SPECKIT_COMMAND_PLAN__ 명령)
├── quickstart.md        # Phase 1 출력 (__SPECKIT_COMMAND_PLAN__ 명령)
├── contracts/           # Phase 1 출력 (__SPECKIT_COMMAND_PLAN__ 명령)
└── tasks.md             # Phase 2 출력 (__SPECKIT_COMMAND_TASKS__ 명령 - __SPECKIT_COMMAND_PLAN__에서는 생성되지 않음)
```

### 소스 코드 (저장소 루트)
<!--
  조치 필요: 아래의 자리표시자 트리를 이 기능의 실제 레이아웃으로 교체하세요.
  사용하지 않는 옵션은 삭제하고, 선택한 구조를 실제 경로(예: apps/admin,
  packages/something)로 확장하세요. 최종 계획에는 Option 라벨을 포함하면 안 됩니다.
-->

```text
# [사용하지 않으면 삭제] Option 1: 단일 프로젝트 (기본값)
src/
├── models/
├── services/
├── cli/
└── lib/

tests/
├── contract/
├── integration/
└── unit/

# [사용하지 않으면 삭제] Option 2: 웹 애플리케이션 ("frontend" + "backend"가 감지된 경우)
backend/
├── src/
│   ├── models/
│   ├── services/
│   └── api/
└── tests/

frontend/
├── src/
│   ├── components/
│   ├── pages/
│   └── services/
└── tests/

# [사용하지 않으면 삭제] Option 3: 모바일 + API ("iOS/Android"가 감지된 경우)
api/
└── [위의 backend와 동일]

ios/ or android/
└── [플랫폼별 구조: 기능 모듈, UI 흐름, 플랫폼 테스트]
```

**구조 결정**: [선택한 구조를 문서화하고 위에서 정리한 실제
디렉터리를 참조하세요]

## 복잡성 추적

> **헌장 검토에서 정당화가 필요한 위반 사항이 있는 경우에만 작성**

| 위반 사항 | 필요한 이유 | 더 단순한 대안을 거부한 이유 |
|-----------|------------|-------------------------------------|
| [예: 4번째 프로젝트] | [현재 필요성] | [3개 프로젝트로 충분하지 않은 이유] |
| [예: Repository 패턴] | [구체적인 문제] | [DB 직접 접근으로 충분하지 않은 이유] |
