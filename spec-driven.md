# Specification-Driven Development (SDD)

## 권력의 역전(The Power Inversion)

수십 년간 코드가 왕이었습니다. 스펙(specification)은 코드를 위해 존재했습니다 - 스펙은 우리가 세웠다가 코딩이라는 "진짜 작업"이 시작되면 버려지는 발판이었습니다. 우리는 개발을 이끌기 위해 PRD를 작성했고, 구현에 참고하기 위해 설계 문서를 만들었으며, 아키텍처를 시각화하기 위해 다이어그램을 그렸습니다. 하지만 이것들은 항상 코드 자체에 종속되어 있었습니다. 코드가 곧 진실이었습니다. 그 외의 모든 것은 잘해야 좋은 의도에 불과했습니다. 코드가 진실의 원천이었고, 개발이 진행됨에 따라 스펙은 좀처럼 그 속도를 따라가지 못했습니다. 자산(코드)과 구현이 하나이기 때문에, 코드로부터 다시 빌드하려 하지 않고서는 병행 구현을 갖기가 쉽지 않았습니다.

Spec-Driven Development(SDD)는 이러한 권력 구조를 역전시킵니다. 스펙이 코드를 위해 존재하는 것이 아니라, 코드가 스펙을 위해 존재합니다. 제품 요구사항 문서(PRD)는 구현을 위한 가이드가 아니라, 구현을 생성하는 원천입니다. 기술 계획서는 코딩에 참고하는 문서가 아니라, 코드를 생산하는 정밀한 정의입니다. 이는 소프트웨어를 만드는 방식에 대한 점진적인 개선이 아닙니다. 개발을 이끄는 것이 무엇인지에 대한 근본적인 재고입니다.

스펙과 구현 사이의 격차는 소프트웨어 개발이 시작된 이래로 계속 골칫거리였습니다. 우리는 더 나은 문서화, 더 상세한 요구 사항, 더 엄격한 프로세스로 이 격차를 메우려 해왔습니다. 이러한 접근 방식들은 격차를 불가피한 것으로 받아들이기 때문에 실패합니다. 격차를 좁히려고는 하지만 결코 없애지는 못합니다. SDD는 스펙과, 그 스펙으로부터 태어난 구체적인 구현 계획을 실행 가능하게 만듦으로써 격차를 없앱니다. 스펙과 구현 계획이 코드를 생성할 때는 격차가 존재하지 않으며 - 오직 변환(transformation)만이 있을 뿐입니다.

이러한 변환은 이제 AI가 복잡한 스펙을 이해하고 구현할 수 있고, 상세한 구현 계획을 만들어 낼 수 있기 때문에 가능해졌습니다. 하지만 구조가 없는 순수한 AI 생성은 혼란을 만들어 냅니다. SDD는 작동하는 시스템을 생성할 만큼 정밀하고, 완전하고, 모호하지 않은 스펙과 그에 뒤따르는 구현 계획을 통해 그 구조를 제공합니다. 스펙이 주요 산출물(primary artifact)이 됩니다. 코드는 특정 언어와 프레임워크에서 스펙의 표현(구현 계획으로부터의 구현으로서)이 됩니다.

이 새로운 세계에서 소프트웨어를 유지 관리한다는 것은 스펙을 진화시킨다는 것을 의미합니다. 개발 팀의 의도는 자연어("**의도 기반 개발(intent-driven development)**"), 디자인 자산, 핵심 원칙, 그 밖의 가이드라인으로 표현됩니다. 개발의 **공통어(lingua franca)**는 더 높은 수준으로 이동하며, 코드는 마지막 단계의 접근 방식이 됩니다.

