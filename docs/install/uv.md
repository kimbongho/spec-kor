# uv 설치하기

[uv](https://docs.astral.sh/uv/)는 [Astral](https://astral.sh/)이 만든
빠른 Python 패키지 관리자입니다. Spec Kit은 전역 Python 환경을 오염시키지
않고 `specify` CLI를 실행하기 위해 `uv`를(`uvx` 또는 `uv tool install`을
통해) 사용합니다.

> [!NOTE]
> **이미 uv가 있나요?** `uv --version`을 실행해 설치되어 있는지 확인한 후
> [설치 가이드](../installation.md)로 돌아가십시오.

## 설치

### macOS와 Linux — 독립형 설치 프로그램

macOS나 Linux에 uv를 설치하는 가장 빠른 방법은 공식 셸 스크립트입니다.

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

스크립트가 끝나면, 설치 프로그램이 출력한 안내에 따라 uv를 `PATH`에 추가한
다음 새 터미널을 여십시오.

### Windows — 독립형 설치 프로그램

**명령 프롬프트나 PowerShell**에서 다음을 실행하십시오.

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

스크립트가 끝나면 새 터미널을 열어 `uv` 바이너리가 `PATH`에 반영되도록
하십시오.

### macOS — Homebrew

```bash
brew install uv
```

### Windows — WinGet

```powershell
winget install --id=astral-sh.uv -e
```

### Windows — Scoop

```powershell
scoop install uv
```

## 확인

uv가 설치되어 `PATH`에 있는지 확인하십시오.

```bash
uv --version
```

`uv 0.x.y (...)`와 비슷한 출력이 표시되어야 합니다.

## 추가 자료

고급 옵션(자체 업데이트, 프록시 설정, 제거 등)은 공식
[uv 설치 문서](https://docs.astral.sh/uv/getting-started/installation/)를
참고하십시오.
