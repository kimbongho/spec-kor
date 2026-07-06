# 업그레이드 가이드

> Spec Kit이 설치되어 있고 새로운 기능, 버그 수정, 업데이트된 슬래시 명령을 사용하기 위해 최신 버전으로 업그레이드하려고 합니다. 이 가이드는 CLI 도구 업그레이드와 프로젝트 파일 업데이트를 모두 다룹니다.

---

## 빠른 참조

| 업그레이드 대상 | 명령 | 사용 시점 |
|----------------|---------|-------------|
| **CLI 도구 (권장)** | `specify self upgrade` | 최신 안정 릴리스로 그 자리에서 업그레이드. `uv tool`로 설치했는지 `pipx`로 설치했는지 자동 감지합니다. |
| **CLI 도구 — 특정 버전 고정** | `specify self upgrade --tag vX.Y.Z[suffix]` | 최신 안정 버전이 아닌 특정 릴리스 태그로 업그레이드. 접미사는 dev, alpha/beta/rc, 그리고/또는 빌드 메타데이터 형식으로 제한됩니다. |
| **CLI 도구 — 수동 대체 방법** | `uv tool install specify-cli --force --from git+https://github.com/github/spec-kit.git@vX.Y.Z` | `specify self upgrade`를 사용할 수 없을 때(구버전 설치) 또는 설치 과정을 명시적으로 제어하고 싶을 때. |
| **CLI 도구 — 수동 대체 방법 (pipx)** | `pipx install --force git+https://github.com/github/spec-kit.git@vX.Y.Z` | pipx 설치의 경우 위와 동일합니다. |
| **프로젝트 파일** | `specify init --here --force --integration <your-agent>` | 프로젝트의 슬래시 명령, 템플릿, 스크립트 업데이트 |
| **둘 다** | CLI 업그레이드 후 프로젝트 업데이트 실행 | 주요 버전 업데이트 시 권장 |

---

## 1부: CLI 도구 업그레이드

CLI 도구(`specify`)는 프로젝트 파일과 별개입니다. 최신 기능과 버그 수정을 받으려면 업그레이드하세요.

### 권장: `specify self upgrade`

CLI에는 일반적인 경우를 자동으로 처리하는 두 가지 자체 관리 명령이 포함되어 있습니다:

```bash
# 새 릴리스가 있는지 확인 (읽기 전용 — 아무것도 변경하지 않음)
specify self check

# 실제로 업그레이드하지 않고 실행될 내용 미리 보기
specify self upgrade --dry-run

# 최신 안정 릴리스로 그 자리에서 업그레이드 (uv tool인지 pipx 설치인지 자동 감지)
specify self upgrade

# 또는 특정 릴리스 태그를 고정 (vX.Y.Z[suffix]를 원하는 태그로 교체)
specify self upgrade --tag vX.Y.Z[suffix]
```

단순히 `specify self upgrade`만 실행하면 `pip install -U`나 `npm update` 같은 명령의 프롬프트 없는 동작 방식과 마찬가지로 즉시 실행됩니다. CLI는 실행 환경을 `uv tool`, `pipx`, `uvx (일시적)`, 소스 체크아웃, 또는 지원되지 않음 중 하나로 분류합니다. `uv tool`과 `pipx`만 자동으로 업그레이드되며, `uv tool` 설치의 경우 내부적으로 `uv tool install specify-cli --force --from <git ref>`를 실행하여 고정된 릴리스 태그가 동작하도록 합니다. 그 외 경로는 경로별 안내를 출력하고 아무것도 건드리지 않은 채 0으로 종료합니다.

고정 태그는 `vMAJOR.MINOR.PATCH`로 시작해야 합니다. 선택적 접미사는 `v1.0.0-rc1`, `v0.8.0.dev0`, `v0.8.0+build.42`, 또는 조합 형태인 `v1.0.0-rc1+build.42`처럼 dev, alpha/beta/rc, 그리고/또는 빌드 메타데이터 형식으로 제한됩니다. 브랜치 이름, 해시 참조, `latest`, 그리고 `v` 없는 순수 버전은 거부됩니다.

`SPECIFY_UPGRADE_TIMEOUT_SECS`를 설정하면 설치 프로그램 하위 프로세스가 실행될 수 있는 최대 시간을 제한할 수 있습니다(기본값: 제한 없음 — 필요하면 `Ctrl+C`로 중단). 이 내부 타임아웃이 발동하면 `specify self upgrade`는 종료 코드 124를 반환하고 설치 프로그램 하위 프로세스를 기다리다 시간 초과되었음을, 설정된 타임아웃과 수동 재시도 명령과 함께 보고합니다. 실제 설치 프로그램의 종료 코드 124는 `Upgrade failed. Installer exit code: 124.`라는 메시지와 함께 그대로 전달되므로, 스크립트는 종료 코드 124를 모호한 것으로 취급하고 두 경우를 구분해야 할 때 메시지를 확인해야 합니다.

