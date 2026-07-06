# Spec Kit - February 2026 Newsletter

이번 호는 2026년 2월 Spec Kit의 활동을 다룹니다. 이번 달에는 v0.1.7부터 v0.1.13까지
릴리스되어, 버그 수정과 함께 이중 카탈로그 확장 시스템 및 추가 에이전트 통합과 같은
기능이 추가되었습니다. 커뮤니티 활동으로는 블로그 게시물, 튜토리얼, 밋업 세션이
있었습니다. 카테고리 요약은 아래 표에, 세부 내용은 그 뒤에 이어집니다.

| **Spec Kit Core (Feb 2026)** | **Community & Content** | **Roadmap & Next** |
| --- | --- | --- |
| **v0.1.7**부터 **v0.1.13**까지 릴리스되어 버그 수정과 기능이 추가되었으며, 여기에는 **이중 카탈로그 확장 시스템**과 새로운 에이전트 통합이 포함됩니다. 300건 이상의 이슈가 종료되었습니다(총 약 800건 중). 저장소는 71k 스타, 6.4k 포크에 도달했습니다. [\[github.com\]](https://github.com/github/spec-kit/releases) [\[github.com\]](https://github.com/github/spec-kit/issues) [\[rywalker.com\]](https://rywalker.com/research/github-spec-kit) | Eduardo Luz가 SDD와 Spec Kit에 대한 LinkedIn 기사를 게시했습니다 [\[linkedin.com\]](https://www.linkedin.com/pulse/specification-driven-development-sdd-github-spec-kit-elevating-luz-tojmc?tl=en). Erick Matsen은 Spec Kit으로 생물정보학 파이프라인을 구축하는 과정을 블로그에 올렸습니다 [\[matsen.fredhutch.org\]](https://matsen.fredhutch.org/general/2026/02/10/spec-kit-walkthrough.html). Microsoft MVP인 [Eric Boyd](https://ericboyd.com/)(동명이인인 Microsoft AI Platform VP와는 다른 인물)가 Cleveland .NET User Group에서 발표했습니다 [\[ericboyd.com\]](https://ericboyd.com/events/cleveland-csharp-user-group-february-25-2026-spec-driven-development-sdd-github-spec-kit). | **v0.2.0**이 3월 초에 릴리스되어 2월의 작업을 통합했습니다. Jira와 Azure DevOps용 확장, 커뮤니티 플러그인 지원, Tabnine CLI와 Kiro CLI용 에이전트가 추가되었습니다 [\[github.com\]](https://github.com/github/spec-kit/releases). 향후 작업에는 스펙 라이프사이클 관리와 안정적인 1.0 릴리스를 향한 진전이 포함됩니다 [\[martinfowler.com\]](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html). |

***

## Spec Kit 프로젝트 업데이트

Spec Kit은 2월 동안 **v0.1.7**부터 **v0.1.13**까지의 버전을 릴리스했습니다. 0.1.7
버전(2월 초)은 새로 도입된 **이중 카탈로그 확장 시스템**에 대한 문서를 갱신했으며,
이는 코어와 커뮤니티 확장 카탈로그가 공존할 수 있도록 합니다. 이후의 패치(0.1.8,
0.1.9 등)는 GitHub Actions 버전과 같은 의존성을 업데이트하고 사소한 문제를
해결했습니다. **v0.1.10**은 생성된 파일에서 YAML 프론트매터 처리를 수정했습니다.
2월 말까지 **v0.1.12**와 **v0.1.13**이 다음 버전 상향을 준비하며 추가 수정 사항과
함께 릴리스되었습니다. [\[github.com\]](https://github.com/github/spec-kit/releases)

주요 아키텍처 추가 사항은 서드파티 애드온을 위한 별도의 "core"와 "community" 확장
카탈로그를 가진 **모듈식 확장 시스템**이었습니다. 이번 달에는 이슈 트래커 통합을
위한 **Jira 확장**, **Azure DevOps 확장**, 코드 리뷰·회고 문서화·CI/CD 동기화를
위한 유틸리티 확장을 포함해 여러 커뮤니티 기여 확장이 병합되었습니다. 예정된 0.2.0
릴리스 변경 로그에는 확장 추가와 **다중 에이전트 카탈로그 동시 지원**을 포함하여
2월의 12건 이상의 변경 사항이 나열되어 있습니다. [\[github.com\]](https://github.com/github/spec-kit/releases)

2월 말까지 **GitHub에서 330건 이상의 이슈/기능 요청이 종료**되었습니다(지금까지
제기된 약 870건 중). 외부 기여자들이 2월 말에 병합된 **Tabnine CLI 지원**을
포함한 pull request를 제출했습니다. 저장소는 약 71k 스타에 도달했고 6,000
포크를 넘어섰습니다. [\[github.com\]](https://github.com/github/spec-kit/issues)
[\[github.com\]](https://github.com/github/spec-kit/releases)
[\[rywalker.com\]](https://rywalker.com/research/github-spec-kit)

안정성 측면에서, 2월의 작업은 핵심 워크플로를 다지고 명세·계획·작업 생성 명령어의
엣지 케이스 버그를 수정하는 데 집중되었습니다. 팀은 파일 처리 문제(예: 출력
파일이 생성/추가되는 방식을 명확히 하는 것)를 해결하고 자동화된 릴리스 파이프라인의
신뢰성을 개선했습니다. 프로젝트는 또한 지원 에이전트 목록에 **Kiro CLI**를 추가하고
Cursor와 Code Interpreter를 위한 통합 스크립트를 업데이트하여, 지원되는 AI 코딩
어시스턴트 총 수를 20개 이상으로 늘렸습니다.
[\[github.com\]](https://github.com/github/spec-kit/releases)
[\[github.com\]](https://github.com/github/spec-kit)

## 커뮤니티와 콘텐츠

**Eduardo Luz**는 2월 15일에 *"Specification Driven Development (SDD) and the
GitHub Spec Kit: Elevating Software Engineering"*이라는 제목의 LinkedIn 기사를
게시했습니다. 이 글은 시니어 엔지니어로서의 경험을 바탕으로 기술 부채와 일관성
없는 설계의 흔한 원인, 그리고 SDD가 이를 어떻게 해결하는지 설명합니다. Spec
Kit의 **4계층 접근 방식**(Constitution, Design, Tasks, Implementation)을
살펴보고, 명세를 진실의 원천으로 다루는 것에 대해 논합니다. 이 게시물은 스펙
기반 워크플로를 통해 오해와 재작업을 줄이는 것에 대해 LinkedIn의 소프트웨어
아키텍트들 사이에서 논의를 촉발했습니다.
[\[linkedin.com\]](https://www.linkedin.com/pulse/specification-driven-development-sdd-github-spec-kit-elevating-luz-tojmc?tl=en)

**Erick Matsen**(Fred Hutchinson Cancer Center)은 2월 10일에 *"Spec-Driven
Development with spec-kit"*이라는 제목의 상세한 안내 글을 게시했습니다. 그는
Spec Kit의 워크플로(`speckit.constitution`부터 `speckit.implement`까지)를 사용해
하루 만에 **생물정보학 파이프라인**을 구축한 과정을 설명합니다. 이 게시물에는
명령어 출력과, 도메인별 요구 사항을 추가하기 위해 명세를 다듬는 등 진행 과정에서
내린 결정에 대한 메모가 포함되어 있습니다. 그는 이렇게 적었습니다: "이 접근
방식을 정말로 추천합니다. 소프트웨어 개발이 마땅히 이래야 하는 방식이라는
느낌이 듭니다."
[\[matsen.fredhutch.org\]](https://matsen.fredhutch.org/general/2026/02/10/spec-kit-walkthrough.html)
[\[github.com\]](https://github.com/mnriem/spec-kit-dotnet-cli-demo)

이번 달에는 다른 여러 튜토리얼과 가이드도 등장했습니다. *IntuitionLabs*의 기사
(2월 21일 업데이트)는 SDD의 철학과 4단계 워크플로에 대한 예시를 포함한 안내를
제공했습니다. Ry Walker의 글(2월 22일)은 Spec Kit의 주요 특징을 요약하며,
에이전트 불가지론적 설계와 71k 스타 수치를 언급했습니다. 2025년 말에 작성된
Microsoft의 개발자 블로그 게시물(Den Delimarsky의 *"Diving Into Spec-Driven
Development with GitHub Spec Kit"*)은 계속해서 신규 사용자들 사이에서
회자되었습니다. [\[intuitionlabs.ai\]](https://intuitionlabs.ai/articles/spec-driven-development-spec-kit)
[\[rywalker.com\]](https://rywalker.com/research/github-spec-kit)

**2월 25일**, Cleveland C# .NET User Group은 *"Spec Driven Development with
GitHub Spec Kit"*이라는 제목의 세션을 개최했습니다. 이 발표는 Microsoft MVP인
**[Eric Boyd](https://ericboyd.com/)**(Cleveland 기반 .NET 개발자; 동명이인인
Microsoft AI Platform VP와는 다른 인물)가 진행했습니다. Boyd는 명세가 AI 코딩
어시스턴트의 출력을 어떻게 변화시키는지, 여러 사이클에 걸쳐 명세를 반복하고
다듬는 패턴, 임기응변식 프롬프팅에서 반복 가능한 스펙 기반 워크플로로 전환하는
방법을 다뤘습니다. GDG Madison을 포함한 다른 그룹들도 2월 말과 3월 초에 스펙
기반 개발에 관한 세션을 예정했습니다.
[\[ericboyd.com\]](https://ericboyd.com/events/cleveland-csharp-user-group-february-25-2026-spec-driven-development-sdd-github-spec-kit)

GitHub에서는 **Spec Kit Discussions 포럼**에서 설치 문제 해결, Spec Kit의 브랜치
모델로 다중 기능 프로젝트를 다루는 방법, 기능 제안 등에 관한 활동이 있었습니다.
한 스레드는 Spec Kit이 각 스펙을 기능 브랜치에 묶인 단기 산출물로 취급하는
방식에 대해 논의했으며, 이는 장기적으로 지속되는 "spec of record" 사용 사례에
대한 향후 지원 논의로 이어졌습니다.
[\[martinfowler.com\]](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html)

## SDD 생태계

다른 스펙 기반 개발 도구들도 2월에 활발한 움직임을 보였습니다.

AWS **Kiro**는 2월 18일에 두 가지 새로운 스펙 워크플로와 함께 버전 0.10을
릴리스했습니다: 아키텍처/의사코드에서 시작하여 요구 사항을 도출하는 **Design-First**
모드와, 근본 원인 분석을 통해 `bugfix.md` 스펙 파일을 생성하는 구조화된 **Bugfix**
모드입니다. Kiro는 또한 AI가 생성한 변경 사항에 대한 청크 단위 코드 리뷰와,
커스텀 자동화를 위한 pre/post 작업 훅을 추가했습니다. AWS는 2월 17일에 정부
컴플라이언스 사용 사례를 위해 Kiro를 GovCloud 리전으로 확장했습니다.
[\[kiro.dev\]](https://kiro.dev/changelog/)

**OpenSpec**(Fission AI 제공)은 경량 SDD 프레임워크로, 약 29.3k 스타와 거의 2k
포크에 도달했습니다. 커뮤니티는 이번 달에 *"Spec-Driven Development Made Easy:
A Practical Guide with OpenSpec"*을 포함한 가이드와 비교 글을 게시했습니다.
OpenSpec은 단순성과 유연성을 강조하며, YAML 설정을 통해 여러 AI 코딩 어시스턴트와
통합됩니다.

**Tessl**은 비공개 베타 상태를 유지했습니다. Thoughtworks의 작가 Birgitta
Boeckeler가 설명한 바에 따르면, Tessl은 명세가 장기적으로 유지되고 코드 파일을
1:1로 직접 생성하는 **spec-as-source** 모델을 추구하며, 생성된 코드는 "편집
금지"로 표시됩니다. 이는 기능/브랜치당 스펙을 생성하는 Spec Kit의 현재 접근
방식과 대조됩니다.
[\[martinfowler.com\]](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html)

**arXiv 프리프린트**(2026년 1월)는 SDD 구현을 세 가지 수준으로 분류했습니다:
*spec-first*, *spec-anchored*, *spec-as-source*. Spec Kit은 spec-anchored의
요소를 일부 가진, 주로 spec-first에 해당하는 것으로 확인되었습니다. 기술
매체는 *Vibe Coding*의 "GitHub Spec Kit Review (2026)"와, AI 지원 SDD가
전통적인 Waterfall보다 더 반복적이라고 결론지은 *"Putting Spec Kit Through
Its Paces: Radical Idea or Reinvented Waterfall?"*이라는 제목의 블로그 게시물을
포함한 리뷰를 게시했습니다.
[\[intuitionlabs.ai\]](https://intuitionlabs.ai/articles/spec-driven-development-spec-kit)
[\[martinfowler.com\]](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html)

## 로드맵

**v0.2.0**은 2026년 3월 10일에 릴리스되어 이번 달의 작업을 통합했습니다. 여기에는
새로운 확장(Jira, Azure DevOps, review, sync), 다중 확장 카탈로그와 커뮤니티
플러그인 지원, 추가 에이전트 통합(Tabnine CLI, Kiro CLI)이 포함됩니다.
[\[github.com\]](https://github.com/github/spec-kit/releases)

향후 개발을 위해 논의 중이거나 진행 중인 영역:

- **스펙 라이프사이클 관리** -- 단일 기능 브랜치에 묶이는 대신 여러 반복에 걸쳐
  진화할 수 있는, 더 오래 지속되는 명세를 지원합니다. 사용자들은 GitHub
  Discussions에서 이를 제기했으며, "spec-anchored" 개발이라는 개념이 검토 중입니다.
  [\[martinfowler.com\]](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html)
- **CI/CD 통합** -- Spec Kit 검증(예: `speckit.checklist` 또는 `speckit.verify`)을
  pull request 워크플로와 프로젝트 관리 도구에 통합합니다. 2월의 Jira 및 Azure
  DevOps 확장이 이 방향으로의 한 걸음입니다. [\[github.com\]](https://github.com/github/spec-kit/releases)
- **지속적인 에이전트 지원** -- 새로운 AI 코딩 어시스턴트가 등장함에 따라 통합을
  추가합니다. 프로젝트는 현재 20개 이상의 에이전트를 지원하며, 가능해지는 대로
  새로운 것(Kiro CLI, Tabnine CLI)을 계속 추가해 왔습니다. [\[github.com\]](https://github.com/github/spec-kit)
- **커뮤니티 생태계** -- 개방형 확장 모델을 통해 외부 기여자들이 직접 기능을
  추가할 수 있습니다. 2월의 Jira와 Azure DevOps 플러그인은 커뮤니티가 기여한
  것입니다. Spec Kit README는 이제 .NET, Spring Boot 등 다른 스택에 대한
  커뮤니티 안내 데모로 연결됩니다. [\[github.com\]](https://github.com/github/spec-kit)
