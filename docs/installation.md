# 설치 가이드

## 사전 요구 사항

- **Linux/macOS** (또는 Windows; 이제 WSL 없이도 PowerShell 스크립트를 지원합니다)
- AI 코딩 에이전트: [Claude Code](https://www.anthropic.com/claude-code), [GitHub Copilot](https://code.visualstudio.com/), [CodeBuddy CLI](https://www.codebuddy.cn/docs/cli/installation), [Gemini CLI](https://github.com/google-gemini/gemini-cli), [Pi Coding Agent](https://pi.dev), 또는 [Oh My Pi](https://www.npmjs.com/package/@oh-my-pi/pi-coding-agent)
- 패키지 관리를 위한 [uv](https://docs.astral.sh/uv/) (권장) 또는 영구 설치를 위한 [pipx](https://pipx.pypa.io/)
- [Python 3.11+](https://www.python.org/downloads/)
- [Git](https://git-scm.com/downloads) _(선택 사항 — git 확장을 사용할 때만 필요)_

## 설치

> [!IMPORTANT]
> Spec Kit의 공식적으로 유지 관리되는 유일한 패키지는 [github/spec-kit](https://github.com/github/spec-kit) GitHub 저장소에서 제공됩니다. PyPI에서 동일한 이름으로 제공되는 패키지(예: pypi.org의 `specify-cli`)는 이 프로젝트와 **관련이 없으며** Spec Kit 관리자가 유지 관리하지 않습니다. 일반적인 설치에는 아래 GitHub 기반 명령을 사용하세요. 오프라인 또는 폐쇄망 환경에서는 이 저장소로부터 로컬에서 빌드한 wheel 파일도 유효합니다.

### 영구 설치 (권장)

한 번 설치하면 어디서나 사용할 수 있습니다. `vX.Y.Z`를 [Releases](https://github.com/github/spec-kit/releases)의 태그로 바꿔 사용하세요:

> [!NOTE]
> 아래 명령에는 **[uv](https://docs.astral.sh/uv/)**가 필요합니다. `command not found: uv`가 표시되면 [먼저 uv를 설치](./install/uv.md)하세요.

```bash
uv tool install specify-cli --from git+https://github.com/github/spec-kit.git@vX.Y.Z
```

그런 다음 프로젝트를 초기화합니다:

```bash
specify init <PROJECT_NAME> --integration copilot
```

### 일회성 사용

설치하지 않고 바로 실행하려면 [일회성 사용(uvx)](install/one-time.md) 가이드를 참고하세요.

### 다른 패키지 관리자

- **pipx** — [pipx 설치 가이드](install/pipx.md) 참고
- **엔터프라이즈 / 폐쇄망** — [폐쇄망 설치 가이드](install/air-gapped.md) 참고

### Specify 통합

인터랙티브 터미널에서는 초기화 중에 사용할 코딩 에이전트 통합을 선택하라는 메시지가 표시됩니다. CI나 파이프 실행처럼 비대화형 세션에서는 `--integration`을 지정하지 않으면 기본적으로 GitHub Copilot을 사용합니다.

초기화 시 사용할 코딩 에이전트 통합을 미리 지정할 수 있습니다:

```bash
specify init <project_name> --integration claude
specify init <project_name> --integration gemini
specify init <project_name> --integration copilot
specify init <project_name> --integration codebuddy
specify init <project_name> --integration pi
specify init <project_name> --integration omp
```

### 스크립트 유형 지정 (Shell vs PowerShell)

이제 모든 자동화 스크립트에 Bash(`.sh`)와 PowerShell(`.ps1`) 버전이 모두 제공됩니다.

자동 동작 방식:

- Windows 기본값: `ps`
- 그 외 OS 기본값: `sh`
- 대화형 모드: `--script`를 지정하지 않으면 선택하라는 메시지가 표시됩니다

특정 스크립트 유형을 강제로 지정하려면:

```bash
specify init <project_name> --script sh
specify init <project_name> --script ps
```

### 에이전트 도구 확인 무시

올바른 도구가 설치되어 있는지 확인하지 않고 템플릿만 받으려면:

```bash
specify init <project_name> --integration claude --ignore-agent-tools
```

## 검증

설치 후 다음 명령을 실행하여 올바른 버전이 설치되었는지 확인하세요:

```bash
specify version
```

이를 통해 이름이 같은 다른 패키지가 아니라 GitHub의 공식 Spec Kit 빌드를 실행하고 있는지 확인할 수 있습니다.

**최신 상태 유지:** 주기적으로 `specify self check`를 실행하여 새로운 릴리스가 있는지 확인하세요. 이 명령은 읽기 전용이며 설치를 절대 변경하지 않습니다. 업그레이드할 준비가 되면 [업그레이드 가이드](./upgrade.md)를 따르세요.

초기화 후에는 코딩 에이전트에서 다음 명령을 사용할 수 있습니다:

- `/speckit.specify` - 명세 작성
- `/speckit.plan` - 구현 계획 생성
- `/speckit.tasks` - 실행 가능한 작업으로 분해
- `/speckit.implement` - 구현 작업 실행
- `/speckit.analyze` - 아티팩트 간 일관성 검증
- `/speckit.clarify` - 모호한 부분을 식별하고 해결
- `/speckit.checklist` - 품질 체크리스트 생성
- `/speckit.constitution` - 프로젝트 원칙 생성 또는 업데이트
- `/speckit.converge` - 아티팩트 대비 코드베이스 상태를 평가하고 남은 작업을 추가
- `/speckit.taskstoissues` - 작업을 이슈로 변환

스크립트는 선택한 스크립트 유형에 맞는 하위 디렉터리에 설치됩니다:

- `.specify/scripts/bash/` — `.sh` 스크립트 포함 (Linux/macOS 기본값)
- `.specify/scripts/powershell/` — `.ps1` 스크립트 포함 (Windows 기본값)

## 문제 해결

### 엔터프라이즈 / 폐쇄망 설치

환경에서 PyPI나 GitHub 접근이 차단된 경우, 이동식 wheel 번들을 만드는 단계별 지침은 [엔터프라이즈 / 폐쇄망 설치](install/air-gapped.md) 가이드를 참고하세요.

### Linux에서의 Git Credential Manager

Linux에서 Git 인증에 문제가 있다면, Git Credential Manager 설정 방법은 [폐쇄망 설치 가이드](install/air-gapped.md#git-credential-manager-on-linux)를 참고하세요.