설치된 CLI가 `specify self upgrade`가 도입되기 이전의 릴리스라면 아래의 수동 대체 방법을 사용하세요. 이 명령들은 설치 프로그램 명령을 명시적으로 제어하고 싶을 때도 유용합니다.

### `uv tool install`로 설치한 경우

특정 릴리스로 업그레이드합니다([Releases](https://github.com/github/spec-kit/releases)에서 최신 태그를 확인하세요):

```bash
uv tool install specify-cli --force --from git+https://github.com/github/spec-kit.git@vX.Y.Z
```

### 일회성 `uvx` 명령을 사용하는 경우

원하는 릴리스 태그를 지정하세요:

```bash
uvx --from git+https://github.com/github/spec-kit.git@vX.Y.Z specify init --here --integration copilot
```

`uvx`는 해당 단일 명령에 대해서만 Spec Kit의 임시 복사본을 실행합니다. `uv tool install`, `pipx`, 또는 다른 도구 관리자로 설치된 영구적인 `specify`를 업데이트하지 않습니다. 새 기능이 `uvx`를 통해서는 동작하는데 로컬 `specify`가 여전히 이전 버전을 표시한다면, 설치 방법에 맞는 명령으로 영구 CLI를 업그레이드하세요.

### `pipx`로 설치한 경우

특정 릴리스로 업그레이드합니다:

```bash
pipx install --force git+https://github.com/github/spec-kit.git@vX.Y.Z
```

### 업그레이드 확인하기

```bash
# CLI가 정상 동작하는지 확인하고 설치된 도구를 표시
specify check

# 설치된 버전을 최신 GitHub 릴리스와 비교하여 확인
specify self check
```

`specify check`는 주변 도구 환경을 보여주고, `specify self check`는 읽기 전용으로 현재 최신 릴리스인지(`Up to date: X.Y.Z`) 또는 릴리스 사이에 새 버전이 나왔는지를 알려줍니다.

---

## 2부: 프로젝트 파일 업데이트

Spec Kit이 새로운 기능(새 슬래시 명령이나 업데이트된 템플릿 등)을 릴리스하면 프로젝트의 Spec Kit 파일을 새로 고쳐야 합니다.

### 무엇이 업데이트되나요?

`specify init --here --force`를 실행하면 다음이 업데이트됩니다:

- ✅ **슬래시 명령 파일** (`.claude/commands/`, `.github/prompts/` 등)
- ✅ **스크립트 파일** (`.specify/scripts/`) — **`--force`가 있을 때만**; 없으면 누락된 파일만 추가됩니다
- ✅ **템플릿 파일** (`.specify/templates/`) — **`--force`가 있을 때만**; 없으면 누락된 파일만 추가됩니다
- ✅ **공유 메모리 파일** (`.specify/memory/`) - **⚠️ 아래 경고를 참고하세요**

### 무엇이 안전하게 유지되나요?

다음 파일들은 업그레이드로 **절대 건드려지지 않습니다** — 템플릿 패키지에는 이 파일들이 아예 포함되어 있지 않습니다:

- ✅ **여러분의 명세** (`specs/001-my-feature/spec.md` 등) - **안전함이 확인됨**
- ✅ **여러분의 구현 계획** (`specs/001-my-feature/plan.md`, `tasks.md` 등) - **안전함이 확인됨**
- ✅ **여러분의 소스 코드** - **안전함이 확인됨**
- ✅ **여러분의 git 히스토리** - **안전함이 확인됨**

`specs/` 디렉터리는 템플릿 패키지에서 완전히 제외되며 업그레이드 중에 절대 수정되지 않습니다.

### 업데이트 명령

프로젝트 디렉터리 안에서 다음을 실행하세요:

```bash
specify init --here --force --integration <your-agent>
```

`<your-agent>`를 사용 중인 AI 코딩 에이전트로 바꾸세요. [지원되는 AI 코딩 에이전트 통합](reference/integrations.md) 목록을 참고하세요.

**예시:**

```bash
specify init --here --force --integration copilot
```

### `--force` 플래그 이해하기

`--force` 없이 실행하면 CLI가 경고를 표시하고 확인을 요청합니다:

```text
Warning: Current directory is not empty (25 items)
Template files will be merged with existing content and may overwrite existing files
Proceed? [y/N]
```

`--force`가 있으면 확인 절차를 건너뛰고 즉시 진행합니다. 또한 설치된 Spec Kit 릴리스의 최신 버전으로 **공유 인프라 파일**(`.specify/scripts/`와 `.specify/templates/`)을 **덮어씁니다**.

`--force`가 없으면 이미 존재하는 공유 인프라 파일은 건너뜁니다 — CLI는 건너뛴 파일 목록을 경고로 출력하여 어떤 파일이 업데이트되지 않았는지 알려줍니다.

**중요: `specs/` 디렉터리는 항상 안전합니다.** `--force` 플래그는 템플릿 파일(명령, 스크립트, 템플릿, 메모리)에만 영향을 미칩니다. `specs/`에 있는 기능 명세, 계획, 작업은 업그레이드 패키지에 절대 포함되지 않으며 덮어써질 수 없습니다.

---

## ⚠️ 중요한 경고

### 1. Constitution 파일이 덮어써짐

**알려진 문제:** 현재 `specify init --here --force`는 `.specify/memory/constitution.md`를 기본 템플릿으로 덮어써서 여러분이 커스터마이즈한 내용을 지워버립니다.

**해결 방법:**

```bash
# 1. 업그레이드 전에 constitution을 백업
cp .specify/memory/constitution.md .specify/memory/constitution-backup.md

# 2. 업그레이드 실행
specify init --here --force --integration copilot

# 3. 커스터마이즈한 constitution 복원
mv .specify/memory/constitution-backup.md .specify/memory/constitution.md
```

또는 git을 사용해 복원할 수 있습니다:

```bash
# 업그레이드 후 git 히스토리에서 복원
git restore .specify/memory/constitution.md
```

### 2. 커스텀 스크립트 또는 템플릿 수정 사항

`.specify/scripts/`나 `.specify/templates/` 안의 파일을 커스터마이즈했다면 `--force` 플래그가 이를 덮어씁니다. 먼저 백업하세요:

```bash
# 커스텀 템플릿과 스크립트를 백업
cp -r .specify/templates .specify/templates-backup
cp -r .specify/scripts .specify/scripts-backup

# 업그레이드 후 변경 사항을 수동으로 다시 병합
```

### 3. 중복된 슬래시 명령 (IDE 기반 에이전트)

Kilo Code, Cline 같은 일부 IDE 기반 에이전트는 업그레이드 후 **중복된 슬래시 명령**을 표시할 수 있습니다 — 이전 버전과 새 버전이 모두 나타납니다.

**해결책:** 에이전트 폴더에서 이전 명령 파일을 수동으로 삭제하세요.

**Kilo Code 예시:**

```bash
# 에이전트의 명령 폴더로 이동
cd .kilocode/workflows/

# 파일 목록을 확인하고 중복을 식별
ls -la

# 이전 버전 삭제 (예시 파일명 - 실제와 다를 수 있음)
rm speckit.specify-old.md
rm speckit.plan-v1.md
```

IDE를 재시작하여 명령 목록을 새로 고치세요.

---

## 흔한 시나리오

### 시나리오 1: "새 슬래시 명령만 원해요"

```bash
# CLI 업그레이드 (uv tool 또는 pipx 설치를 자동 감지)
specify self upgrade

# 새 명령을 받기 위해 프로젝트 파일 업데이트
specify init --here --force --integration copilot

# 커스터마이즈했다면 constitution 복원
git restore .specify/memory/constitution.md
```

### 시나리오 2: "템플릿과 constitution을 커스터마이즈했어요"

```bash
# 1. 커스터마이즈 내용 백업
cp .specify/memory/constitution.md /tmp/constitution-backup.md
cp -r .specify/templates /tmp/templates-backup

# 2. CLI 업그레이드
specify self upgrade

# 3. 프로젝트 업데이트
specify init --here --force --integration copilot

# 4. 커스터마이즈 내용 복원
mv /tmp/constitution-backup.md .specify/memory/constitution.md
# 필요하다면 템플릿 변경 사항을 수동으로 병합
```

### 시나리오 3: "IDE에서 중복된 슬래시 명령이 보여요"

이는 Kilo Code, Cline 등 IDE 기반 에이전트에서 발생합니다.

```bash
# 에이전트 폴더 찾기 (예: .kilocode/workflows/)
cd .kilocode/workflows/

# 모든 파일 목록 확인
ls -la

# 이전 명령 파일 삭제
rm speckit.old-command-name.md

# IDE 재시작
```

### 시나리오 4: "git 확장을 원하지 않아요"

이제 git 확장은 옵트인 방식이므로, 명시적으로 추가하지 않는 한 업그레이드 시 설치되지 않습니다.

```bash
# 커스터마이즈한 파일을 수동으로 백업
cp .specify/memory/constitution.md .specify/memory/constitution.backup.md

# 업그레이드 실행
specify init --here --force --integration copilot

# 커스터마이즈 내용 복원
mv .specify/memory/constitution.backup.md .specify/memory/constitution.md
```

나중에 git 확장의 명령과 훅을 사용하고 싶다면 명시적으로 설치하세요:

```bash
specify extension add git
```

Git을 사용하지 않는 프로젝트도 계획 관련 명령을 실행하기 전에 `SPECIFY_FEATURE_DIRECTORY`를 기능 디렉터리 경로로 설정하면 Spec Kit과 함께 사용할 수 있습니다:

```bash
# Bash/Zsh
export SPECIFY_FEATURE_DIRECTORY="specs/001-my-feature"

# PowerShell
$env:SPECIFY_FEATURE_DIRECTORY = "specs/001-my-feature"
```

또는 `.specify/feature.json`을 자동으로 생성하는 `/speckit.specify` 명령을 실행하세요.

---

## 문제 해결

### "업그레이드 후 슬래시 명령이 표시되지 않아요"

**원인:** 에이전트가 명령 파일을 다시 불러오지 않았습니다.

**해결책:**

1. **IDE/에디터를 완전히 재시작**하세요(단순히 창을 새로 고치는 것이 아니라)
2. **CLI 기반 에이전트의 경우**, 파일이 존재하는지 확인하세요:

   ```bash
   ls -la .claude/commands/      # Claude Code
   ls -la .gemini/commands/      # Gemini
   ls -la .cursor/skills/      # Cursor
   ls -la .pi/prompts/           # Pi Coding Agent
   ls -la .omp/commands/         # Oh My Pi
   ```

3. **에이전트별 설정을 확인하세요:**
   - Codex는 `CODEX_HOME` 환경 변수가 필요합니다
   - 일부 에이전트는 워크스페이스 재시작이나 캐시 지우기가 필요합니다

### "constitution 커스터마이즈 내용을 잃어버렸어요"

**해결책:** git이나 백업에서 복원하세요:

```bash
# 업그레이드 전에 커밋했다면
git restore .specify/memory/constitution.md

# 수동으로 백업했다면
cp /tmp/constitution-backup.md .specify/memory/constitution.md
```

**예방:** 업그레이드 전에는 항상 `constitution.md`를 커밋하거나 백업하세요.

### "Warning: Current directory is not empty"

**전체 경고 메시지:**

```text
Warning: Current directory is not empty (25 items)
Template files will be merged with existing content and may overwrite existing files
Do you want to continue? [y/N]
```

**이 메시지의 의미:**

이 경고는 이미 파일이 있는 디렉터리에서 `specify init --here`(또는 `specify init .`)를 실행할 때 나타납니다. 다음을 알려줍니다:

1. **디렉터리에 기존 콘텐츠가 있음** - 예시에서는 25개의 파일/폴더
2. **파일이 병합됨** - 새 템플릿 파일이 기존 파일과 나란히 추가됨
3. **일부 파일이 덮어써질 수 있음** - 이미 Spec Kit 파일(`.claude/`, `.specify/` 등)이 있다면 새 버전으로 교체됩니다

**무엇이 덮어써지나요:**

Spec Kit 인프라 파일만 해당됩니다:

- 에이전트 명령 파일 (`.claude/commands/`, `.github/prompts/` 등)
- `.specify/scripts/`의 스크립트
- `.specify/templates/`의 템플릿
- `.specify/memory/`의 메모리 파일(constitution 포함)

**건드려지지 않는 것:**

- 여러분의 `specs/` 디렉터리(명세, 계획, 작업)
- 여러분의 소스 코드 파일
- 여러분의 `.git/` 디렉터리와 git 히스토리
- Spec Kit 템플릿에 속하지 않는 다른 모든 파일

**대응 방법:**

- **`y`를 입력하고 Enter** - 병합을 진행합니다(업그레이드하는 경우 권장)
- **`n`을 입력하고 Enter** - 작업을 취소합니다
- **`--force` 플래그 사용** - 이 확인을 완전히 건너뜁니다:

  ```bash
  specify init --here --force --integration copilot
  ```

**이 경고가 나타나는 경우:**

- ✅ 기존 Spec Kit 프로젝트를 업그레이드할 때 **예상되는 동작**
- ✅ 기존 코드베이스에 Spec Kit을 추가할 때 **예상되는 동작**
- ⚠️ 빈 디렉터리에 새 프로젝트를 만드는 것으로 생각했다면 **예상치 못한 동작**

**예방 팁:** 업그레이드 전에 `.specify/memory/constitution.md`를 커스터마이즈했다면 커밋하거나 백업하세요.

### "CLI 업그레이드가 제대로 동작하지 않는 것 같아요"

명령이 이전 버전의 Spec Kit처럼 동작한다면, 먼저 CLI 자체에 물어보세요:

```bash
# 읽기 전용 — "Up to date: X.Y.Z" 또는 "Update available: X.Y.Z → vY.Z.W"를 출력
specify self check

# 업그레이드가 사용할 설치 방법, 현재 버전, 대상 태그를 미리 보기
specify self upgrade --dry-run
```

`specify check`는 오프라인 환경 스캔이고, `specify self check`는 CLI 버전 조회입니다.

`self check`에서 잘못된 버전이 표시된다면 설치 상태를 확인하세요:

```bash
# 설치된 도구 확인
uv tool list

# specify-cli가 표시되어야 합니다

# 경로 확인
which specify

# uv tool 설치 디렉터리를 가리켜야 합니다
```

찾을 수 없다면 다시 설치하세요:

```bash
uv tool uninstall specify-cli
uv tool install specify-cli --from git+https://github.com/github/spec-kit.git
```

### "프로젝트를 열 때마다 specify를 실행해야 하나요?"

**간단한 답변:** 아니요, 프로젝트당 한 번만(또는 업그레이드할 때만) `specify init`을 실행하면 됩니다.

**설명:**

`specify` CLI 도구는 다음 용도로 사용됩니다:

- **초기 설정:** 프로젝트에 Spec Kit을 부트스트랩하는 `specify init`
- **업그레이드:** 템플릿과 명령을 업데이트하는 `specify init --here --force`
- **진단:** 도구 설치를 확인하는 `specify check`

`specify init`을 실행하고 나면 (`/speckit.specify`, `/speckit.plan` 등) 슬래시 명령은 프로젝트의 에이전트 폴더(`.claude/`, `.github/prompts/`, `.pi/prompts/`, `.omp/commands/` 등)에 **영구적으로 설치**됩니다. AI 코딩 에이전트는 이 명령 파일을 직접 읽으므로 `specify`를 다시 실행할 필요가 없습니다.

**에이전트가 슬래시 명령을 인식하지 못한다면:**

1. **명령 파일이 존재하는지 확인하세요:**

   ```bash
   # GitHub Copilot의 경우
   ls -la .github/prompts/

   # Claude의 경우
   ls -la .claude/commands/

   # Pi의 경우
   ls -la .pi/prompts/

   # Oh My Pi의 경우
   ls -la .omp/commands/
   ```

2. **IDE/에디터를 완전히 재시작하세요**(단순히 창을 새로 고치는 것이 아니라)

3. `specify init`을 실행한 **올바른 디렉터리**에 있는지 확인하세요

4. **일부 에이전트의 경우**, 워크스페이스를 다시 로드하거나 캐시를 지워야 할 수 있습니다

**관련 문제:** Copilot이 로컬 파일을 열지 못하거나 예상치 못하게 PowerShell 명령을 사용한다면, 이는 일반적으로 `specify`와 무관한 IDE 컨텍스트 문제입니다. 다음을 시도해 보세요:

- VS Code 재시작
- 파일 권한 확인
- 워크스페이스 폴더가 올바르게 열려 있는지 확인

---

## 버전 호환성

Spec Kit은 주요 릴리스에 대해 시맨틱 버저닝을 따릅니다. CLI와 프로젝트 파일은 동일한 주요 버전 내에서 호환되도록 설계되었습니다.

**모범 사례:** 주요 버전이 변경될 때 CLI와 프로젝트 파일을 함께 업그레이드하여 동기화 상태를 유지하세요.

---

## 다음 단계

업그레이드 후:

- **새 슬래시 명령 테스트:** `/speckit.constitution`이나 다른 명령을 실행하여 모든 것이 제대로 작동하는지 확인하세요
- **릴리스 노트 검토:** 새로운 기능과 호환성이 깨지는 변경 사항은 [GitHub Releases](https://github.com/github/spec-kit/releases)에서 확인하세요
- **워크플로 업데이트:** 새 명령이 추가되었다면 팀의 개발 워크플로를 업데이트하세요
- **문서 확인:** 업데이트된 가이드는 [github.io/spec-kit](https://github.github.io/spec-kit/)를 방문하세요
