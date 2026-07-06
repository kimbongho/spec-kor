# 지원되는 AI 코딩 에이전트 통합

Specify CLI는 폭넓은 범위의 AI 코딩 에이전트를 지원합니다. `specify init`을
실행하면, CLI가 선택한 AI 코딩 에이전트에 맞는 명령 파일, 컨텍스트 규칙,
디렉터리 구조를 설정하므로, 어떤 도구를 선호하든 바로 Spec-Driven
Development를 시작할 수 있습니다.

## 지원되는 AI 코딩 에이전트

| 에이전트                                                                                | 키              | 참고                                                                                                                                     |
| ------------------------------------------------------------------------------------ | ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| [Amp](https://ampcode.com/)                                                          | `amp`            |                                                                                                                                           |
| [Antigravity (agy)](https://antigravity.google/)                                     | `agy`            | 스킬 기반 통합; 스킬이 자동으로 설치됩니다                                                                              |
| [Auggie CLI](https://docs.augmentcode.com/cli/overview)                              | `auggie`         |                                                                                                                                           |
| [Claude Code](https://www.anthropic.com/claude-code)                                 | `claude`         | 스킬 기반 통합; `.claude/skills`에 스킬을 설치합니다                                                                              |
| [Cline](https://github.com/cline/cline)                                              | `cline`          | IDE 기반 에이전트                                                                                                                           |
| [CodeBuddy CLI](https://www.codebuddy.cn/docs/cli/installation)                      | `codebuddy`      |                                                                                                                                           |
| [Codex CLI](https://github.com/openai/codex)                                         | `codex`          | 스킬 기반 통합; `.agents/skills`에 스킬을 설치하고 `$speckit-<command>`로 호출합니다 |
| [Cursor](https://cursor.sh/)                                                         | `cursor-agent`   |                                                                                                                                           |
| [Devin for Terminal](https://cli.devin.ai/docs)                                      | `devin`          | 스킬 기반 통합; `.devin/skills/`에 스킬을 설치하고 `/speckit-<command>`로 호출합니다 |
| [Firebender](https://firebender.com/)                                                | `firebender`     | Android Studio / IntelliJ용 IDE 기반 에이전트                                                                                             |
| [Forge](https://forgecode.dev/)                                                      | `forge`          |                                                                                                                                           |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli)                            | `gemini`         |                                                                                                                                           |
| [GitHub Copilot](https://code.visualstudio.com/)                                     | `copilot`        |                                                                                                                                           |
| [Goose](https://goose-docs.ai/)                                                      | `goose`          | `.goose/recipes/`에서 YAML 레시피 형식을 사용합니다                                                                                              |
| [Hermes](https://github.com/NousResearch/hermes-agent)                               | `hermes`         | 스킬 기반 통합; `~/.hermes/skills/`에 전역적으로 스킬을 설치합니다                                                                |
| [IBM Bob](https://www.ibm.com/products/bob)                                          | `bob`            | IDE 기반 에이전트                                                                                                                           |
| [Junie](https://junie.jetbrains.com/)                                                | `junie`          |                                                                                                                                           |
| [Kilo Code](https://github.com/Kilo-Org/kilocode)                                    | `kilocode`       |                                                                                                                                           |
| [Kimi Code](https://code.kimi.com/)                                                  | `kimi`           | 스킬 기반 통합; `.kimi-code/skills/`에 설치합니다. `--migrate-legacy`는 기존 `.kimi/skills/` 설치를 새 경로로 이전합니다 |
| [Kiro CLI](https://kiro.dev/docs/cli/)                                               | `kiro-cli`       | Kiro CLI는 파일 기반 프롬프트에서 `$ARGUMENTS`를 치환하지 않으므로, Spec Kit은 렌더링 시점에 산문 형태의 대체 수단을 제공합니다([프롬프트 관리](https://kiro.dev/docs/cli/chat/manage-prompts/) 및 이슈 [#1926](https://github.com/github/spec-kit/issues/1926) 참고). 별칭: `--integration kiro` |
| [Lingma](https://lingma.aliyun.com/)                                                 | `lingma`         | 스킬 기반 통합; 스킬이 자동으로 설치됩니다                                                                               |
| [Mistral Vibe](https://github.com/mistralai/mistral-vibe)                            | `vibe`           |                                                                                                                                           |
| [Oh My Pi](https://www.npmjs.com/package/@oh-my-pi/pi-coding-agent)                  | `omp`            | `.omp/commands`에 슬래시 명령을 설치합니다                                                                                               |
| [opencode](https://opencode.ai/)                                                     | `opencode`       |                                                                                                                                           |
| [Pi Coding Agent](https://pi.dev)                                                    | `pi`             | Pi는 기본적으로 MCP를 지원하지 않으므로 `taskstoissues`는 의도한 대로 동작하지 않습니다. MCP 지원은 [확장](https://github.com/badlogic/pi-mono/tree/main/packages/coding-agent#extensions)을 통해 추가할 수 있습니다 |
| [Qoder CLI](https://qoder.com/cli)                                                   | `qodercli`       |                                                                                                                                           |
| [Qwen Code](https://github.com/QwenLM/qwen-code)                                     | `qwen`           |                                                                                                                                           |
| [RovoDev](https://www.atlassian.com/software/rovo-dev)                               | `rovodev`        | `.rovodev/skills/`, 프롬프트 래퍼, `prompts.yml`을 생성합니다; 런타임 디스패치는 `acli rovodev`를 사용합니다                                   |
| [SHAI (OVHcloud)](https://github.com/ovh/shai)                                       | `shai`           |                                                                                                                                           |
| [Tabnine CLI](https://docs.tabnine.com/main/getting-started/tabnine-cli)             | `tabnine`        |                                                                                                                                           |
| [Trae](https://www.trae.ai/)                                                         | `trae`           | 스킬 기반 통합; 스킬이 자동으로 설치됩니다                                                                               |
| [ZCode](https://zcode.z.ai/)                                                         | `zcode`          | 스킬 기반 통합; `.zcode/skills/`에 스킬을 설치하고 `$speckit-<command>`로 호출합니다                                  |
| [Zed](https://zed.dev/)                                                              | `zed`            | 스킬 기반 통합; `.agents/skills`에 스킬을 설치하고 `/speckit-<command>`로 호출합니다                                  |
| Generic                                                                              | `generic`        | 직접 에이전트를 지정 — 위에 나열되지 않은 AI 코딩 에이전트에는 `--integration generic --integration-options="--commands-dir <path>"`를 사용     |

## 사용 가능한 통합 목록 보기

```bash
specify integration list
```

사용 가능한 모든 통합, 현재 설치된 통합, 각 통합이 CLI 도구를 요구하는지
아니면 IDE 기반인지를 표시합니다. 여러 통합이 설치되어 있으면, 목록은
기본 통합을 다른 설치된 통합들과 구분하여 표시합니다. 목록은 또한 각
내장 통합이 다중 설치 안전(multi-install safe)으로 선언되었는지도
표시합니다.

## 사용 가능한 통합 검색하기

```bash
specify integration search [query]
```

| 옵션     | 설명        |
| ---------- | ------------------ |
| `--tag`    | 태그로 필터링      |
| `--author` | 작성자로 필터링   |

쿼리와 일치하는 통합을 활성 카탈로그 스택에서 검색합니다. 쿼리가 없으면
사용 가능한 모든 통합을 나열합니다. Spec Kit 프로젝트 내부에서 실행해야
합니다.

## 통합 정보

```bash
specify integration info <integration_id>
```

설명, 작성자, 라이선스, 태그, 소스 카탈로그, 저장소(가능한 경우), 현재
활성 상태 여부를 포함하여 단일 통합에 대한 카탈로그 상세 정보를
표시합니다. Spec Kit 프로젝트 내부에서 실행해야 합니다.

## 통합 설치하기

```bash
specify integration install <key>
```

| 옵션                   | 설명                                                              |
| ------------------------ | ------------------------------------------------------------------------ |
| `--script sh\|ps`        | 스크립트 유형: `sh`(bash/zsh) 또는 `ps`(PowerShell)                        |
| `--force`                | 다중 설치 안전으로 선언되지 않은 통합과 함께 설치하는 것에 옵트인 |
| `--integration-options`  | 통합별 옵션(예: `--integration-options="--commands-dir .myagent/cmds"`) |

지정된 통합을 현재 프로젝트에 설치합니다. 다른 통합이 이미 설치되어
있는 경우, 관련된 모든 통합이 다중 설치 안전으로 선언된 경우에만 명령이
자동으로 진행됩니다. 그렇지 않으면 `switch`를 사용해 기본 통합을
교체하거나 `--force`를 전달하여 다중 설치에 명시적으로 옵트인하십시오.
설치가 도중에 실패하면 자동으로 깨끗한 상태로 롤백됩니다.

추가 통합을 설치해도 기본 통합은 변경되지 않습니다. 기본값을 변경하려면
`specify integration use <key>`를 사용하십시오.

> **참고:** 모든 통합 관리 명령은 이미 `specify init`으로 초기화된
> 프로젝트가 필요합니다. 특정 에이전트로 새 프로젝트를 시작하려면 대신
> `specify init <project> --integration <key>`를 사용하십시오.

**버전 참고:** 제어된 다중 설치 지원은 Spec Kit 0.8.5에서 도입되었습니다.
`specify integration install <key>`가 다른 통합이 이미 설치되어 있다고
알리며 `switch`나 `uninstall`만 제안한다면, `specify version`으로 로컬
CLI를 확인하고 업그레이드하십시오. `uvx --from
git+https://github.com/github/spec-kit.git specify ...`와 같은 일회성
명령을 실행하면 해당 명령에 한해서만 임시 사본을 사용하며, `PATH`에 있는
영구적인 `specify` 실행 파일은 업데이트되지 않습니다.

## 통합 제거하기

```bash
specify integration uninstall [<key>]
```

| 옵션    | 설명                                         |
| --------- | --------------------------------------------------- |
| `--force` | 수정된 경우에도 파일을 제거         |

현재 통합(또는 지정된 통합)을 제거합니다. Spec Kit은 설치 중 생성된
모든 파일과 원본 내용의 SHA-256 해시를 추적합니다.

- **수정되지 않은 파일**은 자동으로 제거됩니다.
- **수정된 파일**(수동으로 편집한 경우)은 커스터마이징이 손실되지 않도록
  보존됩니다.
- 수정 여부와 관계없이 모든 통합 파일을 제거하려면 `--force`를
  사용하십시오.

## 다른 통합으로 전환하기

```bash
specify integration switch <key>
```

| 옵션                   | 설명                                                              |
| ------------------------ | ------------------------------------------------------------------------ |
| `--script sh\|ps`        | 스크립트 유형: `sh`(bash/zsh) 또는 `ps`(PowerShell)                        |
| `--force`                | 제거 중 수정된 파일의 삭제를 강제; 대상이 이미 설치된 경우 기본값을 변경하면서 관리되는 공유 템플릿을 덮어씀 |
| `--refresh-shared-infra` | 커스터마이징한 경우에도 공유 인프라 파일을 덮어씀(그렇지 않으면 커스터마이징이 보존됨) |
| `--integration-options`  | 대상 통합이 아직 설치되지 않은 경우 사용할 옵션      |

대상 통합이 아직 설치되지 않은 경우, `uninstall` 다음에 `install`을 한
단계로 실행하는 것과 동일합니다. 이 모드에서 `--force`는 제거된 통합에서
수정된 파일을 삭제할지 여부를 제어합니다. 대상 통합이 이미 설치된
경우, `switch`는 `use`처럼 기본 통합만 변경합니다. 이 모드에서
`--force`는 기본값이 변경되는 동안 관리되는 공유 템플릿을 덮어쓸지
여부를 제어합니다. 이미 설치된 대상에 대해서는 `--integration-options`가
거부되는데, 통합 옵션을 변경하려면 관리되는 파일을 재설치해야 하기
때문입니다. 먼저 `upgrade <key> --integration-options ...`를 실행한 다음
`use <key>`를 실행하십시오.

## 설치된 통합 사용하기

```bash
specify integration use <key>
```

| 옵션    | 설명                                         |
| --------- | --------------------------------------------------- |
| `--force` | 기본값을 변경하면서 관리되는 공유 템플릿을 덮어씀 |

다른 설치된 통합을 제거하지 않고 기본 통합을 설정합니다. 이는 또한 관리
되는 공유 템플릿을 새로고침하여 명령 참조가 새 기본 통합의 호출 스타일과
일치하도록 합니다. `--force`를 사용하지 않는 한 수정되었거나 추적되지
않은 공유 템플릿은 보존됩니다.

## 통합 업그레이드하기

```bash
specify integration upgrade [<key>]
```

| 옵션                   | 설명                                                              |
| ------------------------ | ------------------------------------------------------------------------ |
| `--force`                | 수정된 경우에도 파일을 덮어씀                          |
| `--script sh\|ps`        | 스크립트 유형: `sh`(bash/zsh) 또는 `ps`(PowerShell)                        |
| `--integration-options`  | 통합에 대한 옵션                                              |

업데이트된 템플릿과 명령으로 설치된 통합을 다시 설치합니다(예: Spec Kit
업그레이드 이후). 기본적으로 기본 통합을 대상으로 하며, 키가 제공되면
설치된 통합 중 하나여야 합니다. 로컬에서 수정된 파일을 감지하며
`--force`를 사용하지 않는 한 업그레이드를 차단합니다. 더 이상 필요하지
않은 이전 설치의 오래된 파일은 자동으로 제거됩니다. 기본값이 아닌 통합을
업그레이드하는 경우에도 공유 템플릿은 기본 통합과 계속 일치된 상태를
유지합니다.

## 통합 상태 보고하기

```bash
specify integration status
specify integration status --json
```

파일을 변경하지 않고 현재 프로젝트의 통합 상태를 보고합니다. 상태
보고서에는 기본 통합, 설치된 통합, 다중 설치 안전성, 누락된 관리 파일,
수정된 관리 파일, 잘못된 매니페스트 경로, 공유 Spec Kit 인프라 상태,
확인되지 않은 매니페스트, 기본값에 민감한 공유 템플릿의 대상 통합이
포함됩니다. JSON 형식은 안정적인 기계 판독 가능 상태 데이터가 필요한
CI와 코딩 에이전트를 위한 것이며, 상태 복구 휴리스틱이 기록된 파일과
다를 때 원본 기록된 통합과 확인된 통합 매니페스트도 함께 보고합니다.
명령은 보고 상태가 `ok` 또는 `warning`일 때 0으로 종료되며, `error`일
때만 1로 종료됩니다. JSON 출력에서, 설치된 통합 집합을 평가할 수 없는
경우(예: 통합 상태가 없거나, 읽을 수 없거나, 유효한 기록된 통합 목록이
없거나, 설치된 통합이 기록되어 있지 않은 경우) `multi_install_safe`는
`null`입니다.

## 카탈로그 관리

통합 카탈로그는 검색 명령(`search`와 `info`)이 통합을 찾는 위치를
제어합니다. 카탈로그는 우선순위 순서로 확인됩니다.

### 카탈로그 목록 보기

```bash
specify integration catalog list
```

활성 카탈로그 소스를 표시합니다. 프로젝트 수준 소스(구성된 경우)는
인덱스로 제거할 수 있으며, 그렇지 않은 활성 소스는 제거 불가능한 것으로
표시됩니다.

### 카탈로그 추가하기

```bash
specify integration catalog add <url>
```

| 옵션          | 설명                   |
| --------------- | ----------------------------- |
| `--name <name>` | 카탈로그의 선택적 이름 |

프로젝트의 `.specify/integration-catalogs.yml`에 사용자 지정 카탈로그
URL을 추가합니다. URL은 HTTPS를 사용해야 합니다(로컬 테스트용
`http://localhost`, `http://127.0.0.1`, `http://[::1]`는 예외).

### 카탈로그 제거하기

```bash
specify integration catalog remove <index>
```

`catalog list`에서의 0 기반 인덱스로 프로젝트 카탈로그 소스를
제거합니다.

### 카탈로그 해석 순서

카탈로그는 다음 순서로 해석됩니다(먼저 일치하는 것이 우선).

1. **환경 변수** — `SPECKIT_INTEGRATION_CATALOG_URL`이 모든 카탈로그를 재정의
2. **프로젝트 구성** — `.specify/integration-catalogs.yml`
3. **사용자 구성** — `~/.specify/integration-catalogs.yml`
4. **내장 기본값** — 공식 카탈로그 + 커뮤니티 카탈로그

## 통합별 옵션

일부 통합은 `--integration-options`를 통해 추가 옵션을 받습니다.

| 통합 | 옵션              | 설명                                                    |
| ----------- | ------------------- | -------------------------------------------------------------- |
| `generic`   | `--commands-dir`    | 필수. 명령 파일용 디렉터리                          |
| `kimi`      | `--migrate-legacy`  | 기존 `.kimi/skills/` 설치를 `.kimi-code/skills/`로 이전(점 표기법을 하이픈 표기법으로 바꾸는 것 포함, 예: `speckit.xxx` → `speckit-xxx`) |

예시:

```bash
specify integration install generic --integration-options="--commands-dir .myagent/cmds"
```

## 새 통합 스캐폴딩하기

```bash
specify integration scaffold <key>
```

Spec Kit 저장소 안에 최소한의 내장 통합 패키지와 그에 맞는 테스트
스켈레톤을 생성한 다음, 이를 연결하기 위한 다음 단계를 출력합니다. 이
명령은 Spec Kit 저장소 루트에서 실행하십시오. `<key>`는 소문자
kebab-case여야 합니다(예: `my-agent`).

| 옵션   | 설명                                                       |
| -------- | ---------------------------------------------------------------- |
| `--type` | 사용할 스캐폴드 템플릿: `markdown`(기본값), `skills`, `toml`, 또는 `yaml` |

## FAQ

### 같은 프로젝트에 여러 통합을 설치할 수 있나요?

가능하지만, 기본 워크플로가 아니라 팀 이식성을 위한 용도입니다. 설치된
통합과 새 통합이 모두 Spec Kit에 의해 다중 설치 안전으로 선언된
경우에만 여러 통합이 자동으로 허용됩니다. 다른 조합의 경우, 여러 에이전트가
서로 관련 없는 에이전트별 지침이나 명령을 볼 수 있음을 인지했다는 표시로
`--force`를 전달하십시오.

Spec Kit은 `.specify/integration.json`에서 `default_integration`으로 하나의
기본 통합을, `installed_integrations`로 설치된 모든 통합을,
`integration_settings`로 통합별 런타임 설정을, 향후 상태 마이그레이션을
위한 전용 `integration_state_schema`를 추적합니다. 레거시 `integration`
필드는 기본 통합의 별칭으로 남아 있습니다.

### 어떤 통합이 다중 설치 안전인가요?

통합이 격리된 에이전트 디렉터리, 다른 안전한 통합과 충돌하지 않는 전용
컨텍스트 파일, 안정적인 명령 호출 설정, 별도의 설치 매니페스트를 사용할
때 다중 설치 안전으로 간주됩니다. 공유 Spec Kit 템플릿은 단일 기본
통합과 계속 일치된 상태를 유지합니다.

현재 다중 설치 안전으로 선언된 통합은 다음과 같습니다.

| 키 | 격리 |
| --- | --------- |
| `auggie` | `.augment/commands`, `.augment/rules/specify-rules.md` |
| `claude` | `.claude/skills`, `CLAUDE.md` |
| `cline` | `.clinerules/workflows`, `.clinerules/specify-rules.md` |
| `codebuddy` | `.codebuddy/commands`, `CODEBUDDY.md` |
| `codex` | `.agents/skills`, `AGENTS.md` |
| `cursor-agent` | `.cursor/skills`, `.cursor/rules/specify-rules.mdc` |
| `firebender` | `.firebender/commands`, `.firebender/rules/specify-rules.mdc` |
| `gemini` | `.gemini/commands`, `GEMINI.md` |
| `junie` | `.junie/commands`, `.junie/AGENTS.md` |
| `kilocode` | `.kilocode/workflows`, `.kilocode/rules/specify-rules.md` |
| `qodercli` | `.qoder/commands`, `QODER.md` |
| `qwen` | `.qwen/commands`, `QWEN.md` |
| `shai` | `.shai/commands`, `SHAI.md` |
| `tabnine` | `.tabnine/agent/commands`, `TABNINE.md` |
| `trae` | `.trae/skills`, `.trae/rules/project_rules.md` |
| `zcode` | `.zcode/skills`, `ZCODE.md` |

다른 통합과 컨텍스트 파일이나 명령 디렉터리를 공유하거나, `--commands-dir`
같은 동적 설치 경로를 요구하거나, 공유 도구 설정을 병합하는 통합은
기본적으로 안전하다고 선언되지 않습니다. 이들은 여전히 `--force`를 통해
다른 통합과 함께 설치할 수 있습니다.

### 제거하거나 전환할 때 제 변경 사항은 어떻게 되나요?

수정한 파일은 자동으로 보존됩니다. 원본 SHA-256 해시와 일치하는
수정되지 않은 파일만 제거됩니다. 이를 재정의하려면 `--force`를
사용하십시오.

### 어떤 키를 사용해야 하는지 어떻게 알 수 있나요?

`specify integration list`를 실행하여 사용 가능한 모든 통합과 키를
확인하거나, 위의 [지원되는 AI 코딩 에이전트](#지원되는-ai-코딩-에이전트)
표를 확인하십시오.

### 통합을 사용하려면 AI 코딩 에이전트가 설치되어 있어야 하나요?

CLI 기반 통합(Claude Code, Gemini CLI 등)은 도구가 설치되어 있어야
합니다. IDE 기반 통합(Cursor 등)은 IDE 자체를 통해 동작합니다. GitHub
Copilot과 같은 일부 에이전트는 IDE와 CLI 사용을 모두 지원합니다.
`specify integration list`는 각 통합이 어느 유형인지 보여줍니다.

### `upgrade`와 `switch`는 언제 사용해야 하나요?

Spec Kit을 업그레이드한 후 설치된 통합의 관리 파일을 새로고침하려면
`upgrade`를 사용하십시오. 현재 기본값을 다른 통합으로 교체하려면
`switch`를 사용하십시오. 대상이 이미 설치되어 있으면 `switch`는 `use`처럼
동작합니다.
