# 커뮤니티 확장

> [!NOTE]
> 커뮤니티 확장은 각 작성자가 독립적으로 만들고 유지 관리합니다. 관리자는 카탈로그 항목이 완전하고 형식이 올바른지만 확인하며, 확장 코드 자체를 **검토, 감사, 보증, 지원하지 않습니다**. Community Extensions 웹사이트 또한 제3자 리소스입니다. 설치 전에 확장 소스 코드를 직접 검토하고 본인의 판단하에 사용하세요.

🔍 **[Community Extensions 웹사이트](https://speckit-community.github.io/extensions/)에서 커뮤니티 확장을 둘러보고 검색해 보세요.**

다음 커뮤니티 기여 확장은 [`catalog.community.json`](https://github.com/github/spec-kit/blob/main/extensions/catalog.community.json)에서 확인할 수 있습니다:

**카테고리** (일반적인 값이지만, 어떤 문자열도 허용됩니다):

- `docs` — spec 아티팩트를 읽고, 검증하거나 생성함
- `code` — 소스 코드를 검토, 검증 또는 수정함
- `process` — 단계 간 워크플로를 오케스트레이션함
- `integration` — 외부 플랫폼과 동기화함
- `visibility` — 프로젝트 상태나 진행 상황을 보고함

**Effect** (정식 `extension.yml`/카탈로그 값):

- `read-only` — 파일을 수정하지 않고 보고서만 생성함(표에서는 `Read-only`로 표시)
- `read-write` — 파일을 수정하거나 아티팩트를 생성하거나 spec을 업데이트함(표에서는 `Read+Write`로 표시)

> [!TIP]
> 확장 작성자는 `extension.yml`의 `extension:` 블록에 `category`와 `effect`를 선언할 수 있습니다. 이 필드는 도구와 CLI(`specify extension info`)를 위해 `catalog.community.json`에도 제공됩니다.

| 확장 | 목적 | 카테고리 | Effect | URL |
|-----------|---------|----------|--------|-----|
| Agent Assign | 목표 지향적 실행을 위해 spec-kit 작업에 전문화된 Claude Code 에이전트를 할당함 | `process` | Read+Write | [spec-kit-agent-assign](https://github.com/xymelon/spec-kit-agent-assign) |
| Agent Governance | Spec Kit 메타데이터로부터 에이전트 플랫폼 저장소의 거버넌스 파일을 생성함 | `process` | Read+Write | [spec-kit-agent-governance](https://github.com/bigsmartben/spec-kit-agent-governance) |
| AI-Driven Engineering (AIDE) | 비전부터 구현까지, AI 어시스턴트로 새 프로젝트를 처음부터 구축하기 위한 구조화된 7단계 워크플로 | `process` | Read+Write | [aide](https://github.com/mnriem/spec-kit-extensions/tree/main/aide) |
| Analytics | AI가 무엇을 만들었는지, 그리고 얼마나 많은 시간을 절약했는지 측정함 | `visibility` | Read+Write | [spec-kit-analytics](https://github.com/Fyloss/spec-kit-analytics) |
| API Evolve | REST, GraphQL, gRPC 전반에서 관리되는 API 계약 진화 — 호환성 깨짐 변경 감지, semver 강제, 지원 중단 오케스트레이션, 라이프사이클 게이트 | `process` | Read+Write | [spec-kit-api-evolve](https://github.com/Quratulain-bilal/spec-kit-api-evolve) |
| Architect Impact Previewer | 구현 전에 제안된 변경의 아키텍처적 영향, 복잡도, 리스크를 예측함 | `visibility` | Read-only | [spec-kit-architect-preview](https://github.com/UmmeHabiba1312/spec-kit-architect-preview) |
| Architecture Guard | 거버넌스 및 아키텍처 constitution에 대비해 구현을 검증하고, 아키텍처 드리프트를 감지하며, 차단하지 않는 리팩터링 작업을 생성하는 프레임워크에 구애받지 않는 아키텍처 검토 확장 | `process` | Read+Write | [spec-kit-architecture-guard](https://github.com/DyanGalih/spec-kit-architecture-guard) |
| Architecture Workflow | 뷰별 및 전체 워크플로 명령을 통해 프로젝트 수준의 4+1 아키텍처 뷰를 생성하거나 역추출함 | `docs` | Read+Write | [spec-kit-arch](https://github.com/bigsmartben/spec-kit-arch) |
| Archive Extension | 병합된 기능을 메인 프로젝트 메모리로 보관함 | `docs` | Read+Write | [spec-kit-archive](https://github.com/stn1slv/spec-kit-archive) |
| Azure DevOps Integration | OAuth 인증을 사용해 사용자 스토리와 작업을 Azure DevOps 작업 항목과 동기화함 | `integration` | Read+Write | [spec-kit-azure-devops](https://github.com/pragya247/spec-kit-azure-devops) |
| Blueprint | AI 주도 개발에서 코드를 계속 이해할 수 있도록 유지함: /speckit.implement 실행 전에 spec 아티팩트로부터 각 작업의 전체 코드 청사진을 검토함 | `docs` | Read+Write | [spec-kit-blueprint](https://github.com/chordpli/spec-kit-blueprint) |
| Branch Convention | 프리셋과 커스텀 패턴을 갖춘, /specify를 위한 설정 가능한 브랜치 및 폴더 명명 규칙 | `process` | Read+Write | [spec-kit-branch-convention](https://github.com/Quratulain-bilal/spec-kit-branch-convention) |
| Brownfield Bootstrap | 기존 코드베이스를 위해 spec-kit을 부트스트랩함 — 아키텍처를 자동으로 발견하고 SDD를 점진적으로 도입함 | `process` | Read+Write | [spec-kit-brownfield](https://github.com/Quratulain-bilal/spec-kit-brownfield) |
| BrownKit | 기존 코드베이스를 위한 증거 기반 capability 발견, 보안 및 QA 리스크 평가 | `process` | Read+Write | [BrownKit](https://github.com/MaksimShevtsov/BrownKit) |
| Bugfix Workflow | 구조화된 버그 수정 워크플로 — 버그를 포착하고, spec 아티팩트로 추적하며, spec을 정밀하게 패치함 | `process` | Read+Write | [spec-kit-bugfix](https://github.com/Quratulain-bilal/spec-kit-bugfix) |
| Canon | canon 주도(baseline 주도) 워크플로를 추가함: spec-first, code-first, spec-drift. Canon Core 프리셋 설치가 필요함. | `process` | Read+Write | [spec-kit-canon](https://github.com/maximiliamus/spec-kit-canon/tree/master/extension) |
| Catalog CI | spec-kit 커뮤니티 카탈로그 항목에 대한 자동 검증 — 구조, URL, diff, 린팅 | `process` | Read-only | [spec-kit-catalog-ci](https://github.com/Quratulain-bilal/spec-kit-catalog-ci) |
| CI Guard | CI/CD를 위한 spec 준수 게이트 — spec 존재 여부 확인, 드리프트 확인, 격차가 있을 때 병합 차단 | `process` | Read-only | [spec-kit-ci-guard](https://github.com/Quratulain-bilal/spec-kit-ci-guard) |
| Checkpoint Extension | 구현 도중에 만들어진 변경 사항을 커밋하여, 마지막에 하나의 거대한 커밋만 남지 않도록 함 | `code` | Read+Write | [spec-kit-checkpoint](https://github.com/aaronrsun/spec-kit-checkpoint) |
| Cleanup Extension | 변경 사항을 검토하고, 작은 문제를 수정하며(scout rule), 중간 규모 문제에 대한 작업을 생성하고, 큰 문제에 대한 분석을 생성하는 구현 후 품질 게이트 | `code` | Read+Write | [spec-kit-cleanup](https://github.com/dsrednicki/spec-kit-cleanup) |
| Coding Standards Drift Control | 활성 Spec Kit 기능에 대한 코딩 표준 드리프트 보고서와 개선 작업을 생성함 | `code` | Read+Write | [spec-kit-coding-standards-drift-control](https://github.com/benizzio/spec-kit-coding-standards-drift-control) |
| Conduct Extension | 컨텍스트 오염을 줄이기 위해 서브 에이전트 위임을 통해 spec-kit 단계를 오케스트레이션함 | `process` | Read+Write | [spec-kit-conduct-ext](https://github.com/twbrandon7/spec-kit-conduct-ext) |
| Confluence Extension | 명세와 계획 파일을 요약하는 문서를 Confluence에 생성함 | `integration` | Read+Write | [spec-kit-confluence](https://github.com/aaronrsun/spec-kit-confluence) |
| Cost Tracker | SDD 워크플로 전반의 실제 LLM 비용을 추적함 — 기능별 예산, 통합별 비교, 재무 대비 내보내기 | `visibility` | Read+Write | [spec-kit-cost](https://github.com/Quratulain-bilal/spec-kit-cost) |
| Data Model Diagram | 계획 수립 후 Spec Kit 데이터 모델로부터 Mermaid ER 다이어그램을 생성함 | `docs` | Read+Write | [spec-kit-data-model-diagram](https://github.com/benizzio/spec-kit-data-model-diagram) |
| DocGuard — CDD Enforcement | Canonical-Driven Development 강제. 자동 검사, AI 주도 워크플로, spec-kit 훅으로 프로젝트 문서를 검증, 채점, 추적함. 고정된 런타임 의존성 하나 외에는 순수 Node.js임. | `docs` | Read+Write | [spec-kit-docguard](https://github.com/raccioly/docguard) |
| Extensify | 확장 및 확장 카탈로그를 만들고 검증함 | `process` | Read+Write | [extensify](https://github.com/mnriem/spec-kit-extensions/tree/main/extensify) |
| Fix Findings | spec 발견 사항이 깨끗해질 때까지 자동으로 analyze-fix-reanalyze를 반복함 | `code` | Read+Write | [spec-kit-fix-findings](https://github.com/Quratulain-bilal/spec-kit-fix-findings) |
| FixIt Extension | Spec을 인식하는 버그 수정 — 버그를 spec 아티팩트에 매핑하고, 계획을 제안하며, 최소한의 변경을 적용함 | `code` | Read+Write | [spec-kit-fixit](https://github.com/speckit-community/spec-kit-fixit) |
| Fleet Orchestrator | 모든 SpecKit 단계에 걸쳐 사람이 개입하는 게이트를 두고 전체 기능 라이프사이클을 오케스트레이션함 | `process` | Read+Write | [spec-kit-fleet](https://github.com/sharathsatish/spec-kit-fleet) |
| GitHub Issues Integration 1 | GitHub Issues로부터 spec 아티팩트를 생성함 - 이슈를 가져오고, 업데이트를 동기화하며, 양방향 추적성을 유지함 | `integration` | Read+Write | [spec-kit-github-issues](https://github.com/Fatima367/spec-kit-github-issues) |
| GitHub Issues Integration 2 | 기존 GitHub 이슈로부터 로컬 spec을 생성하고 동기화함 | `integration` | Read+Write | [spec-kit-issue](https://github.com/aaronrsun/spec-kit-issue) |
| Golden Demo | spec으로부터 수용 기준을 추출하고, 테스트 벡터를 만들며, 행동 드리프트 보고서를 생성함 — Architecture Guard 및 CDD를 보완함 | `docs` | Read+Write | [spec-kit-golden-demo](https://github.com/jasstt/spec-kit-golden-demo) |
| Improve Extension | 시니어 어드바이저 관점으로 코드베이스를 감사하고, spec-kit 라이프사이클이 처리할 수 있도록 specs/ 아래에 우선순위가 매겨진 독립적인 spec 프롬프트를 작성함 | `process` | Read+Write | [spec-kit-improve](https://github.com/d0whc3r/spec-kit-improve) |
| Intake | PRD, 디자인, HTML SSOT, 테스트 케이스 증거를 SDD 준비가 된 인테이크 아티팩트로 정규화함. | `docs` | Read+Write | [spec-kit-intake](https://github.com/bigsmartben/spec-kit-intake) |
| Intelligent Agent Orchestrator | 카탈로그 전반의 에이전트 발견과 지능적인 프롬프트-명령 라우팅 | `process` | Read+Write | [spec-kit-orchestrator](https://github.com/pragya247/spec-kit-orchestrator) |
| Iterate | 2단계(정의 후 적용) 워크플로로 spec 문서를 반복 개선함 — 구현 도중 spec을 다듬고 곧바로 빌드로 돌아감 | `docs` | Read+Write | [spec-kit-iterate](https://github.com/imviancagrace/spec-kit-iterate) |
| Jira Integration | 설정 가능한 계층 구조와 커스텀 필드 지원으로 spec-kit 명세와 작업 분해로부터 Jira Epic, Story, Issue를 생성함 | `integration` | Read+Write | [spec-kit-jira](https://github.com/mbachorik/spec-kit-jira) |
| Jira Integration (Sync Engine) | spec-kit spec을 Jira에 반영하는 멱등적이고 드리프트를 인식하며 실패 시 폐쇄되는(fail-closed) 조정 엔진(저장소당 Epic, spec당 Story, 단계당 Subtask) | `integration` | Read+Write | [spec-kit-jira-sync](https://github.com/ashbrener/spec-kit-jira-sync) |
| Learning Extension | 구현물로부터 교육용 가이드를 생성하고 멘토링 맥락으로 clarification을 보강함 | `docs` | Read+Write | [spec-kit-learn](https://github.com/imviancagrace/spec-kit-learn) |
| Linear Integration | spec-kit 기능 디렉터리를 Linear에 반영함(파일 시스템 → Linear, 조정 기반, 단방향). | `integration` | Read+Write | [spec-kit-linear-sync](https://github.com/ashbrener/spec-kit-linear-sync) |
| Loop Engineering | 스펙 주도 개발을 위해 안전한 자율 에이전트 루프를 설계함: maker/checker 분리, 외부화된 루프 상태, 이해 부채와 인지적 항복에 맞선 엔지니어 유지 안전장치 | `process` | Read+Write | [spec-kit-loop](https://github.com/formin/spec-kit-loop) |
| MAQA — Multi-Agent & Quality Assurance | 병렬 worktree 기반 구현을 사용하는 Coordinator → feature → QA 에이전트 워크플로. 언어에 구애받지 않음. 설치된 보드 플러그인을 자동 감지함. 선택적 CI 게이트. | `process` | Read+Write | [spec-kit-maqa-ext](https://github.com/GenieRobot/spec-kit-maqa-ext) |
| MAQA Azure DevOps Integration | MAQA를 위한 Azure DevOps Boards 통합 — 기능 진행에 따라 User Story와 Task 하위 항목을 동기화함 | `integration` | Read+Write | [spec-kit-maqa-azure-devops](https://github.com/GenieRobot/spec-kit-maqa-azure-devops) |
| MAQA CI/CD Gate | GitHub Actions, CircleCI, GitLab CI, Bitbucket Pipelines를 자동 감지함. 파이프라인이 그린 상태가 될 때까지 QA 핸드오프를 차단함. | `process` | Read+Write | [spec-kit-maqa-ci](https://github.com/GenieRobot/spec-kit-maqa-ci) |
| MAQA GitHub Projects Integration | MAQA를 위한 GitHub Projects v2 통합 — 기능 진행에 따라 draft 이슈와 Status 컬럼을 동기화함 | `integration` | Read+Write | [spec-kit-maqa-github-projects](https://github.com/GenieRobot/spec-kit-maqa-github-projects) |
| MAQA Jira Integration | MAQA를 위한 Jira 통합 — 보드에서 기능이 진행됨에 따라 Story와 Subtask를 동기화함 | `integration` | Read+Write | [spec-kit-maqa-jira](https://github.com/GenieRobot/spec-kit-maqa-jira) |
| MAQA Linear Integration | MAQA를 위한 Linear 통합 — 기능이 진행됨에 따라 워크플로 상태 전반에서 이슈와 하위 이슈를 동기화함 | `integration` | Read+Write | [spec-kit-maqa-linear](https://github.com/GenieRobot/spec-kit-maqa-linear) |
| MAQA Trello Integration | MAQA를 위한 Trello 보드 통합 — spec으로부터 보드를 채우고, 카드를 이동하며, 실시간으로 체크리스트를 표시함 | `integration` | Read+Write | [spec-kit-maqa-trello](https://github.com/GenieRobot/spec-kit-maqa-trello) |
| MarkItDown Document Converter | 문서(PDF, Word, PowerPoint, Excel 등)를 spec 참고 자료로 사용할 수 있도록 Markdown으로 변환함 | `docs` | Read+Write | [spec-kit-markitdown](https://github.com/BenBtg/spec-kit-markitdown) |
| MDE | setup, next, status 명령을 갖춘 최소한의 모델 주도 엔지니어링 워크플로 | `process` | Read+Write | [spec-kit-mde](https://github.com/AI-MDE/spec-kit-mde) |
| Memory Loader | LLM 에이전트가 프로젝트 거버넌스 맥락을 갖도록 라이프사이클 명령 전에 .specify/memory/ 파일을 로드함 | `docs` | Read-only | [spec-kit-memory-loader](https://github.com/KevinBrown5280/spec-kit-memory-loader) |
| Memory MD | 지속적인 결정, 버그, 프로젝트 맥락을 담는 저장소 네이티브 Markdown 메모리를 위한 Spec Kit 확장 | `docs` | Read+Write | [spec-kit-memory-hub](https://github.com/DyanGalih/spec-kit-memory-hub) |
| MemoryLint | 증거 기반 지침 드리프트 검사기: 경계, 현실, 충돌, 중복 드리프트에 대해 에이전트 메모리 파일을 감사함. | `process` | Read+Write | [memorylint](https://github.com/RbBtSn0w/spec-kit-extensions/tree/main/memorylint) |
| Microsoft 365 Integration | spec 생성을 위해 Teams 메시지, 회의 녹취록, SharePoint/OneDrive 파일을 로컬 Markdown으로 가져옴 | `integration` | Read+Write | [spec-kit-m365](https://github.com/BenBtg/spec-kit-m365) |
| Multi-Model Review | spec 작성, 구현 라우팅, 검토를 위한 크로스 모델 Spec Kit 핸드오프. | `process` | Read+Write | [multi-model-review](https://github.com/formin/multi-model-review) |
| Multi-Sites Spec Kit | 사이트별 spec 폴더, 자동 증가, Drupal 지원을 갖춘 다중 사이트 인식 specify 명령 | `process` | Read+Write | [spec-kit-multi-sites](https://github.com/teeyo/spec-kit-multi-sites) |
| .NET Framework to Modern .NET Migration | SDD 라이프사이클 통합과 함께 7단계에 걸쳐 .NET Framework에서 최신 .NET으로의 엔드투엔드 마이그레이션을 오케스트레이션함 | `process` | Read+Write | [spec-kit-fx-to-net](https://github.com/RogerBestMsft/spec-kit-FxToNet) |
| Onboard | spec-kit 프로젝트를 처음 접하는 개발자를 위한 맥락적 온보딩과 점진적 성장. spec을 설명하고, 의존성을 매핑하며, 이해도를 검증하고, 다음 단계를 안내함 | `process` | Read+Write | [spec-kit-onboard](https://github.com/dmux/spec-kit-onboard) |
| Optimize | 컨텍스트 효율성을 위해 AI 거버넌스를 감사하고 최적화함 — 토큰 예산, 규칙 상태, 해석 가능성, 압축, 일관성, 에코 감지 | `process` | Read+Write | [spec-kit-optimize](https://github.com/sakitA/spec-kit-optimize) |
| OWASP LLM Threat Model | 에이전트 아티팩트에 대한 OWASP Top 10 for LLM Applications 2025 위협 분석 | `code` | Read-only | [spec-kit-threatmodel](https://github.com/NaviaSamal/spec-kit-threatmodel) |
| Plan Review Gate | 작업 생성을 허용하기 전에 spec.md와 plan.md가 MR/PR을 통해 병합되도록 요구함 | `process` | Read-only | [spec-kit-plan-review-gate](https://github.com/luno/spec-kit-plan-review-gate) |
| PR Bridge | spec 아티팩트로부터 풀 리퀘스트 설명, 체크리스트, 요약을 자동 생성함 | `process` | Read-only | [spec-kit-pr-bridge-](https://github.com/Quratulain-bilal/spec-kit-pr-bridge-) |
| Presetify | 프리셋 및 프리셋 카탈로그를 만들고 검증함 | `process` | Read+Write | [presetify](https://github.com/mnriem/spec-kit-extensions/tree/main/presetify) |
| Product Forge | Spec Kit을 위한 전체 제품 라이프사이클 오케스트레이터: research → product-spec → plan → tasks → implement → verify → test → release-readiness를, express/lite/standard/v-model 모드에 걸쳐 사람이 개입하는 게이트와 함께 진행함. | `process` | Read+Write | [speckit-product-forge](https://github.com/VaiYav/speckit-product-forge) |
| Product Spec Extension | 엔지니어링 spec으로부터 PRFAQ, Lean PRD, 이해관계자 요약, 기술 설계를 생성함 | `docs` | Read+Write | [spec-kit-product](https://github.com/d0whc3r/spec-kit-product) |
| Project Health Check | Spec Kit 프로젝트를 진단하고 구조, 에이전트, 기능, 스크립트, 확장, git 전반의 상태 문제를 보고함 | `visibility` | Read-only | [spec-kit-doctor](https://github.com/KhawarHabibKhan/spec-kit-doctor) |
| Project Status | 현재 SDD 워크플로 진행 상황을 보여줌 — 활성 기능, 아티팩트 상태, 작업 완료율, 워크플로 단계, 확장 요약 | `visibility` | Read-only | [spec-kit-status](https://github.com/KhawarHabibKhan/spec-kit-status) |
| QA Testing Extension | spec의 수용 기준에 대한 브라우저 기반 또는 CLI 기반 검증을 통한 체계적인 QA 테스트 | `code` | Read-only | [spec-kit-qa](https://github.com/arunt14/spec-kit-qa) |
| RAG Azure Builder | 가이드형 워크플로로 Azure RAG 스택을 온보딩하고 운영하기 위한 Spec Kit 확장. | `process` | Read+Write | [spec-kit-extension-rag-azure-builder](https://github.com/Sertxito/spec-kit-extension-rag-azure-builder) |
| Ralph Loop | AI 에이전트 CLI를 사용한 자율 구현 루프 | `code` | Read+Write | [spec-kit-ralph](https://github.com/Rubiss-Projects/spec-kit-ralph) |
| Reconcile Extension | 기능 아티팩트를 정밀하게 업데이트하여 구현 드리프트를 조정함. | `docs` | Read+Write | [spec-kit-reconcile](https://github.com/stn1slv/spec-kit-reconcile) |
| Red Team | /speckit.plan 이전에 spec에 대한 적대적 검토를 수행함 — 병렬 렌즈 에이전트가 clarify/analyze가 구조적으로 찾아낼 수 없는 리스크(프롬프트 인젝션, 무결성 격차, spec 간 드리프트, 조용한 실패)를 드러냄. 구조화된 발견 보고서를 생성하며 spec을 자동으로 편집하지 않음. | `docs` | Read+Write | [spec-kit-red-team](https://github.com/ashbrener/spec-kit-red-team) |
| Research Harness | 상태를 외부화하는 리서치 하니스: 스펙 주도 개발을 위한 예산 기반 탐색, 증거 정리, 주장 검증 | `process` | Read+Write | [spec-kit-harness](https://github.com/formin/spec-kit-harness) |
| Repository Governance | Spec Kit 메타데이터로부터 프로젝트 거버넌스 프로젝션을 생성함 | `process` | Read+Write | [spec-kit-agent-governance](https://github.com/bigsmartben/spec-kit-agent-governance) |
| Repository Index | 개요, 아키텍처, 모듈 수준을 위해 기존 저장소의 인덱스를 생성함. | `docs` | Read-only | [spec-kit-repoindex](https://github.com/liuyiyu/spec-kit-repoindex) |
| Reqnroll BDD | Spec Kit에 Reqnroll BDD 계획, Gherkin 생성, 추적성, 안전한 작업 삽입, 핸드오프, 검증을 추가함 | `process` | Read+Write | [spec-kit-reqnroll-bdd](https://github.com/LoogacyStudio/spec-kit-reqnroll-bdd) |
| Retro Extension | 지표, spec 정확도 평가, 개선 제안을 포함한 스프린트 회고 분석 | `process` | Read+Write | [spec-kit-retro](https://github.com/arunt14/spec-kit-retro) |
| Retrospective Extension | spec 준수도 채점, 드리프트 분석, 사람이 승인하는 spec 업데이트를 포함한 구현 후 회고 | `docs` | Read+Write | [spec-kit-retrospective](https://github.com/emi-dm/spec-kit-retrospective) |
| Review Extension | 코드 품질, 주석, 테스트, 에러 처리, 타입 설계, 단순화를 위한 전문 에이전트를 갖춘 구현 후 종합 코드 리뷰 | `code` | Read-only | [spec-kit-review](https://github.com/ismaelJimenez/spec-kit-review) |
| Ripple | 구현 후 테스트로 잡아낼 수 없는 부작용을 감지함 — 도메인에 구애받지 않는 9개 카테고리에 걸친 델타 고정 분석 | `code` | Read+Write | [spec-kit-ripple](https://github.com/chordpli/spec-kit-ripple) |
| SDD Utilities | 중단된 워크플로를 재개하고, 프로젝트 상태를 검증하며, spec-작업 추적성을 확인함 | `process` | Read+Write | [speckit-utils](https://github.com/mvanhorn/speckit-utils) |
| Security Review | 전체 프로젝트에 대한 보안 우선 설계 감사와 단계별, 브랜치/PR, plan, task, 후속 조치, 적용 검토 | `code` | Read+Write | [spec-kit-security-review](https://github.com/DyanGalih/spec-kit-security-review) |
| SFSpeckit | 전체 SDD 라이프사이클을 위한 18개 명령을 갖춘 엔터프라이즈 Salesforce SDLC. | `process` | Read+Write | [spec-kit-sf](https://github.com/ysumanth06/spec-kit-sf) |
| Ship Release Extension | 릴리스 파이프라인을 자동화함: 사전 점검, 브랜치 동기화, 체인지로그 생성, CI 검증, PR 생성 | `process` | Read+Write | [spec-kit-ship](https://github.com/arunt14/spec-kit-ship) |
| Spec Changelog | spec의 git 히스토리와 요구 사항 diff로부터 체인지로그와 릴리스 노트를 자동 생성함 | `docs` | Read-only | [spec-kit-changelog](https://github.com/Quratulain-bilal/spec-kit-changelog) |
| Spec Critique Extension | 제품 전략과 엔지니어링 리스크 관점에서 spec과 plan을 이중 렌즈로 비판적 검토함 | `docs` | Read-only | [spec-kit-critique](https://github.com/arunt14/spec-kit-critique) |
| Spec Diagram | SDD 워크플로 상태, 기능 진행 상황, 작업 의존성을 나타내는 Mermaid 다이어그램을 자동 생성함 | `visibility` | Read-only | [spec-kit-diagram-](https://github.com/Quratulain-bilal/spec-kit-diagram-) |
| Spec Kit Discovery Extension | 실행 가능성, 기술 선택, 시나리오별 기술적 결정, 레거시 코드베이스 평가, 구현 이해, 개념 증명 검증을 위한 기술 발견 명령을 실행함 | `process` | Read+Write | [spec-kit-discovery](https://github.com/bigsmartben/spec-kit-discovery) |
| Spec Kit Preview | Spec Kit 아티팩트로부터 증거 기반의 낮음/중간/높음 충실도 미리보기를 Markdown 또는 독립 실행형 HTML로 생성함 | `docs` | Read+Write | [spec-kit-preview](https://github.com/bigsmartben/spec-kit-preview) |
| Spec Kit Schedule | CP-SAT를 통한 최적의 다중 에이전트 작업 스케줄링 — DAG 선행 관계, 환각 인식 상한, 파일 충돌 회피, 확률적 소요 시간, 재계획, 대화형 HTML 출력 | `process` | Read+Write | [spec-kit-schedule](https://github.com/jfranc38/spec-kit-schedule) |
| Spec Kit TLDR | 기능의 spec.md / plan.md를 검토용 TLDR(독립 실행형 HTML 대시보드 + PR 네이티브 Markdown)로 렌더링하여 더 빠른 PR 검토를 위해 리스크를 드러냄 | `visibility` | Read+Write | [speckit-tldr](https://github.com/qurore/speckit-tldr) |
| Spec Orchestrator | 여러 spec에 걸친 상태 추적, 작업 선택, 충돌 감지 — 기능 간 오케스트레이션 | `process` | Read-only | [spec-kit-orchestrator](https://github.com/Quratulain-bilal/spec-kit-orchestrator) |
| Spec Reference Loader | 기능 spec의 ## References 섹션을 읽고 나열된 문서만 컨텍스트에 로드함 | `docs` | Read-only | [spec-kit-spec-reference-loader](https://github.com/KevinBrown5280/spec-kit-spec-reference-loader) |
| Spec Refine | spec을 제자리에서 업데이트하고, 변경 사항을 plan과 tasks에 전파하며, 아티팩트 간 영향을 diff로 보여줌 | `process` | Read+Write | [spec-kit-refine](https://github.com/Quratulain-bilal/spec-kit-refine) |
| Spec Roadmap | constitution 이후 지속적인 spec 로드맵을 포착한 다음, 구현 전후로 로드맵에 대비해 spec을 검토하여 spec별 결정, 결과, 제약 조건이 절대 유실되지 않도록 함. | `process` | Read+Write | [speckit-roadmap](https://github.com/srobroek/speckit-roadmap) |
| Spec Scope | 작업량을 추정하고, 범위 확대를 감지하며, 단계별 시간을 예산화하는 노력 추정 및 범위 추적 | `process` | Read-only | [spec-kit-scope-](https://github.com/Quratulain-bilal/spec-kit-scope-) |
| Spec Sync | spec과 구현 사이의 드리프트를 감지하고 해결함. 사람의 승인을 거치는 AI 지원 해결 | `docs` | Read+Write | [spec-kit-sync](https://github.com/bgervin/spec-kit-sync) |
| Spec Trace | spec.md와 테스트 스위트로부터 요구 사항 → 테스트 추적성 매트릭스를 구축하여 테스트되지 않은 요구 사항과 고아 테스트를 드러냄 | `code` | Read+Write | [spec-kit-trace](https://github.com/Quratulain-bilal/spec-kit-trace) |
| Spec Validate | spec-kit 아티팩트에 대한 이해도 검증, 검토 게이팅, 승인 상태 — 단계별 퀴즈, 동료 검토 SLA, /speckit.implement 이전의 강제 게이트 | `process` | Read+Write | [spec-kit-spec-validate](https://github.com/aeltayeb/spec-kit-spec-validate) |
| Spec2Cloud | Azure 배포에 맞춘 스펙 주도 워크플로 | `process` | Read+Write | [spec2cloud](https://github.com/Azure-Samples/Spec2Cloud) |
| SpecKit Companion | 실시간 스펙 주도 진행 상황 — 라이프사이클 캡처, 상태, 재개, 터보 파이프라인 프로필 | `visibility` | Read+Write | [speckit-companion](https://github.com/alfredoperez/speckit-companion) |
| SpecTest | spec 기준으로부터 테스트 골격을 자동 생성하고, 커버리지를 매핑하며, 테스트되지 않은 요구 사항을 찾음 | `code` | Read+Write | [spec-kit-spectest](https://github.com/Quratulain-bilal/spec-kit-spectest) |
| Squad Bridge | Speckit spec과 작업으로부터 Squad 에이전트 팀을 부트스트랩하고 동기화함. | `process` | Read+Write | [spec-kit-squad](https://github.com/jwill824/spec-kit-squad) |
| Staff Review Extension | 스펙 대비 구현을 검증하고, 보안, 성능, 테스트 커버리지를 확인하는 스태프 엔지니어 수준의 코드 리뷰 | `code` | Read-only | [spec-kit-staff-review](https://github.com/arunt14/spec-kit-staff-review) |
| Status Report | 스펙 주도 워크플로를 위한 프로젝트 상태, 기능 진행 상황, 다음 조치 권장 사항 | `visibility` | Read-only | [Open-Agent-Tools/spec-kit-status](https://github.com/Open-Agent-Tools/spec-kit-status) |
| Superpowers Bridge | 선택된 Superpowers 원칙을 에이전트 워크플로를 위한 증거 우선 신뢰 게이트로서 Spec Kit에 연결함. | `process` | Read+Write | [superpowers-bridge](https://github.com/RbBtSn0w/spec-kit-extensions/tree/main/superpowers-bridge) |
| Superpowers Implementation Bridge | Spec Kit(설계)과 Superpowers(구현) 사이의 얇은 오케스트레이터. 크로스 에이전트. | `process` | Read+Write | [speckit-superpowers-bridge](https://github.com/lihan3238/speckit-superpowers-bridge) |
| Superspec | spec-kit을 obra/superpowers(브레인스토밍, TDD, 서브 에이전트, 코드 리뷰)와 연결하여 우아한 성능 저하와 세션 진행 상황 추적을 갖춘 통합된, 재개 가능한 워크플로로 만듦 | `process` | Read+Write | [superspec](https://github.com/WangX0111/superspec) |
| Tasks to GitHub Project | spec.md/tasks.md와 보드 간의 우선순위 및 상태 동기화와 함께, Spec Kit 작업을 GitHub Project(v2) 칸반 보드의 카드로 게시하고 동기화함. | `integration` | Read+Write | [spec-kit-tasks-to-project](https://github.com/mancioshell/spec-kit-tasks-to-project) |
| Team Assign | tasks.md 항목을 인간 엔지니어에게 할당하고, 하위 작업으로 나누며, 엔지니어별 작업 보드를 생성함 | `process` | Read+Write | [spec-kit-team-assign](https://github.com/tarunkumarbhati/spec-kit-team-assign) |
| Time Machine | 기존 코드베이스에 전체 SDD 워크플로를 소급 적용함 — 기능별로 분석, 명세, 배포함 | `process` | Read+Write | [spec-kit-time-machine](https://github.com/teeyo/spec-kit-time-machine) |
| TinySpec | 작은 작업을 위한 경량 단일 파일 워크플로 — 무거운 다단계 SDD 프로세스를 건너뜀 | `process` | Read+Write | [spec-kit-tinyspec](https://github.com/Quratulain-bilal/spec-kit-tinyspec) |
| Token Budget | Spec Kit 워크플로에서 LLM 토큰 소비를 줄임: 아티팩트를 제자리에서 압축하고, 단계별 읽기 범위를 지정하며, 불필요한 산문을 억제하고, 토큰 사용량을 보고함 | `process` | Read+Write | [spec-kit-token-budget](https://github.com/tinesoft/spec-kit-token-budget) |
| Token Consumption Analyzer | SDD 워크플로 전반의 토큰 소비를 캡처, 분석, 비교함 | `visibility` | Read-only | [spec-kit-token-analyzer](https://github.com/coderandhiker/spec-kit-token-analyzer) |
| Token Economy | 토큰 라우팅, 측정된 절감액, 컨텍스트 감사 워크플로 | `process` | Read+Write | [spec-kit-token-economy](https://github.com/formin/spec-kit-token-economy) |
| V-Model Extension Pack | 완전한 추적성을 갖춘 개발 spec과 테스트 spec의 V-Model 쌍 생성을 강제함 | `docs` | Read+Write | [spec-kit-v-model](https://github.com/leocamello/spec-kit-v-model) |
| Verify Extension | 명세 아티팩트 대비 구현된 코드를 검증하는 구현 후 품질 게이트 | `code` | Read-only | [spec-kit-verify](https://github.com/ismaelJimenez/spec-kit-verify) |
| Verify Tasks Extension | 유령 완료를 감지함: 실제 구현 없이 tasks.md에서 [X]로 표시된 작업 | `code` | Read-only | [spec-kit-verify-tasks](https://github.com/datastone-inc/spec-kit-verify-tasks) |
| Version Guard | 계획 및 구현 전에 실시간 npm 레지스트리 대비 기술 스택 버전을 검증함 | `process` | Read-only | [spec-kit-version-guard](https://github.com/KevinBrown5280/spec-kit-version-guard) |
| What-if Analysis | 요구 사항 변경을 확정하기 전에 그로 인한 하위 영향(복잡도, 노력, 작업, 리스크)을 미리 보여줌 | `visibility` | Read-only | [spec-kit-whatif](https://github.com/DevAbdullah90/spec-kit-whatif) |
| Wireframe Visual Feedback Loop | 스펙 주도 개발을 위한 SVG 와이어프레임 생성, 검토, 승인. 승인된 와이어프레임은 /speckit.plan, /speckit.tasks, /speckit.implement가 준수하는 spec 제약 조건이 됨 | `visibility` | Read+Write | [spec-kit-extension-wireframe](https://github.com/TortoiseWolfe/spec-kit-extension-wireframe) |
| Work IQ | Microsoft 365 조직 지식을 스펙 주도 개발 워크플로에 통합함 | `integration` | Read-only | [spec-kit-workiq](https://github.com/sakitA/spec-kit-workiq) |
| Worktree Isolation | 체크아웃 전환 없이 병렬 기능 개발을 위한 격리된 git worktree를 생성함 | `process` | Read+Write | [spec-kit-worktree](https://github.com/Quratulain-bilal/spec-kit-worktree) |
| Worktrees | 병렬 에이전트를 위한 기본 활성화된 worktree 격리 — 형제 또는 중첩 레이아웃 | `process` | Read+Write | [spec-kit-worktree-parallel](https://github.com/dango85/spec-kit-worktree-parallel) |

나만의 확장을 제출하려면 [확장 게시 가이드](https://github.com/github/spec-kit/blob/main/extensions/EXTENSION-PUBLISHING-GUIDE.md)를 참고하세요.