디버깅은 잘못된 코드를 생성하는 스펙과 그 구현 계획을 수정한다는 것을 의미합니다. 리팩터링은 명확성을 위해 재구조화한다는 것을 의미합니다. 전체 개발 워크플로우는 스펙을 중심적인 진실의 원천으로 재구성되며, 구현 계획과 코드는 지속적으로 재생성되는 출력물이 됩니다. 우리가 창조적인 존재이기 때문에 새로운 기능으로 앱을 업데이트하거나 새로운 병행 구현을 만드는 것은, 스펙을 다시 살펴보고 새로운 구현 계획을 만드는 것을 의미합니다. 따라서 이 프로세스는 0 -> 1, (1', ...), 2, 3, N의 형태를 띱니다.

개발 팀은 그들의 창의성, 실험, 비판적 사고에 집중합니다.

## 실제 SDD 워크플로우

워크플로우는 흔히 모호하고 불완전한 아이디어로부터 시작됩니다. AI와의 반복적인 대화를 통해 이 아이디어는 포괄적인 PRD가 됩니다. AI는 명확히 하기 위한 질문을 던지고, 엣지 케이스를 식별하며, 정확한 수용 기준(acceptance criteria)을 정의하는 데 도움을 줍니다. 전통적인 개발에서라면 며칠간의 회의와 문서화가 필요했을 일이 몇 시간의 집중된 스펙 작업으로 이루어집니다. 이는 전통적인 SDLC를 변화시킵니다 - 요구 사항과 설계는 개별 단계가 아니라 지속적인 활동이 됩니다. 이는 팀이 검토한 스펙이 표현되고, 버전 관리되며, 브랜치에서 생성되고 병합되는 **팀 프로세스**를 지원합니다.

제품 관리자가 수용 기준을 업데이트하면, 구현 계획은 영향을 받는 기술적 결정을 자동으로 표시합니다. 아키텍트가 더 나은 패턴을 발견하면, PRD는 새로운 가능성을 반영하도록 업데이트됩니다.

이러한 스펙 작성 과정 전반에 걸쳐, 리서치 에이전트가 중요한 맥락 정보를 수집합니다. 이들은 라이브러리 호환성, 성능 벤치마크, 보안적 영향을 조사합니다. 조직의 제약 조건이 발견되고 자동으로 적용됩니다 - 회사의 데이터베이스 표준, 인증 요구 사항, 배포 정책이 모든 스펙에 매끄럽게 통합됩니다.

PRD로부터, AI는 요구 사항을 기술적 결정에 매핑하는 구현 계획을 생성합니다. 모든 기술 선택에는 문서화된 근거가 있습니다. 모든 아키텍처 결정은 특정 요구 사항으로 거슬러 추적됩니다. 이 과정 전반에 걸쳐, 일관성 검증(consistency validation)이 지속적으로 품질을 향상시킵니다. AI는 일회성 게이트가 아니라 지속적인 개선 과정으로서 모호함, 모순, 누락에 대해 스펙을 분석합니다.

스펙과 구현 계획이 "완전"할 필요는 없지만, 충분히 안정적인 수준이 되면 코드 생성이 시작됩니다. 초기 생성은 탐색적일 수 있습니다 - 스펙이 실제로 타당한지 테스트하는 것입니다. 도메인 개념은 데이터 모델이 됩니다. 사용자 스토리는 API 엔드포인트가 됩니다. 수용 시나리오는 테스트가 됩니다. 이는 스펙을 통해 개발과 테스트를 통합합니다 - 테스트 시나리오는 코드 이후에 작성되는 것이 아니라, 구현과 테스트를 모두 생성하는 스펙의 일부입니다.

피드백 루프는 초기 개발을 넘어 확장됩니다. 프로덕션 지표와 인시던트는 단순히 핫픽스를 유발하는 데 그치지 않습니다 - 다음 재생성을 위해 스펙을 업데이트합니다. 성능 병목 현상은 새로운 비기능 요구 사항이 됩니다. 보안 취약점은 향후 모든 생성에 영향을 미치는 제약 조건이 됩니다. 스펙, 구현, 운영 현실 사이의 이러한 반복적인 상호작용이야말로 진정한 이해가 생겨나는 지점이며, 전통적인 SDLC가 지속적인 진화로 변모하는 지점입니다.

## SDD가 지금 중요한 이유

세 가지 흐름이 SDD를 단지 가능한 것이 아니라 필수적인 것으로 만듭니다:

첫째, AI 역량은 자연어 스펙이 안정적으로 작동하는 코드를 생성할 수 있는 임계점에 도달했습니다. 이는 개발자를 대체하는 것이 아니라, 스펙에서 구현으로의 기계적 변환을 자동화함으로써 그들의 효과성을 증폭시키는 것입니다. 이는 탐색과 창의성을 증폭시키고, "처음부터 다시 시작"을 쉽게 지원하며, 추가, 삭제, 비판적 사고를 지원할 수 있습니다.

둘째, 소프트웨어의 복잡성은 계속해서 기하급수적으로 증가하고 있습니다. 현대의 시스템은 수십 개의 서비스, 프레임워크, 의존성을 통합합니다. 수동 프로세스를 통해 이 모든 조각을 원래 의도와 정렬된 상태로 유지하는 것은 점점 더 어려워지고 있습니다. SDD는 스펙 기반 생성을 통해 체계적인 정렬을 제공합니다. 프레임워크는 인간 우선(human-first)이 아니라 AI 우선(AI-first) 지원을 제공하도록 진화하거나, 재사용 가능한 컴포넌트를 중심으로 아키텍처를 구성할 수도 있습니다.

셋째, 변화의 속도가 가속화되고 있습니다. 오늘날 요구 사항은 그 어느 때보다 훨씬 빠르게 변화합니다. 방향 전환(pivoting)은 더 이상 예외적인 상황이 아니라 예상되는 일입니다. 현대의 제품 개발은 사용자 피드백, 시장 상황, 경쟁 압력에 기반한 빠른 반복을 요구합니다. 전통적인 개발은 이러한 변화를 방해 요소로 취급합니다. 각각의 방향 전환은 문서화, 설계, 코드 전반에 걸쳐 수동으로 변경 사항을 전파해야 합니다. 그 결과는 속도를 제한하는 느리고 신중한 업데이트이거나, 기술 부채를 쌓아 가는 빠르고 무모한 변경 중 하나입니다.

SDD는 what-if/시뮬레이션 실험을 지원할 수 있습니다: "티셔츠를 더 많이 판매하려는 비즈니스 요구를 촉진하기 위해 애플리케이션을 재구현하거나 변경해야 한다면, 어떻게 구현하고 실험해 볼 수 있을까?"

SDD는 요구 사항 변경을 장애물에서 정상적인 워크플로우로 바꿔 놓습니다. 스펙이 구현을 이끌 때, 방향 전환은 수동 재작성이 아니라 체계적인 재생성이 됩니다. PRD의 핵심 요구 사항을 변경하면, 영향을 받는 구현 계획이 자동으로 업데이트됩니다. 사용자 스토리를 수정하면, 해당하는 API 엔드포인트가 재생성됩니다. 이는 단지 초기 개발에 관한 것이 아니라 - 불가피한 변화 속에서도 엔지니어링 속도를 유지하는 것에 관한 것입니다.

## 핵심 원칙

**공통어로서의 스펙(Specifications as the Lingua Franca)**: 스펙이 주요 산출물이 됩니다. 코드는 특정 언어와 프레임워크에서 스펙의 표현이 됩니다. 소프트웨어를 유지 관리한다는 것은 스펙을 진화시킨다는 것을 의미합니다.

**실행 가능한 스펙(Executable Specifications)**: 스펙은 작동하는 시스템을 생성할 수 있을 만큼 정밀하고, 완전하고, 모호하지 않아야 합니다. 이는 의도와 구현 사이의 격차를 없앱니다.

**지속적인 개선(Continuous Refinement)**: 일관성 검증은 일회성 게이트가 아니라 지속적으로 이루어집니다. AI는 지속적인 프로세스로서 모호함, 모순, 누락에 대해 스펙을 분석합니다.

**리서치 기반 맥락(Research-Driven Context)**: 리서치 에이전트는 스펙 작성 과정 전반에 걸쳐 중요한 맥락 정보를 수집하며, 기술적 옵션, 성능에 대한 영향, 조직의 제약 조건을 조사합니다.

**양방향 피드백(Bidirectional Feedback)**: 프로덕션 현실이 스펙의 진화에 반영됩니다. 지표, 인시던트, 운영에서 얻은 교훈은 스펙 개선을 위한 입력이 됩니다.

**탐색을 위한 분기(Branching for Exploration)**: 동일한 스펙으로부터 여러 구현 접근 방식을 생성하여 성능, 유지 보수성, 사용자 경험, 비용 등 서로 다른 최적화 목표를 탐색합니다.

## 구현 접근 방식

오늘날 SDD를 실천하려면 기존 도구들을 조합하고 프로세스 전반에 걸쳐 규율을 유지해야 합니다. 이 방법론은 다음과 함께 실천할 수 있습니다:

- 반복적인 스펙 개발을 위한 AI 어시스턴트
- 기술적 맥락 수집을 위한 리서치 에이전트
- 스펙을 구현으로 변환하기 위한 코드 생성 도구
- 스펙 우선 워크플로우에 맞게 조정된 버전 관리 시스템
- 스펙 문서에 대한 AI 분석을 통한 일관성 검사

핵심은 스펙을 진실의 원천으로 취급하고, 코드는 그 반대가 아니라 스펙을 위해 존재하는 생성된 출력물로 취급하는 것입니다.

## 커맨드를 통한 SDD 간소화

SDD 방법론은 스펙 작성 → 계획 수립 → 작업 분해 워크플로우를 자동화하는 세 가지 강력한 커맨드를 통해 크게 향상됩니다:

### `/speckit.specify` 커맨드

이 커맨드는 간단한 기능 설명(사용자 프롬프트)을 자동 저장소 관리 기능을 갖춘 완전하고 구조화된 스펙으로 변환합니다:

1. **자동 기능 번호 부여**: 기존 스펙을 스캔하여 다음 기능 번호를 결정 (예: 001, 002, 003, …, 1000 - 3자리를 넘어가면 자동으로 확장)
2. **브랜치 생성**: 설명으로부터 의미론적인 브랜치 이름을 생성하고 자동으로 생성
3. **템플릿 기반 생성**: 기능 스펙 템플릿을 복사하고 요구 사항에 맞게 커스터마이즈
4. **디렉터리 구조**: 모든 관련 문서를 위한 적절한 `specs/[branch-name]/` 구조를 생성

### `/speckit.plan` 커맨드

기능 스펙이 존재하면, 이 커맨드는 포괄적인 구현 계획을 생성합니다:

1. **스펙 분석**: 기능 요구 사항, 사용자 스토리, 수용 기준을 읽고 이해함
2. **헌법 준수(Constitutional Compliance)**: 프로젝트 헌법 및 아키텍처 원칙과의 정렬을 보장함
3. **기술적 변환**: 비즈니스 요구 사항을 기술 아키텍처와 구현 세부 사항으로 변환함
4. **상세 문서화**: 데이터 모델, API 계약, 테스트 시나리오를 위한 지원 문서를 생성함
5. **퀵스타트 검증**: 핵심 검증 시나리오를 담은 퀵스타트 가이드를 만듦

### `/speckit.tasks` 커맨드

계획이 생성된 후, 이 커맨드는 계획과 관련 설계 문서를 분석하여 실행 가능한 작업 목록을 생성합니다:

1. **입력**: `plan.md`(필수)와, 존재하는 경우 `data-model.md`, `contracts/`, `research.md`를 읽음
2. **작업 도출**: 계약, 엔티티, 시나리오를 구체적인 작업으로 변환함
3. **병렬화**: 독립적인 작업을 `[P]`로 표시하고 안전한 병렬 그룹을 정리함
4. **출력**: Task 에이전트가 실행할 수 있도록 준비된 `tasks.md`를 기능 디렉터리에 작성함

### 예시: 채팅 기능 만들기

이 커맨드들이 전통적인 개발 워크플로우를 어떻게 변화시키는지 살펴보겠습니다:

**전통적인 접근 방식:**

```text
1. Write a PRD in a document (2-3 hours)
2. Create design documents (2-3 hours)
3. Set up project structure manually (30 minutes)
4. Write technical specifications (3-4 hours)
5. Create test plans (2 hours)
Total: ~12 hours of documentation work
```

**커맨드를 활용한 SDD 접근 방식:**

```bash
# Step 1: Create the feature specification (5 minutes)
/speckit.specify Real-time chat system with message history and user presence

# This automatically:
# - Creates branch "003-chat-system"
# - Generates specs/003-chat-system/spec.md
# - Populates it with structured requirements

# Step 2: Generate implementation plan (5 minutes)
/speckit.plan WebSocket for real-time messaging, PostgreSQL for history, Redis for presence

# Step 3: Generate executable tasks (5 minutes)
/speckit.tasks

# This automatically creates:
# - specs/003-chat-system/plan.md
# - specs/003-chat-system/research.md (WebSocket library comparisons)
# - specs/003-chat-system/data-model.md (Message and User schemas)
# - specs/003-chat-system/contracts/ (WebSocket events, REST endpoints)
# - specs/003-chat-system/quickstart.md (Key validation scenarios)
# - specs/003-chat-system/tasks.md (Task list derived from the plan)
```

15분 만에 다음을 갖추게 됩니다:

- 사용자 스토리와 수용 기준을 갖춘 완전한 기능 스펙
- 기술 선택과 그 근거를 담은 상세한 구현 계획
- 코드 생성을 위한 준비가 된 API 계약과 데이터 모델
- 자동화된 테스트와 수동 테스트 모두를 위한 포괄적인 테스트 시나리오
- 기능 브랜치에 적절히 버전 관리된 모든 문서

### 구조화된 자동화의 힘

이 커맨드들은 단지 시간을 절약하는 데 그치지 않습니다 - 일관성과 완전성을 강제합니다:

1. **잊혀지는 세부 사항 없음**: 템플릿은 비기능 요구 사항부터 에러 처리에 이르기까지 모든 측면이 고려되도록 보장함
2. **추적 가능한 결정**: 모든 기술 선택은 특정 요구 사항으로 거슬러 연결됨
3. **살아있는 문서**: 스펙은 코드를 생성하기 때문에 코드와 동기화된 상태를 유지함
4. **빠른 반복**: 요구 사항을 변경하고 며칠이 아니라 몇 분 만에 계획을 재생성함

이 커맨드들은 스펙을 정적인 문서가 아니라 실행 가능한 산출물로 취급함으로써 SDD 원칙을 구현합니다. 이는 스펙 작성 과정을 필요악에서 개발을 이끄는 원동력으로 변모시킵니다.

### 템플릿 기반 품질: 구조가 더 나은 결과를 위해 LLM을 제약하는 방식

이 커맨드들의 진정한 힘은 자동화뿐만 아니라, 템플릿이 LLM의 동작을 더 높은 품질의 스펙으로 이끄는 방식에 있습니다. 템플릿은 LLM의 출력을 생산적인 방향으로 제약하는 정교한 프롬프트 역할을 합니다:

#### 1. **섣부른 구현 세부 사항 방지**

기능 스펙 템플릿은 명시적으로 다음과 같이 지시합니다:

```text
- ✅ Focus on WHAT users need and WHY
- ❌ Avoid HOW to implement (no tech stack, APIs, code structure)
```

이 제약은 LLM이 적절한 추상화 수준을 유지하도록 강제합니다. LLM이 자연스럽게 "React와 Redux를 사용해 구현"으로 건너뛰려 할 때, 템플릿은 "사용자는 자신의 데이터에 대한 실시간 업데이트가 필요하다"에 집중하도록 유지시킵니다. 이러한 분리는 구현 기술이 변경되더라도 스펙이 안정적으로 유지되도록 보장합니다.

#### 2. **명시적인 불확실성 마커 강제**

두 템플릿 모두 `[NEEDS CLARIFICATION]` 마커의 사용을 의무화합니다:

```text
When creating this spec from a user prompt:
1. **Mark all ambiguities**: Use [NEEDS CLARIFICATION: specific question]
2. **Don't guess**: If the prompt doesn't specify something, mark it
```

이는 그럴듯하지만 잠재적으로 잘못된 가정을 하는 LLM의 흔한 행동을 방지합니다. "로그인 시스템"이 이메일/비밀번호 인증을 사용한다고 추측하는 대신, LLM은 이를 `[NEEDS CLARIFICATION: auth method not specified - email/password, SSO, OAuth?]`로 표시해야 합니다.

#### 3. **체크리스트를 통한 구조화된 사고**

템플릿에는 스펙을 위한 "유닛 테스트" 역할을 하는 포괄적인 체크리스트가 포함되어 있습니다:

```markdown
### Requirement Completeness

- [ ] No [NEEDS CLARIFICATION] markers remain
- [ ] Requirements are testable and unambiguous
- [ ] Success criteria are measurable
```

이러한 체크리스트는 LLM이 자신의 출력을 체계적으로 자체 검토하도록 강제하여, 그렇지 않으면 놓칠 수 있는 누락 사항을 잡아냅니다. 이는 LLM에게 품질 보증 프레임워크를 제공하는 것과 같습니다.

#### 4. **게이트를 통한 헌법 준수**

구현 계획 템플릿은 단계별 게이트를 통해 아키텍처 원칙을 강제합니다:

```markdown
### Phase -1: Pre-Implementation Gates

#### Simplicity Gate (Article VII)

- [ ] Using ≤3 projects?
- [ ] No future-proofing?

#### Anti-Abstraction Gate (Article VIII)

- [ ] Using framework directly?
- [ ] Single model representation?
```

이러한 게이트는 LLM이 모든 복잡성을 명시적으로 정당화하도록 만들어 과잉 엔지니어링을 방지합니다. 게이트를 통과하지 못하면, LLM은 "Complexity Tracking" 섹션에 그 이유를 문서화해야 하며, 이는 아키텍처 결정에 대한 책임성을 만들어 냅니다.

#### 5. **계층적 세부 정보 관리**

템플릿은 적절한 정보 아키텍처를 강제합니다:

```text
**IMPORTANT**: This implementation plan should remain high-level and readable.
Any code samples, detailed algorithms, or extensive technical specifications
must be placed in the appropriate `implementation-details/` file
```

이는 스펙이 읽을 수 없는 코드 덤프가 되어버리는 흔한 문제를 방지합니다. LLM은 복잡성을 별도의 파일로 추출하면서 메인 문서를 탐색 가능하게 유지함으로써, 적절한 세부 수준을 유지하는 법을 학습합니다.

#### 6. **테스트 우선 사고**

구현 템플릿은 테스트 우선 개발을 강제합니다:

```text
### File Creation Order
1. Create `contracts/` with API specifications
2. Create test files in order: contract → integration → e2e → unit
3. Create source files to make tests pass
```

이 순서 제약은 LLM이 구현에 앞서 테스트 가능성과 계약에 대해 먼저 생각하도록 보장하여, 더 견고하고 검증 가능한 스펙으로 이어집니다.

#### 7. **투기적인 기능 방지**

템플릿은 명시적으로 투기(speculation)를 억제합니다:

```text
- [ ] No speculative or "might need" features
- [ ] All phases have clear prerequisites and deliverables
```

이는 LLM이 구현을 복잡하게 만드는 "있으면 좋은" 기능을 추가하는 것을 막습니다. 모든 기능은 명확한 수용 기준을 갖춘 구체적인 사용자 스토리로 거슬러 추적되어야 합니다.

### 복합적인 효과

이러한 제약들은 함께 작용하여 다음과 같은 특성을 지닌 스펙을 만들어 냅니다:

- **완전함(Complete)**: 체크리스트가 아무것도 잊히지 않도록 보장함
- **명확함(Unambiguous)**: 강제된 명확화 마커가 불확실성을 부각시킴
- **테스트 가능함(Testable)**: 테스트 우선 사고가 프로세스에 내재되어 있음
- **유지 보수 가능함(Maintainable)**: 적절한 추상화 수준과 정보 계층 구조
- **구현 가능함(Implementable)**: 구체적인 산출물을 갖춘 명확한 단계

템플릿은 LLM을 창의적인 작가에서 규율 있는 스펙 엔지니어로 변화시켜, 그 역량을 일관되게 높은 품질의, 진정으로 개발을 이끄는 실행 가능한 스펙을 만들어 내는 방향으로 이끕니다.

## 헌법적 기반: 아키텍처 규율의 강제

SDD의 핵심에는 헌법(constitution) - 스펙이 코드가 되는 방식을 지배하는 불변의 원칙 집합 - 이 자리하고 있습니다. 헌법(`memory/constitution.md`)은 시스템의 아키텍처 DNA 역할을 하며, 생성된 모든 구현이 일관성, 단순성, 품질을 유지하도록 보장합니다.

### 개발의 아홉 가지 조항

헌법은 개발 프로세스의 모든 측면을 형성하는 아홉 가지 조항을 정의합니다:

#### 제1조: 라이브러리 우선 원칙(Library-First Principle)

모든 기능은 예외 없이 독립형 라이브러리로서 존재를 시작해야 합니다. 이는 처음부터 모듈식 설계를 강제합니다:

```text
Every feature in Specify MUST begin its existence as a standalone library.
No feature shall be implemented directly within application code without
first being abstracted into a reusable library component.
```

이 원칙은 스펙이 하나의 거대한 애플리케이션이 아니라 모듈화되고 재사용 가능한 코드를 생성하도록 보장합니다. LLM이 구현 계획을 생성할 때, 명확한 경계와 최소한의 의존성을 가진 라이브러리로 기능을 구조화해야 합니다.

#### 제2조: CLI 인터페이스 의무화(CLI Interface Mandate)

모든 라이브러리는 명령줄 인터페이스를 통해 기능을 노출해야 합니다:

```text
All CLI interfaces MUST:
- Accept text as input (via stdin, arguments, or files)
- Produce text as output (via stdout)
- Support JSON format for structured data exchange
```

이는 관찰 가능성(observability)과 테스트 가능성을 강제합니다. LLM은 불투명한 클래스 안에 기능을 숨길 수 없습니다 - 모든 것이 텍스트 기반 인터페이스를 통해 접근 가능하고 검증 가능해야 합니다.

#### 제3조: 테스트 우선 명령(Test-First Imperative)

가장 혁신적인 조항 - 테스트 없이는 코드도 없습니다:

```text
This is NON-NEGOTIABLE: All implementation MUST follow strict Test-Driven Development.
No implementation code shall be written before:
1. Unit tests are written
2. Tests are validated and approved by the user
3. Tests are confirmed to FAIL (Red phase)
```

이는 전통적인 AI 코드 생성을 완전히 뒤집습니다. 코드를 생성하고 작동하기를 바라는 대신, LLM은 먼저 동작을 정의하는 포괄적인 테스트를 생성하고, 승인을 받은 다음에야 구현을 생성해야 합니다.

#### 제4조, 제5조, 제6조: 프로젝트가 정의하는 거버넌스

제4조, 제5조, 제6조는 Spec Kit이 규정하는 것이 아니라 각 프로젝트의 헌법에 의해 의도적으로 정의됩니다. 헌법 템플릿은 플레이스홀더 슬롯과 통합 테스트, 관찰 가능성, 버전 관리, 파괴적 변경(breaking changes) 같은 예시 관심사를 제공하지만, 팀은 이러한 플레이스홀더를 자신의 시스템과 조직에 맞는 원칙으로 대체합니다.

이는 아홉 가지 조항 구조를 안정적으로 유지하면서도 각 프로젝트가 자신만의 협상 불가능한 표준을 인코딩할 수 있게 해 줍니다. 어떤 프로젝트에서는 제4조가 보안과 접근 경계를 다룰 수 있고, 다른 프로젝트에서는 통합 테스트 요구 사항을 정의할 수 있습니다. `/speckit.analyze` 커맨드는 프로젝트 내의 구체적인 헌법을 평가하므로, 이러한 프로젝트 정의 조항들도 내장 예시들과 마찬가지로 준수 검사에 참여합니다.

#### 제7조와 제8조: 단순성과 반(反)추상화

이 짝을 이루는 조항들은 과잉 엔지니어링에 맞섭니다:

```text
Section 7.3: Minimal Project Structure
- Maximum 3 projects for initial implementation
- Additional projects require documented justification

Section 8.1: Framework Trust
- Use framework features directly rather than wrapping them
```

LLM이 자연스럽게 정교한 추상화를 만들려고 할 때, 이 조항들은 모든 복잡성의 계층을 정당화하도록 강제합니다. 구현 계획 템플릿의 "Phase -1 Gates"는 이러한 원칙을 직접적으로 강제합니다.

#### 제9조: 통합 우선 테스트(Integration-First Testing)

격리된 유닛 테스트보다 실제 환경에서의 테스트를 우선시합니다:

```text
Tests MUST use realistic environments:
- Prefer real databases over mocks
- Use actual service instances over stubs
- Contract tests mandatory before implementation
```

이는 생성된 코드가 이론상으로만이 아니라 실제로도 작동하도록 보장합니다.

### 템플릿을 통한 헌법 강제

구현 계획 템플릿은 구체적인 체크포인트를 통해 이러한 조항들을 실행 가능하게 만듭니다:

```markdown
### Phase -1: Pre-Implementation Gates

#### Simplicity Gate (Article VII)

- [ ] Using ≤3 projects?
- [ ] No future-proofing?

#### Anti-Abstraction Gate (Article VIII)

- [ ] Using framework directly?
- [ ] Single model representation?

#### Integration-First Gate (Article IX)

- [ ] Contracts defined?
- [ ] Contract tests written?
```

이러한 게이트는 아키텍처 원칙에 대한 컴파일 타임 검사와 같은 역할을 합니다. LLM은 게이트를 통과하거나 "Complexity Tracking" 섹션에 정당화된 예외 사항을 문서화하지 않고서는 진행할 수 없습니다.

### 불변 원칙의 힘

헌법의 힘은 그 불변성에 있습니다. 구현 세부 사항은 진화할 수 있지만, 핵심 원칙은 변하지 않습니다. 이는 다음을 제공합니다:

1. **시간에 걸친 일관성**: 오늘 생성된 코드는 내년에 생성될 코드와 동일한 원칙을 따름
2. **LLM 간 일관성**: 서로 다른 AI 모델이 아키텍처적으로 호환되는 코드를 생성함
3. **아키텍처 무결성**: 모든 기능이 시스템 설계를 저해하는 것이 아니라 강화함
4. **품질 보장**: 테스트 우선, 라이브러리 우선, 단순성 원칙이 유지 보수 가능한 코드를 보장함

### 헌법의 진화

원칙은 불변이지만, 그 적용 방식은 진화할 수 있습니다:

```text
Section 4.2: Amendment Process
Modifications to this constitution require:
- Explicit documentation of the rationale for change
- Review and approval by project maintainers
- Backwards compatibility assessment
```

이는 방법론이 안정성을 유지하면서도 학습하고 개선될 수 있게 해 줍니다. 헌법은 날짜가 기록된 수정 사항을 통해 스스로의 진화를 보여주며, 원칙이 실제 경험을 바탕으로 어떻게 다듬어질 수 있는지를 보여줍니다.

### 규칙을 넘어서: 개발 철학

헌법은 단순한 규칙집이 아니라 - LLM이 코드 생성에 대해 사고하는 방식을 형성하는 철학입니다:

- **불투명함보다 관찰 가능성을**: 모든 것은 CLI 인터페이스를 통해 검사 가능해야 함
- **영리함보다 단순함을**: 단순하게 시작하고, 필요성이 입증되었을 때만 복잡성을 추가함
- **고립보다 통합을**: 인위적인 환경이 아니라 실제 환경에서 테스트함
- **모놀리스보다 모듈성을**: 모든 기능은 명확한 경계를 가진 라이브러리임

이러한 원칙을 스펙 작성과 계획 수립 과정에 내재시킴으로써, SDD는 생성된 코드가 단지 작동하는 것을 넘어 - 유지 보수 가능하고, 테스트 가능하며, 아키텍처적으로 견고하도록 보장합니다. 헌법은 AI를 코드 생성기에서 시스템 설계 원칙을 존중하고 강화하는 아키텍처 파트너로 변모시킵니다.

## 변화

이는 개발자를 대체하거나 창의성을 자동화하는 것에 관한 것이 아닙니다. 이는 기계적인 변환을 자동화함으로써 인간의 역량을 증폭시키는 것에 관한 것입니다. 이는 스펙, 리서치, 코드가 함께 진화하는 긴밀한 피드백 루프를 만드는 것에 관한 것이며, 각 반복은 더 깊은 이해와 의도와 구현 사이의 더 나은 정렬을 가져옵니다.

소프트웨어 개발은 의도와 구현 사이의 정렬을 유지하기 위한 더 나은 도구를 필요로 합니다. SDD는 단순히 코드를 안내하는 것이 아니라 코드를 생성하는 실행 가능한 스펙을 통해 이러한 정렬을 달성하는 방법론을 제공합니다.
