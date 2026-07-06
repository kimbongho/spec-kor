# Security Researcher bundle

Spec-Driven Development을 실천하는 보안 연구자를 위한 역할 번들입니다:
위협 모델링, 보안 검토, 컴플라이언스를 다룹니다.

## 설치되는 항목

- **Extension** `agent-context` — 에이전트 컨텍스트 파일을 동기화된 상태로 유지합니다.
- **Preset** `security-compliance` (priority 5, append) — 보안 및
  컴플라이언스 명령어 세트입니다. 프리셋은 priority 오름차순으로 적용되므로, 이
  낮은 숫자(5)는 스택 내에서 더 높은 숫자의 프리셋보다 앞에 위치합니다.
- **Steps** `threat-model`, `security-review`.
- **Workflow** `secure-sdd` — 보안 우선(security-first) SDD 워크플로입니다.

이 번들은 **통합 도구에 종속되지 않습니다(integration-agnostic)**: 프로젝트에서 사용 중인
통합 도구를 그대로 상속받습니다.

## 사용법

```bash
specify bundle validate --path examples/bundles/security-researcher
specify bundle build --path examples/bundles/security-researcher --output dist/
```
