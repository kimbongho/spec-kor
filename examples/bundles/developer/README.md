# Developer bundle

Spec-Driven Development을 실천하는 개발자를 위한 역할 번들입니다:
구현 계획 수립, 작업 분해, 코드 리뷰를 다룹니다.

## 설치되는 항목

- **Extension** `agent-context` — 에이전트 컨텍스트 파일을 동기화된 상태로 유지합니다.
- **Preset** `implementation-planning` (priority 10, append) — 구현 계획
  명령어 세트입니다.
- **Steps** `plan-implementation`, `break-down-tasks`.
- **Workflow** `spec-to-implementation` — 스펙을 코드까지 이끌어 갑니다.

이 번들은 **통합 도구에 종속되지 않습니다(integration-agnostic)**: 프로젝트에서 사용 중인
통합 도구를 그대로 상속받습니다.

## 사용법

```bash
specify bundle validate --path examples/bundles/developer
specify bundle build --path examples/bundles/developer --output dist/
```
