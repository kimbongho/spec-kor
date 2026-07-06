# 로컬 개발 가이드

이 가이드는 릴리스를 배포하거나 먼저 `main`에 커밋하지 않고도 `specify` CLI를 로컬에서 반복 개발하는 방법을 설명합니다.

> 이제 스크립트에는 Bash(`.sh`)와 PowerShell(`.ps1`) 버전이 모두 있습니다. `--script sh|ps`를 지정하지 않으면 CLI가 OS에 따라 자동으로 선택합니다.

## 1. 클론하고 브랜치 전환하기

```bash
git clone https://github.com/github/spec-kit.git
cd spec-kit
# 기능 브랜치에서 작업
git checkout -b your-feature-branch
```

## 2. CLI를 직접 실행하기 (가장 빠른 피드백)

아무것도 설치하지 않고 모듈 진입점을 통해 CLI를 실행할 수 있습니다:

```bash
# 저장소 루트에서
python -m src.specify_cli --help
python -m src.specify_cli init demo-project --integration claude --ignore-agent-tools --script sh
```

스크립트 파일 방식으로 실행하는 것을 선호한다면(셔뱅 사용):

```bash
python src/specify_cli/__init__.py init demo-project --script ps
```

## 3. 편집 가능 설치 사용하기 (격리된 환경)

`uv`를 사용해 격리된 환경을 만들면 최종 사용자와 동일하게 의존성이 해석됩니다:

```bash
# 가상 환경 생성 및 활성화 (uv가 .venv를 자동으로 관리)
uv venv
source .venv/bin/activate  # 또는 Windows PowerShell: .venv\Scripts\Activate.ps1

# 프로젝트를 편집 가능 모드로 설치
uv pip install -e .

# 이제 'specify' 진입점을 사용할 수 있습니다
specify --help
```

편집 가능 모드이므로 코드를 수정한 후 재실행할 때 재설치가 필요하지 않습니다.

## 4. Git에서 uvx로 직접 실행하기 (현재 브랜치)

`uvx`는 로컬 경로(또는 Git 참조)에서 실행하여 사용자 흐름을 시뮬레이션할 수 있습니다:

```bash
uvx --from . specify init demo-uvx --integration copilot --ignore-agent-tools --script sh
```

병합하지 않고도 특정 브랜치를 uvx로 지정할 수 있습니다:

```bash
# 먼저 작업 브랜치를 푸시
git push origin your-feature-branch
uvx --from git+https://github.com/github/spec-kit.git@your-feature-branch specify init demo-branch-test --script ps
```

### 4a. 절대 경로로 uvx 사용하기 (어디서나 실행)

다른 디렉터리에 있다면 `.` 대신 절대 경로를 사용하세요:

```bash
uvx --from /mnt/c/GitHub/spec-kit specify --help
uvx --from /mnt/c/GitHub/spec-kit specify init demo-anywhere --integration copilot --ignore-agent-tools --script sh
```

편의를 위해 환경 변수를 설정할 수 있습니다:

```bash
export SPEC_KIT_SRC=/mnt/c/GitHub/spec-kit
uvx --from "$SPEC_KIT_SRC" specify init demo-env --integration copilot --ignore-agent-tools --script ps
```

(선택 사항) 셸 함수를 정의합니다:

```bash
specify-dev() { uvx --from /mnt/c/GitHub/spec-kit specify "$@"; }
# 이후
specify-dev --help
```

## 5. 스크립트 권한 로직 테스트하기

`init`을 실행한 후, POSIX 시스템에서 셸 스크립트가 실행 가능한지 확인하세요:

```bash
ls -l scripts | grep .sh
# 소유자 실행 권한 비트가 있어야 합니다 (예: -rwxr-xr-x)
```

Windows에서는 대신 `.ps1` 스크립트를 사용합니다(chmod 불필요).

## 6. 내장 통합 스캐폴드하기

integration scaffold 명령을 사용하면 새로운 내장 통합을 위한 초기 Python 패키지와
테스트 골격을 생성할 수 있습니다:

