# Spec Kit에 기여하기

안녕하세요! Spec Kit에 기여해 주셔서 매우 기쁩니다. 이 프로젝트에 대한 기여는 [프로젝트의 오픈소스 라이선스](LICENSE)에 따라 공개적으로 [배포](https://help.github.com/articles/github-terms-of-service/#6-contributions-under-repository-license)됩니다.

이 프로젝트는 [기여자 행동 강령](CODE_OF_CONDUCT.md)과 함께 공개되어 있음을 유의해 주십시오. 이 프로젝트에 참여함으로써 귀하는 해당 조항을 준수하는 데 동의하는 것입니다.

## 코드 실행 및 테스트를 위한 사전 준비 사항

풀 리퀘스트(PR) 제출 과정에서 로컬로 변경 사항을 테스트하려면 다음 사항을 한 번만 설치하면 됩니다.

1. [Python 3.11+](https://www.python.org/downloads/) 설치
1. 패키지 관리를 위한 [uv](https://docs.astral.sh/uv/) 설치
1. [Git](https://git-scm.com/downloads) 설치
1. [사용 가능한 AI 코딩 에이전트](README.md#-supported-ai-coding-agent-integrations) 준비

<details>
<summary><b>💡 IDE로 <code>VSCode</code> 또는 <code>GitHub Codespaces</code>를 사용하는 경우의 팁</b></summary>

<br>

머신에 [Docker](https://docker.com)가 설치되어 있다면, 이 [VSCode 확장](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)을 통해 [Dev Containers](https://containers.dev)를 활용하여 개발 환경을 손쉽게 구성할 수 있습니다. 프로젝트 루트에 있는 `.devcontainer/devcontainer.json` 파일 덕분에 위에서 언급한 도구들이 이미 설치되고 구성된 상태로 제공됩니다.

이를 위해서는 다음과 같이 진행하면 됩니다:

- 저장소를 체크아웃
- VSCode로 열기
- [명령 팔레트](https://code.visualstudio.com/docs/getstarted/userinterface#_command-palette)를 열고 "Dev Containers: Open Folder in Container..." 선택

[GitHub Codespaces](https://github.com/features/codespaces)에서는 codespace를 열 때 `.devcontainer/devcontainer.json`을 자동으로 활용하므로 훨씬 더 간단합니다.

</details>

## 풀 리퀘스트 제출하기

> [!NOTE]
> 풀 리퀘스트가 CLI나 저장소의 나머지 부분에 실질적인 영향을 미치는 대규모 변경(예: 새로운 템플릿, 인자, 그 밖의 주요 변경 사항 도입)을 포함하는 경우, 반드시 프로젝트 관리자와 **사전에 논의하고 합의**를 거쳐야 합니다. 사전 논의와 합의 없이 대규모 변경을 포함한 풀 리퀘스트는 종료(close)됩니다.

1. 저장소를 포크하고 클론합니다
1. 의존성을 구성하고 설치합니다: `uv sync --extra test`
1. 자신의 머신에서 CLI가 동작하는지 확인합니다: `uv run specify --help`
1. 새 브랜치를 생성합니다: `git checkout -b <type>/<number>-<short-slug>` (아래 [브랜치 이름 규칙](#브랜치-이름-규칙) 참고)
1. 변경 사항을 만들고, 테스트를 추가하고, 모든 것이 여전히 정상 동작하는지 확인합니다
1. 관련이 있다면 샘플 프로젝트로 CLI 기능을 테스트합니다
1. 자신의 포크에 푸시하고 풀 리퀘스트를 제출합니다
1. 풀 리퀘스트가 검토되고 병합될 때까지 기다립니다.

프로젝트 가상 환경을 활성화한 후(아래 [테스트 설정](#테스트-설정) 참고), 작업 트리로부터 CLI를 설치하거나(`uv sync --extra test` 이후 `uv pip install -e .`), 아래에 설명된 수동 슬래시 커맨드 테스트를 실행하기 전에 셸이 로컬 `specify` 바이너리를 사용하도록 확인하십시오.

다음 사항을 지키면 풀 리퀘스트가 승인될 가능성이 높아집니다:

- 프로젝트의 코딩 컨벤션을 따르십시오.
- 새로운 기능에 대한 테스트를 작성하십시오.
- 변경 사항이 사용자 대상 기능에 영향을 미친다면 문서(`README.md`, `spec-driven.md`)를 업데이트하십시오.
- 변경 사항을 가능한 한 집중된 상태로 유지하십시오. 서로 의존하지 않는 여러 변경 사항을 만들고 싶다면 별도의 풀 리퀘스트로 나누어 제출하는 것을 고려하십시오.
- [좋은 커밋 메시지](http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html)를 작성하십시오.
- 호환성을 확인하기 위해 Spec-Driven Development 워크플로우로 변경 사항을 테스트하십시오.

### 브랜치 이름 규칙

브랜치 이름은 `<type>/<number>-<short-slug>` 형식을 권장합니다. 여기서 `<number>`는 이슈 또는 PR 번호(먼저 생긴 쪽)이며, `<type>`은 다음 중 하나입니다:

| 접두사 | 사용 시점 | 예시 |
|---|---|---|
| `feat/` | 새로운 기능 | `feat/2342-workflow-cli-alignment` |
| `fix/` | 버그 수정 | `fix/2653-paths-only-validation` |
| `docs/` | 문서 변경 | `docs/2677-branch-naming-convention` |
| `community/` | 커뮤니티 카탈로그 추가 | `community/2492-add-mde-extension` |
| `chore/` | 유지 보수, 도구, CI | `chore/2366-editorconfig` |

이슈나 PR 번호를 포함하면 브랜치를 추적하기 쉬워집니다 - 이 프로젝트는 스쿼시 병합을 사용하며 `git branch --merged`로는 병합된 브랜치를 감지할 수 없기 때문에 특히 유용합니다. 이슈 없이 PR로 시작하는 경우, PR 번호가 부여되면 그 번호를 사용하십시오.

## 개발 워크플로우

spec-kit 작업 시:

1. 사용 중인 코딩 에이전트에서 `specify` CLI 명령(`/speckit.specify`, `/speckit.plan`, `/speckit.tasks`)으로 변경 사항을 테스트합니다
2. `templates/` 디렉터리의 템플릿이 올바르게 동작하는지 확인합니다
3. `scripts/` 디렉터리의 스크립트 기능을 테스트합니다
4. 주요 프로세스 변경이 있는 경우 메모리 파일(`memory/constitution.md`)이 업데이트되었는지 확인합니다

### 권장 검증 흐름

가장 원활한 리뷰 경험을 위해 다음 순서로 변경 사항을 검증하십시오:

1. **자동화된 검사를 먼저 실행** - 아래 [자동화된 검사](#자동화된-검사)의 빠른 검증 명령을 사용하여 스캐폴딩 및 구성 회귀를 조기에 발견하십시오.
2. **수동 워크플로우 테스트를 두 번째로 실행** - 변경 사항이 슬래시 커맨드나 개발자 워크플로우에 영향을 미친다면, [수동 테스트](#수동-테스트) 섹션을 따라 적절한 명령을 선택하고, 에이전트에서 실행하고, PR에 결과를 기록하십시오.

### 자동화된 검사

#### 에이전트 구성 및 연결 일관성

```bash
uv run python -m pytest tests/test_agent_config_consistency.py -q
```

에이전트 메타데이터, 컨텍스트 업데이트 스크립트, 또는 통합 연결을 변경할 때 이 검사를 실행하십시오.

#### 전체 테스트 스위트 실행

테스트 의존성을 프로젝트 자체의 가상 환경에 설치하고 해당 인터프리터를 통해
`pytest`를 실행하십시오:

```bash
uv pip install -e ".[test]"
.venv/bin/python -m pytest tests -q   # Windows: .venv\Scripts\python -m pytest tests -q
```

> **참고:** 단순한 `uv run pytest`보다 `.venv/bin/python -m pytest`를 사용하는 것이 좋습니다.
> 다른 Spec Kit 체크아웃이 공유/전역 환경에 editable(`-e`) 설치로 등록되어 있는 경우,
> `uv run pytest`는 `specify_cli`를 그 *다른* 워크트리로 해석할 수 있으며, 이로 인해
> 새로 추가된 서브패키지를 임포트하지 못하는 부분 네임스페이스 패키지가 되어 버립니다.
> 프로젝트의 `.venv`를 통해 실행하면 `specify_cli`가 이 체크아웃의 `src/`로 해석됩니다.
> 이는 `AGENTS.md`(Common Pitfalls)에 문서화된 문제와 일치합니다.

#### 셸 스크립트

```bash
git ls-files -z -- '*.sh' | xargs -0 shellcheck --severity=error
```

CI의 `lint.yml` `shellcheck` 작업은 현재 error 수준의 결과만 보고하고 차단합니다.
SC2155 같은 경고는 후속 정리 작업으로 임계값을 강화하기 전까지는 의도적으로 이 작업의 범위 밖에 있습니다.

### 수동 테스트

#### 테스트 설정

```bash
# 로컬 브랜치로부터 프로젝트와 테스트 의존성을 설치합니다
cd <spec-kit-repo>
uv sync --extra test
source .venv/bin/activate  # On Windows (CMD): .venv\Scripts\activate  |  (PowerShell): .venv\Scripts\Activate.ps1
uv pip install -e .
# 이 환경의 `specify` 바이너리가 작업 트리를 가리키도록 하여 에이전트가 테스트 중인 브랜치를 실행하도록 하십시오.

# 로컬 변경 사항을 사용하여 테스트 프로젝트를 초기화합니다
uv run specify init <temp-dir>/speckit-test --integration <agent>
cd <temp-dir>/speckit-test

# 에이전트에서 열기
```

#### 수동 테스트 절차

슬래시 커맨드의 동작에 영향을 미치는 모든 변경 사항은 코딩 에이전트를 통해 해당 명령을 수동으로 테스트하고 그 결과를 PR과 함께 제출해야 합니다.

1. **영향을 받는 명령 식별** - 아래 [실행할 테스트를 결정하는 방법](#실행할-테스트를-결정하는-방법)의 프롬프트를 사용하여 에이전트가 변경된 파일을 분석하고 테스트가 필요한 명령을 판단하도록 합니다.
2. **테스트 프로젝트 설정** - 로컬 브랜치로부터 스캐폴딩합니다 ([테스트 설정](#testing-setup) 참고).
3. **영향을 받는 각 명령 실행** - 에이전트에서 호출하고, 성공적으로 완료되는지 확인하고, 예상된 출력(생성된 파일, 실행된 스크립트, 채워진 아티팩트)을 만들어 내는지 확인합니다.
4. **선행 조건을 먼저 실행** - 이전 명령에 의존하는 명령(예: `/speckit.tasks`는 `/speckit.plan`을 필요로 하고, 이는 다시 `/speckit.specify`를 필요로 함)은 순서대로 실행해야 합니다.
5. **결과 보고** - 테스트한 각 명령의 성공/실패 여부와 함께 [보고 템플릿](#결과-보고)을 PR에 붙여 넣습니다.

#### 결과 보고

다음을 PR에 붙여 넣으십시오:

~~~markdown
## Manual test results

**Agent**: [e.g., GitHub Copilot in VS Code]  |  **OS/Shell**: [e.g., macOS/zsh]

| Command tested | Notes |
|----------------|-------|
| `/speckit.command` | |
~~~

#### 실행할 테스트를 결정하는 방법

다음 프롬프트를 에이전트에 복사해서 붙여 넣으십시오. 에이전트의 응답(선택된 테스트와 매핑에 대한 간략한 설명 포함)을 PR에 포함하십시오.

~~~text
Read CONTRIBUTING.md, then run `git diff --name-only main` to get my changed files.
For each changed file, determine which slash commands it affects by reading
the command templates in templates/commands/ to understand what each command
invokes. Use these mapping rules:

- templates/commands/X.md → the command it defines
- scripts/bash/Y.sh or scripts/powershell/Y.ps1 → every command that invokes that script (grep templates/commands/ for the script name). Also check transitive dependencies: if the changed script is sourced by other scripts (e.g., common.sh is sourced by create-new-feature.sh, check-prerequisites.sh, setup-plan.sh), then every command invoking those downstream scripts is also affected
- templates/Z-template.md → every command that consumes that template during execution
- src/specify_cli/*.py → CLI commands (`specify init`, `specify check`, `specify extension *`, `specify preset *`); test the affected CLI command and, for init/scaffolding changes, at minimum test /speckit.specify
- extensions/X/commands/* → the extension command it defines
- extensions/X/scripts/* → every extension command that invokes that script
- extensions/X/extension.yml or config-template.yml → every command in that extension. Also check if the manifest defines hooks (look for `hooks:` entries like `before_specify`, `after_implement`, etc.) — if so, the core commands those hooks attach to are also affected
- presets/*/* → test preset scaffolding via `specify init` with the preset
- pyproject.toml → packaging/bundling; test `specify init` and verify bundled assets

Include prerequisite tests (e.g., T5 requires T3 requires T1).

Output in this format:

### Test selection reasoning

| Changed file | Affects | Test | Why |
|---|---|---|---|
| (path) | (command) | T# | (reason) |

### Required tests

Number each test sequentially (T1, T2, ...). List prerequisite tests first.

- T1: /speckit.command — (reason)
- T2: /speckit.command — (reason)
~~~

## Spec Kit에서의 AI 기여

> [!IMPORTANT]
>
> Spec Kit에 기여하기 위해 **어떤 형태로든 AI 지원**을 사용하는 경우,
> 풀 리퀘스트 또는 이슈에서 이를 반드시 공개해야 합니다.

Spec Kit을 개선하는 데 도움이 되는 AI 도구 사용을 환영하고 장려합니다! 많은 가치 있는 기여가 코드 생성, 이슈 탐지, 기능 정의에서 AI 지원을 통해 더욱 향상되어 왔습니다.

그렇다 하더라도, Spec Kit에 기여하는 동안 어떤 형태로든 AI 지원(예: 에이전트, ChatGPT)을 사용하는 경우,
**이는 풀 리퀘스트 또는 이슈에서 반드시 공개되어야 하며**, AI 지원이 사용된 정도(예: 문서 주석 대 코드 생성)도 함께 명시해야 합니다.

PR 응답이나 댓글이 AI에 의해 생성되는 경우에도 그 사실을 공개해야 합니다.

예외적으로, 사소한 공백이나 오탈자 수정은 변경 사항이 코드의 작은 부분이나 짧은 문구에 한정되는 한 공개할 필요가 없습니다.

공개 예시:

> This PR was written primarily by GitHub Copilot.

또는 더 상세한 공개:

> I consulted ChatGPT to understand the codebase but the solution
> was fully authored manually by myself.

이를 공개하지 않는 것은 무엇보다도 풀 리퀘스트 반대편에 있는 사람 운영자에게 무례한 일이며, 기여에 대해 얼마나 면밀히 검토해야 하는지 판단하기 어렵게 만듭니다.

완벽한 세상이라면 AI 지원이 어떤 인간과도 동등하거나 더 높은 품질의 결과물을 만들어 낼 것입니다. 하지만 우리가 살고 있는 오늘날의 세상은 그렇지 않으며, 대부분의 경우 인간의 감독이나 전문성이 개입되지 않으면 합리적으로 유지 보수하거나 발전시킬 수 없는 코드를 생성하게 됩니다.

### 우리가 기대하는 것

AI 지원을 받은 기여를 제출할 때는 다음 사항이 포함되어 있는지 확인해 주십시오:

- **AI 사용에 대한 명확한 공개** - AI 사용 여부와 기여에 사용한 정도를 투명하게 밝힙니다
- **인간의 이해와 테스트** - 변경 사항을 직접 테스트했으며 그것이 무엇을 하는지 이해하고 있습니다
- **명확한 근거** - 왜 이 변경이 필요한지, Spec Kit의 목표에 어떻게 부합하는지 설명할 수 있습니다
- **구체적인 증거** - 개선 사항을 보여주는 테스트 케이스, 시나리오, 또는 예시를 포함합니다
- **자신만의 분석** - 엔드투엔드 개발자 경험에 대한 자신의 생각을 공유합니다

### 우리가 종료(close)할 기여

다음과 같이 보이는 기여는 종료할 권리를 가집니다:

- 검증 없이 제출된 테스트되지 않은 변경 사항
- Spec Kit의 특정 요구 사항을 다루지 않는 일반적인 제안
- 인간의 검토나 이해가 전혀 드러나지 않는 대량 제출

### 성공을 위한 가이드라인

핵심은 제안한 변경 사항을 이해하고 검증했다는 것을 증명하는 것입니다. 관리자가 어떤 기여가 인간의 개입이나 테스트 없이 전적으로 AI에 의해 생성되었다는 것을 쉽게 알아차릴 수 있다면, 제출하기 전에 더 많은 작업이 필요할 가능성이 높습니다.

품질이 낮은 AI 생성 변경 사항을 지속적으로 제출하는 기여자는 관리자의 재량에 따라 추가 기여가 제한될 수 있습니다.

관리자에게 예의를 갖추고 AI 지원 사용을 공개해 주십시오.

## 참고 자료

- [Spec-Driven Development Methodology](./spec-driven.md)
- [How to Contribute to Open Source](https://opensource.guide/how-to-contribute/)
- [Using Pull Requests](https://help.github.com/articles/about-pull-requests/)
- [GitHub Help](https://help.github.com)
