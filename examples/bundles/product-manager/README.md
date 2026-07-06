# Product Manager bundle

Spec-Driven Development을 주도하는 프로덕트 매니저를 위해 Spec Kit 프로젝트를
준비하는 역할 번들입니다: 디스커버리, 명세 작성, 로드맵 계획을 다룹니다.

## 설치되는 항목

- **Extension** `agent-context` — 에이전트 컨텍스트 파일을 동기화된 상태로 유지합니다.
- **Preset** `product-discovery` (priority 10, append) — 디스커버리 중심의
  명령어 세트입니다.
- **Steps** `draft-spec`, `review-spec` — 명세 작성 단계입니다.
- **Workflow** `spec-to-roadmap` — 승인된 스펙을 로드맵으로 전환합니다.

이 번들은 **통합 도구에 종속되지 않습니다(integration-agnostic)**: 프로젝트에서 이미
사용 중인 통합 도구(예: `copilot`, `claude`)를 그대로 상속받습니다.

## 사용법

```bash
specify bundle validate --path examples/bundles/product-manager
specify bundle build --path examples/bundles/product-manager --output dist/
```
