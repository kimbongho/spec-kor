# Spec Kit - March 2026 Newsletter

이번 호는 2026년 3월 Spec Kit의 활동을 다룹니다. 아홉 건의 릴리스(v0.2.0부터
v0.4.3까지)가 있었으며, 플러그형 프리셋 시스템, 에어갭 배포, 자동 스킬 등록,
7개의 새로운 AI 에이전트 통합이 도입되었습니다. 커뮤니티 확장 카탈로그는 20건을
넘어섰고, 독립적인 안내 글과 블로그 게시물이 늘어났으며, 업계 보도는 "바이브
코딩"이 죽었는지에 대해 논쟁했습니다. 요약은 아래 표에, 세부 내용은 그 뒤에
이어집니다.

| **Spec Kit Core (Mar 2026)** | **Community & Content** | **SDD Ecosystem & Next** |
| --- | --- | --- |
| 아홉 건의 릴리스에 주요 기능이 포함되었습니다: 다중 카탈로그 확장, 플러그형 프리셋, 에어갭 배포, 확장 스킬 자동 등록. 7개의 새로운 에이전트가 추가되었습니다. 저장소는 약 71k에서 **82,616 스타**로 성장했습니다. [\[github.com\]](https://github.com/github/spec-kit/releases) | Tiago Valverde, Alfredo Perez, Sergey Golubev의 안내 글. 20개 이상의 커뮤니티 확장. Spec Kit Assistant VS Code 확장이 Community Friend로 인정받았습니다. Microsoft Learn 교육 모듈이 제공되기 시작했습니다. | ByteIota는 AWS가 SDD를 새로운 표준으로 밀어붙이고 있다고 보도했습니다. Augment Code는 Spec Kit과 Intent를 비교하는 글을 게시했습니다. 경쟁 도구들은 오케스트레이션 깊이와 살아있는 명세(living specs)로 차별화하며, Spec Kit은 에이전트 폭과 이식성에서 앞서 있습니다. |

***

## Spec Kit 프로젝트 업데이트

### 릴리스 개요

**v0.2.0**(3월 10일)은 **동시 다중 카탈로그 지원**과 함께 이번 달을 열었으며,
이는 코어와 커뮤니티 확장 카탈로그를 동시에 사용할 수 있게 합니다. **Tabnine
CLI**와 **Kimi Code CLI** 에이전트, 4개의 커뮤니티 확장(Understanding, Ralph,
Review, Fleet Orchestrator), `.extensionignore` 지원이 추가되었습니다. 패치
**v0.2.1**은 깨진 퀵스타트 링크를 수정하고 카탈로그 CLI 도움말을 추가했습니다.
[\[github.com\]](https://github.com/github/spec-kit/releases)

**v0.3.0**(3월 중순)은 카탈로그, 리졸버, 스킬 전파 기능을 갖춘 **플러그형 프리셋
시스템**을 제공했습니다. Presets는 팀이 우선순위 기반 스태킹을 사용하여 기본
템플릿을 자체 규약으로 오버라이드할 수 있게 합니다. 이 릴리스는 또한 확장을
테스트하기 위한 **/selftest.extension**, **Mistral Vibe CLI**를 추가하고,
**Qwen Code CLI**를 TOML에서 Markdown으로 마이그레이션했으며, 셸 인젝션에 대비해
bash 스크립트를 강화했습니다. 새로운 커뮤니티 확장으로는 DocGuard CDD, Archive
& Reconcile, specify-status, specify-doctor가 있었습니다.
[\[github.com\]](https://github.com/github/spec-kit/releases)

**v0.3.1**은 전/후 훅 이벤트, `settings.json`을 위한 JSONC 딥 머지, **Trae IDE**
에이전트를 추가했습니다. **v0.3.2**는 **Junie**, **iFlow CLI**, **Pi Coding
Agent**와 프리셋 제출 템플릿, Extension Comparison Guide를 추가했습니다.
커뮤니티 확장도 계속 등장했습니다: verify-tasks, conduct, cognitive-squad,
speckit-utils, spec-kit-iterate, spec-kit-learn.
[\[github.com\]](https://github.com/github/spec-kit/releases)

**v0.4.0**(3월 말)은 **확장 스킬 자동 등록**을 도입했습니다 — 설치된 확장의
명령어가 이제 자동으로 에이전트 스킬로 노출됩니다. 이 릴리스는 또한 CLI wheel에
코어 템플릿을 내장하여 **에어갭/오프라인 배포**를 제공했고, 타임스탬프 기반
브랜치 이름 지정을 추가했습니다. [\[github.com\]](https://github.com/github/spec-kit/releases)

세 건의 패치가 이번 달을 마무리했습니다. **v0.4.1**은 스펙 템플릿에서 누락된
Assumptions 섹션을 수정하고 저장소 루트 감지를 개선했습니다. **v0.4.2**는
AIDE, Extensify, Presetify를 커뮤니티 카탈로그에 추가하고, 커뮤니티 확장 테이블을
메인 README로 옮겼으며, **Spec Kit Assistant VS Code 확장**을 Community
Friend로 인정했습니다. **v0.4.3**은 스킬 이름 규약을 통일하고 **PowerShell 5.1
호환성**을 복원했습니다. [\[github.com\]](https://github.com/github/spec-kit/releases)

### 버그 수정 및 보안 강화

가장 중요한 수정은 위생 처리되지 않은 git 브랜치 이름과 환경 변수로 인한 잠재적
취약점을 해결하는 bash 스크립트의 **셸 인젝션 강화**였습니다. 그 밖의 수정으로는
일관된 순서를 위한 **전역 브랜치 번호 지정**으로의 전환, git checkout 예외 억제
및 fetch stdout 유출 방지, JSON 제어 문자의 올바른 인코딩, 명시적인 PowerShell
위치 인자 바인딩 추가가 있었습니다. [\[github.com\]](https://github.com/github/spec-kit/releases)

### 확장 생태계

3월 말까지 Spec Kit을 위한 **20개 이상의 커뮤니티 확장**이 만들어졌습니다.
Thulasi Rajasekaran의 LinkedIn 기사 *"The Feature That Turns Spec Kit Into a
Platform"*은 눈에 띄는 사례들을 조명했습니다: **Conduct**(컨텍스트 오염을
피하기 위해 서브 에이전트를 통해 SDD 단계를 오케스트레이션), **Verify Tasks**
("phantom completions" — 실제 코드 없이 완료로 표시된 작업을 포착), **Understanding**
(IEEE/ISO 표준에 기반한 명세 대비 31개 품질 지표), **Jira 및 Azure DevOps
통합**. [\[linkedin.com\]](https://www.linkedin.com/pulse/feature-turns-spec-kit-platform-extensions-presets-rajasekaran-3ejgc)

Rajasekaran은 프리셋의 진정한 의의는 이것이 가능하게 하는 것에 있다고 주장했습니다:
"User Stories"를 해적 말투의 "Crew Tales"로 바꾸는 것과 동일한 메커니즘이
컴플라이언스 요구 사항을 강제하고, 필수 위협 모델 섹션을 추가하거나, 구현 작업
전에 테스트 작업을 요구할 수 있습니다. 조직은 커스텀 카탈로그 URL을 호스팅하여
사용 가능한 확장을 큐레이션할 수 있습니다.
[\[linkedin.com\]](https://www.linkedin.com/pulse/feature-turns-spec-kit-platform-extensions-presets-rajasekaran-3ejgc)

## 커뮤니티와 콘텐츠

### 개발자 안내 글과 블로그 게시물

3월에는 개발자들이 실제로 SDD를 탐구하면서 독립적인 콘텐츠가 물결처럼
쏟아졌습니다.

**Tiago Valverde**는 3월 14일에 *"Spec-Driven Development in Practice: A
Walkthrough with Spec Kit"*을 게시했습니다. 그는 Spec Kit의 전체 워크플로를
사용해 Instagram 스타일의 사진 벽화(photo mural) 기능을 구축하는 과정을
문서화하며, 이를 이전의 임기응변식 프롬프팅과 대비합니다: Claude에 직접
프롬프트를 주는 것은 작은 변경에는 효과가 있었지만, 복잡한 작업에서는 범위
확산, 뒤늦게 발견되는 모호한 요구 사항, 남겨진 산출물이 없는 문제로 이어졌습니다.
Valverde는 초기 프롬프트를 구체적으로 작성할 것, `spec.md`를 즉시 검토할 것을
권장하며, clarify 단계가 특히 유용하다고 강조합니다. 3월 8일에는 더 짧은
동반 글인 *"The Shift from Vibe Coding to Spec-Driven Development"*가 게시되었습니다.
[\[tiagovalverde.com\]](https://www.tiagovalverde.com/posts/spec-driven-development-in-practice-a-walkthrough-with-spec-kit)

**Alfredo Perez**는 3월 21일에 *"Build Your Own SDD Workflow"*를 게시하며,
의도적으로 반대되는 접근 방식을 취했습니다. 그는 원칙적으로 SDD를 칭찬하지만,
전체 7단계 워크플로가 작은 작업에는 너무 많은 격식을 수반한다고 주장합니다.
그의 해결책은 constitution, clarify, review를 제거하고 **SpecKit Companion**
VS Code 확장에 연결된, `specify → plan → tasks → implement`로 이루어진 경량
**4단계 커스텀 워크플로**입니다. 이 글은 중요한 트레이드오프를 강조합니다:
완전한 엄격함 대 경량 채택. Perez는 또한 3월 25일 **Angular Community Meetup**
에서 이 워크플로를 발표했습니다.
[\[alfredo-perez.dev\]](https://www.alfredo-perez.dev/blog/2026-03-21-build-your-own-sdd-workflow)

prodfeat.ai의 **Sergey Golubev**는 3월 17일에 *"20+ SDD Frameworks: A Catalog
for AI Development"*를 게시했습니다. 이 카탈로그는 **6개 카테고리에 걸친 20개
이상의 프레임워크**를 정리하며, **BMAD-METHOD**(약 41k 스타, AI 역할로 애자일
팀을 시뮬레이션), **QuintCode + FPF**(5단계 ADI Cycle을 통해 결정 근거를
보존), **cc-sdd**(약 2.9k 스타, 8개 도구를 위한 강제 SDD 워크플로)를 조명합니다.
Golubev는 3단계 성숙도 모델을 제시합니다: *Spec-First*(작업당 스펙, 이후 폐기),
*Spec-Anchored*(살아있는 문서), *Spec-as-Source*(스펙이 유일한 산출물). 그의
결론: "SDD는 유행이 아닙니다… AI 에이전트는 작업이 잘 정의되어 있을 때 좋은
코드를 생성합니다. 스펙이 없다면 — 주사위를 굴리는 것과 같습니다."
[\[prodfeat.ai\]](https://www.prodfeat.ai/en/blog/2026-03-17-sdd-frameworks-catalog)

### 커뮤니티 도구와 문서

**Spec Kit Assistant VS Code 확장**은 Community Friend로 공식 인정되어 README에
추가되었습니다. README는 재구성되었습니다: 커뮤니티 확장 테이블이 메인 페이지로
옮겨져 발견 가능성이 높아졌고, 커뮤니티 프리셋 섹션이 추가되었으며, 게시 가이드에
Category와 Effect 열이 추가되었습니다. 새로운 안내 글로는 Java 브라운필드,
Go/React 브라운필드 대시보드, Spring Boot 해적 말투 프리셋 데모가 있었습니다.
[\[github.com\]](https://github.com/github/spec-kit/releases)

주목할 만한 커뮤니티 프로젝트가 등장했습니다: iandeherdt의 **speckit-pipeline**
— Spec Kit 위에 구축된 파이프라인으로, **디자인 루프**(브라우저에서 반복하는
designer + critic 에이전트)와 **빌드 루프**(인수 기준 대비 검증하는 developer
+ evaluator 에이전트)를 갖추고 있습니다. 열려 있는 이슈(#1966)는 내장 파이프라인
명령어를 요청하고 있으며, 이는 이 패턴이 결국 코어에 도달할 수 있음을
시사합니다.

공개 **Microsoft Learn** 교육 모듈인 *"Implement Spec-Driven Development
using the GitHub Spec Kit"*(3시간, 13개 단원)은 엔터프라이즈 개발자를 위한
온보딩 경로를 제공했습니다.

## SDD 생태계 및 업계 동향

### "바이브 코딩은 죽었다" 서사

*ByteIota*는 3월 20일에 *"Spec-Driven Development Kills 'Vibe Coding'"*을
게시하며, AWS가 SDD를 새로운 표준으로 밀어붙이고 있다고 보도했습니다. 주요
주장: 초기 도구 프리뷰에서 10만 명 이상의 개발자가 SDD 접근 방식을 채택하고
있다는 것, AWS가 Kiro IDE를 사용해 2주짜리 기능을 이틀 만에 완료하는 것을
시연했다는 것, WEF 연구에 따르면 개발자의 65%가 2026년에 자신의 역할이
스펙 우선 워크플로 쪽으로 이동할 것으로 예상한다는 것입니다.
[\[byteiota.com\]](https://byteiota.com/spec-driven-development-kills-vibe-coding-march-2026/)

비판도 동등한 지면을 받았습니다. *Marmelab*은 SDD를 "Agile이 해결하고자 했던
바로 그 실수"라고 불렀습니다. *Isoform*의 통제된 테스트에서는 SDD가 689줄에
33분이 걸린 반면 반복적 프롬프팅은 8분이 걸렸으며, 측정 가능한 품질 개선은
없었습니다. 새롭게 떠오르는 합의는 하이브리드를 선호하는 것이었습니다 — 한
Red Hat 개발자는 이를 이렇게 요약했습니다: "탐색에는 바이브를 사용하고, 구축에는
명세를 사용하라." 그 밖의 독립적인 글은 Shimon Ifrah, Raul Proenza(Cox
Automotive), CGI, Vishal Mysore로부터 나왔습니다. ByteIota는 또한 충분히
논의되지 않은 우려를 제기했습니다: 명세가 코딩을 대체한다면, 주니어들은
좋은 명세를 작성하거나 AI가 생성한 코드를 검토할 판단력을 어떻게 기를 것인가?
[\[byteiota.com\]](https://byteiota.com/spec-driven-development-kills-vibe-coding-march-2026/)

### 경쟁 구도

**Augment Code**는 3월 31일에 *"Intent vs GitHub Spec Kit (2026): Platform
or Framework?"*를 게시했습니다. 핵심 트레이드오프: Spec Kit의 강점은 22개 이상의
에이전트에 걸친 **이식성**이고, Intent는 자동화된 드리프트 감지를 갖춘
**살아있는 명세**를 제공합니다. 이 비교는 스펙 드리프트를 핵심 아키텍처적 관심사로
드러냈습니다 — Spec Kit의 명세는 구현 이후 오래될 수 있으며, 커뮤니티 확장이
이를 다루긴 하지만 네이티브 실시간 드리프트 감지는 아직 코어에 없습니다.
[\[augmentcode.com\]](https://www.augmentcode.com/tools/intent-vs-github)

더 넓은 생태계도 계속 진화했습니다. OpenSpec은 약 29.3k 스타를 유지했고,
BMAD-METHOD는 약 41k로 성장했으며, Tessl은 비공개 베타를 유지했습니다. Spec
Kit이 GitHub 인기도와 에이전트 폭에서 앞서 있는 반면, 대안 도구들은 오케스트레이션
깊이(Intent, BMAD), 강제된 규율(cc-sdd), 결정 추적(QuintCode), spec-as-source
비전(Tessl)으로 차별화합니다.
[\[prodfeat.ai\]](https://www.prodfeat.ai/en/blog/2026-03-17-sdd-frameworks-catalog)

## 로드맵

향후 개발을 위해 논의 중이거나 진행 중인 영역:

- **스펙 라이프사이클 관리** -- 여러 반복에 걸쳐 진화하는, 더 오래 지속되는
  명세를 지원합니다. Augment Code 비교와 커뮤니티 의견은 "스펙 드리프트"를
  핵심 관심사로 강조했습니다. Archive & Reconcile 확장(#1844)은 커뮤니티의 한
  걸음이며, 코어 차원의 해결책이 중점 영역이 될 것으로 예상됩니다.
  [\[augmentcode.com\]](https://www.augmentcode.com/tools/intent-vs-github)
  [\[github.com\]](https://github.com/github/spec-kit/releases)
- **CI/CD 통합** -- Spec Kit 검증을 pull request 워크플로에 통합하고, 명세가
  일치하지 않을 때 빌드를 실패시킵니다. Jira와 Azure DevOps 확장(#1764, #1734)이
  첫걸음입니다. [\[github.com\]](https://github.com/github/spec-kit/releases)
- **엔드투엔드 워크플로 자동화** -- 열려 있는 이슈(#1966)는 내장 파이프라인
  명령어를 제안합니다. iandeherdt가 만든 커뮤니티 프로젝트 **speckit-pipeline**은
  이미 브라우저 검증을 갖춘 다중 에이전트 루프를 시연하고 있습니다.
  [\[github.com\]](https://github.com/iandeherdt/speckit-pipeline)
- **지속적인 에이전트 확장** -- 3월 한 달에만 7개의 새로운 에이전트가 추가되었습니다.
  에이전트 불가지론적 설계는 누구든 신규 도구에 대한 지원을 추가할 수 있음을
  의미합니다. [\[byteiota.com\]](https://byteiota.com/spec-driven-development-kills-vibe-coding-march-2026/)
- **경험 단순화** -- 프리셋 시스템, 커스텀 워크플로, 늘어나는 안내 글
  라이브러리가 학습 곡선을 낮추지만, 카탈로그가 성장함에 따라 확장 발견
  가능성에는 더 견고한 해결책이 필요할 것입니다. [\[github.com\]](https://github.com/github/spec-kit/releases)
- **안정 릴리스를 향해** -- 한 달 만에 아홉 건의 릴리스가 나온 것은 1.0 이전의
  추진력을 반영합니다. 1.0에 도달하려면 확장과 프리셋 API를 안정화하고, 에이전트
  및 확장 표면 전반에 걸쳐 하위 호환성을 보장해야 할 것입니다.
  [\[github.com\]](https://github.com/github/spec-kit/blob/main/newsletters/2026-February.md)