```bash
specify integration scaffold my-agent --type markdown
specify integration scaffold my-agent --type toml
specify integration scaffold my-agent --type yaml
specify integration scaffold my-agent --type skills
```

하이픈이 포함된 키는 Python에서 안전한 패키지 이름으로 변환됩니다. 예를 들어
`my-agent`는 `src/specify_cli/integrations/my_agent/`와
`tests/integrations/test_integration_my_agent.py`를 생성합니다.

스캐폴드는 통합을 자동으로 등록하지 않습니다. 생성된 메타데이터를 검토한 후
`src/specify_cli/integrations/__init__.py`에 import와 `_register()` 호출을 추가하세요.

## 7. Lint / 기본 점검 실행하기

CI는 `ruff check src/`를 강제하므로(`.github/workflows/test.yml` 참고), 푸시하기 전에 로컬에서 실행하세요:

```bash
uvx ruff check src/
```

import 가능 여부를 빠르게 점검할 수도 있습니다:

```bash
python -c "import specify_cli; print('Import OK')"
```

## 8. 로컬에서 Wheel 빌드하기 (선택 사항)

게시하기 전에 패키징을 검증하세요:

```bash
uv build
ls dist/
```

필요하다면 빌드된 아티팩트를 새 임시 환경에 설치해 보세요.

## 9. 임시 작업 공간 사용하기

지저분한 디렉터리에서 `init --here`를 테스트할 때는 임시 작업 공간을 만드세요:

```bash
mkdir /tmp/spec-test && cd /tmp/spec-test
python -m src.specify_cli init --here --integration claude --ignore-agent-tools --script sh  # 저장소를 여기에 복사한 경우
```

또는 더 가벼운 샌드박스를 원한다면 수정된 CLI 부분만 복사하세요.

## 10. 네트워크 / TLS 문제 디버깅하기

> **지원 종료:** `--skip-tls` 플래그는 이제 아무 동작도 하지 않습니다.
> 이전에는 로컬 테스트 중 TLS 검증을 우회하는 데 사용되었습니다.
> TLS 오류가 발생한다면(예: 사내 네트워크에서), 대신
> 환경의 인증서 저장소나 프록시를 설정하세요.
>
> 예를 들어 `SSL_CERT_FILE`을 설정하거나 `HTTPS_PROXY` / `HTTP_PROXY`를 구성하세요.

## 11. 빠른 편집 루프 요약

| 작업 | 명령 |
|--------|---------|
| CLI 직접 실행 | `python -m src.specify_cli --help` |
| 편집 가능 설치 | `uv pip install -e .` 후 `specify ...` |
| 로컬 uvx 실행 (저장소 루트) | `uvx --from . specify ...` |
| 로컬 uvx 실행 (절대 경로) | `uvx --from /mnt/c/GitHub/spec-kit specify ...` |
| Git 브랜치 uvx | `uvx --from git+URL@branch specify ...` |
| Wheel 빌드 | `uv build` |

## 12. 정리하기

빌드 아티팩트 / 가상 환경을 빠르게 제거합니다:

```bash
rm -rf .venv dist build *.egg-info
```

## 13. 흔한 문제

| 증상 | 해결 방법 |
|---------|-----|
| `ModuleNotFoundError: typer` | `uv pip install -e .` 실행 |
| 스크립트 실행 불가 (Linux) | init을 다시 실행하거나 `chmod +x scripts/*.sh` |
| Git 명령을 사용할 수 없음 | `specify extension add git`으로 git 확장 설치 |
| 잘못된 스크립트 유형 다운로드됨 | `--script sh` 또는 `--script ps`를 명시적으로 지정 |
| 사내 네트워크에서 TLS 오류 | 환경의 인증서 저장소나 프록시를 설정하세요. `--skip-tls` 플래그는 지원 종료되었으며 아무 효과가 없습니다. |

## 14. 다음 단계

- 문서를 업데이트하고 수정한 CLI로 Quick Start를 진행해 보세요
- 만족스러우면 PR을 여세요
- (선택 사항) 변경 사항이 `main`에 반영되면 릴리스에 태그를 다세요
