# Business Analyst bundle

Spec-Driven Development 흐름에서 작업하는 비즈니스 분석가를 위한 역할 번들입니다:
요구사항 도출, 추적성, 인수 기준을 다룹니다.

## 설치되는 항목

- **Extension** `agent-context` — 에이전트 컨텍스트 파일을 동기화된 상태로 유지합니다.
- **Preset** `requirements-elicitation` (priority 10, append) — 요구사항 도출 및
  분석 명령어 세트입니다.
- **Steps** `capture-requirements`, `trace-acceptance-criteria`.
- **Workflow** `requirements-to-spec` — 수집한 요구사항을 스펙으로 전환합니다.

이 번들은 **통합 도구에 종속되지 않습니다(integration-agnostic)**: 프로젝트에서 사용 중인
통합 도구를 그대로 상속받습니다.

## 사용법

```bash
specify bundle validate --path examples/bundles/business-analyst
specify bundle build --path examples/bundles/business-analyst --output dist/
```
