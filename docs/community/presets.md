# 커뮤니티 프리셋

> [!NOTE]
> 커뮤니티 프리셋은 각 작성자가 독립적으로 만들고 유지 관리합니다. 관리자는 카탈로그 항목이 완전하고 형식이 올바른지만 확인하며, 프리셋 코드 자체를 **검토, 감사, 보증, 지원하지 않습니다**. 설치 전에 프리셋 소스 코드를 직접 검토하고 본인의 판단하에 사용하세요.

다음 커뮤니티 기여 프리셋은 도구를 변경하지 않고도 템플릿, 명령, 용어를 재정의하여 Spec Kit의 동작 방식을 커스터마이즈합니다. 프리셋은 [`catalog.community.json`](https://github.com/github/spec-kit/blob/main/presets/catalog.community.json)에서 확인할 수 있습니다:

| 프리셋 | 목적 | 제공 항목 | 필요 항목 | URL |
|--------|---------|----------|----------|-----|
| A11Y Governance | 접근성(WCAG 2.2 AA), 독일어/영어 이중 언어 제공, CEFR-B2 가독성, 포용적 콘텐츠 거버넌스, 교육적 인라인 코드 주석 검토, 감사 가능한 Spec Kit 실행 증거를 추가합니다 | 템플릿 10개, 명령 3개 | — | [spec-kit-preset-a11y-governance](https://github.com/hindermath/spec-kit-preset-a11y-governance) |
| Agent Parity Governance | 프로젝트에 선언된 AI 에이전트 지침 전반에 걸쳐 공유 가이드 일관성, 감사 가능한 Spec-Kit 실행 증거, 에이전트 중립적 모델 라우팅 지침을 추가하여 에이전트 가이드가 서로 어긋나지 않도록 합니다. | 템플릿 6개, 명령 3개 | — | [spec-kit-preset-agent-parity-governance](https://github.com/hindermath/spec-kit-preset-agent-parity-governance) |
| AIDE In-Place Migration | AIDE 확장 워크플로를 제자리(in-place) 기술 마이그레이션(X → Y 패턴)에 맞게 조정합니다 — 마이그레이션 목표, 검증 게이트, 지식 문서, 행동 동등성 기준을 추가합니다 | 템플릿 2개, 명령 8개 | AIDE 확장 | [spec-kit-presets](https://github.com/mnriem/spec-kit-presets) |
| Architecture Governance | 보안 소프트웨어 아키텍처, STRIDE+CAPEC 위협 모델링, arc42 보안 교차 관심사, S-ADR, 제로 트러스트 적용 가능성, OWASP SAMM 거버넌스, BSI C3A 클라우드 자율성, BSI C5 클라우드 컴플라이언스 보증, 감사 가능한 Spec Kit 실행 증거를 추가합니다 | 템플릿 13개, 명령 3개 | — | [spec-kit-preset-architecture-governance](https://github.com/hindermath/spec-kit-preset-architecture-governance) |
| Canon Core | 원래의 Spec Kit 워크플로를 Canon 확장과 함께 동작하도록 조정합니다 | 템플릿 2개, 명령 8개 | — | [spec-kit-canon](https://github.com/maximiliamus/spec-kit-canon) |
| Claude AskUserQuestion | Claude Code에서 `/speckit.clarify`와 `/speckit.checklist`를 마크다운 표 형식 프롬프트에서 네이티브 AskUserQuestion 선택기로 업그레이드하며, 모든 질문에 추천 옵션과 근거를 함께 제공합니다 | 명령 2개 | — | [spec-kit-preset-claude-ask-questions](https://github.com/0xrafasec/spec-kit-preset-claude-ask-questions) |
| Command Density | 스크립트, 핸드오프, 플레이스홀더, 훅 출력 블록, 규칙 구조를 유지하면서 아홉 개 핵심 Spec Kit 명령 프롬프트를 압축합니다 | 명령 9개 | — | [spec-kit-preset-command-density](https://github.com/Xopoko/spec-kit-preset-command-density) |
| Cross-Platform Governance | Spec Kit으로 관리되는 스크립팅 프로젝트를 위해 Bash + PowerShell 동등성, Unix man 페이지, 이중 언어 주석 기반 도움말, Verb-Noun Cmdlet 규율, 감사 가능한 Spec Kit 실행 증거를 추가합니다 | 템플릿 8개, 명령 3개 | — | [spec-kit-preset-cross-platform-governance](https://github.com/hindermath/spec-kit-preset-cross-platform-governance) |
| Explicit Task Dependencies | 병렬 스케줄링을 위해 명시적인 `(depends on T###)` 의존성 선언과 Execution Wave DAG를 tasks.md에 추가합니다 | 템플릿 1개, 명령 1개 | — | [spec-kit-preset-explicit-task-dependencies](https://github.com/Quratulain-bilal/spec-kit-preset-explicit-task-dependencies) |
| Fiction Book Writing | 스토리텔링을 위해 스펙 주도 개발 워크플로를 조정하여 12개 언어로(주석 포함) 책이나 오디오북을 만들 수 있게 합니다: 기능은 스토리 요소가 되고, spec은 스토리 개요가 되고, plan은 스토리 구조가 되고, task는 장면 단위 집필 작업이 됩니다. 단일 및 다중 시점(POV), 모든 주요 플롯 구조 프레임워크, 두 가지 문체 모드(작가 음성 샘플 또는 인간화된 AI 산문 원칙)를 지원합니다. 브레인스토밍, 인터뷰, 롤플레이 같은 대화형 요소와 통계, 표지 빌더, 삽화 빌더, 약력 명령 같은 부가 기능도 지원합니다. KDP, D2D 등을 위한 템플릿으로 내보낼 수 있습니다. | 템플릿 26개, 명령 34개, 스크립트 2개 | — | [speckit-preset-fiction-book-writing](https://github.com/adaumann/speckit-preset-fiction-book-writing) |
| Game Narrative Writing | 게임 내러티브 디자인과 인터랙티브 스토리텔링을 위한 프리셋입니다. 게임 내러티브를 위해 스펙 주도 개발 워크플로를 조정합니다: 기능은 스토리 메커닉이 되고, spec은 내러티브 개요가 되고, plan은 스토리 맵이 되고, task는 대사 및 장면 집필 작업이 됩니다. 분기형 내러티브, 플레이어 주체성 시스템, 상태 머신, 대화형 대사 트리를 지원합니다. | 템플릿 37개, 명령 34개, 스크립트 5개 | — | [speckit-preset-game-narrative-writing](https://github.com/adaumann/speckit-preset-game-narrative-writing) |
| iSAQB Architecture Governance | 아키텍처 목표, 뷰, 품질 시나리오, ADR, 리스크, 기술 부채에 대한 감사 가능한 Spec Kit 실행 증거를 포함하여 일반적인 iSAQB/CPSA-F 및 arc42 소프트웨어 아키텍처 거버넌스를 추가합니다. | 템플릿 13개, 명령 3개 | — | [spec-kit-preset-isaqb-architecture-governance](https://github.com/hindermath/spec-kit-preset-isaqb-architecture-governance) |
| Jira Issue Tracking | `speckit.taskstoissues`를 재정의하여 GitHub Issues 대신 Atlassian MCP 도구를 통해 Jira epic, story, task를 생성합니다 | 명령 1개 | — | [spec-kit-preset-jira](https://github.com/luno/spec-kit-preset-jira) |
| Model Driven Engineering | 모델 주도 엔지니어링 워크플로를 위해 간소화된 명령, 앱 저장소 지원, 크로스 spec 지원, capability 인식 프로젝트 메모리에 초점을 맞춥니다 | 템플릿 6개, 명령 11개 | MDE 확장 | [spec-kit-preset-mde](https://github.com/AI-MDE/spec-kit-preset-mde) |
| Multi-Repo Branching | plan 및 tasks 단계에서 여러 git 저장소(독립 저장소 및 서브모듈)에 걸쳐 기능 브랜치 생성을 조정합니다 | 명령 2개 | — | [spec-kit-preset-multi-repo-branching](https://github.com/sakitA/spec-kit-preset-multi-repo-branching) |
| Pirate Speak (Full) | 모든 Spec Kit 출력을 해적 말투로 변환합니다 — spec은 "Voyage Manifests"가 되고, plan은 "Battle Plans"가 되고, task는 "Crew Assignments"가 됩니다 | 템플릿 6개, 명령 9개 | — | [spec-kit-presets](https://github.com/mnriem/spec-kit-presets) |
| Screenwriting | 장편 영화, TV(파일럿, 에피소드, 미니시리즈), 무대극을 위한 각본 작성/시나리오 작성/튜토리얼용 스펙 주도 개발입니다. 슬러그 라인, 액션 라인, 막 구성, 비트 시트, 업계 표준 피치 문서 등 각본 작법에 맞게 Spec Kit 워크플로를 조정합니다. 3막 구조, Save the Cat, TV 파일럿, 네트워크 에피소드, 케이블/스트리밍 에피소드, 무대극 구조 프레임워크를 지원합니다. Fountain, FTX, PDF로 내보낼 수 있습니다 | 템플릿 26개, 명령 32개, 스크립트 1개 | — | [speckit-preset-screenwriting](https://github.com/adaumann/speckit-preset-screenwriting) |
| Security Governance | 메모리 안전 언어 선호, 언어별 보안 코딩 프로필, 감사 가능한 Spec-Kit 실행 증거, ASVS 검증, SBOM/AI-SBOM 공급망 투명성, CRA 인지, NIS2·CRA·EU AI Act·DORA에 대한 규제 적용 가능성 심사를 추가합니다 | 템플릿 14개, 명령 3개 | — | [spec-kit-preset-security-governance](https://github.com/hindermath/spec-kit-preset-security-governance) |
| SicarioSpec Core | 기본적으로 보안이 내장된(secure-by-default) 기준 Spec Kit 거버넌스 프로필입니다. | 템플릿 5개 | — | [sicario-spec](https://github.com/dfirs1car1o/sicario-spec) |
| Spec2Cloud | Azure 배포에 맞춘 스펙 주도 워크플로: spec → plan → tasks → implement → deploy | 템플릿 5개, 명령 8개 | — | [spec2cloud](https://github.com/Azure-Samples/Spec2Cloud) |
| Table of Contents Navigation | 생성된 spec.md, plan.md, tasks.md 문서에 탐색 가능한 목차를 추가합니다 | 템플릿 3개, 명령 3개 | — | [spec-kit-preset-toc-navigation](https://github.com/Quratulain-bilal/spec-kit-preset-toc-navigation) |
| VS Code Ask Questions | 일괄 대화형 질문을 위해 clarify 명령이 `vscode/askQuestions`를 사용하도록 개선합니다. | 명령 1개 | — | [spec-kit-presets](https://github.com/fdcastel/spec-kit-presets) |
| Workflow Preset | 행동 우선 명세, 설계 아티팩트, 에이전트 네이티브 핸드오프 오케스트레이션 — 요구 사항 단계 행동 초안, 정식 BDD/UIF/행동 계약, 선택적 설계 아티팩트, Core Agent·Vertical Planner Agent·Worker Agent 모드를 사용한 범위 지정 구현 핸드오프를 추가합니다 | 템플릿 22개, 명령 8개 | — | [spec-kit-workflow-preset](https://github.com/bigsmartben/spec-kit-workflow-preset) |

나만의 프리셋을 만들고 게시하려면 [프리셋 게시 가이드](https://github.com/github/spec-kit/blob/main/presets/PUBLISHING.md)를 참고하세요.
