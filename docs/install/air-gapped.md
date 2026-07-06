# 엔터프라이즈 / 에어갭 설치

환경이 PyPI나 GitHub 접근을 차단하는 경우, 인터넷에 연결된 머신에서 이동
가능한 wheel 번들을 만들어 에어갭 대상 머신으로 전송할 수 있습니다.

## 1단계: 연결된 머신에서 wheel 빌드하기

> **중요:** `pip download`는 플랫폼별 wheel을 해석합니다(예: PyYAML은 네이티브
> 확장을 포함합니다). 이 단계는 에어갭 대상과 **동일한 OS 및 Python 버전**을
> 가진 머신에서 실행해야 합니다. 여러 플랫폼을 지원해야 한다면, 각 대상
> OS(Linux, macOS, Windows) 및 Python 버전에 대해 이 단계를 반복하십시오.

```bash
# Clone the repository
git clone https://github.com/github/spec-kit.git
cd spec-kit

# Build the wheel
pip install build
python -m build --wheel --outdir dist/

# Download the wheel and all its runtime dependencies
pip download -d dist/ dist/specify_cli-*.whl
```

## 2단계: `dist/` 디렉터리 전송하기

`dist/` 디렉터리 전체(`specify-cli` wheel과 모든 의존성 wheel 포함)를 USB,
네트워크 공유, 또는 기타 승인된 전송 방법을 통해 대상 머신으로 복사하십시오.

## 3단계: 에어갭 머신에 설치하기

```bash
pip install --no-index --find-links=./dist specify-cli
```

## 4단계: 프로젝트 초기화하기

네트워크 접근이 필요하지 않습니다. 기본적으로 번들에 포함된 에셋이
사용됩니다.

```bash
specify init my-project --integration copilot
```

> **참고:** Python 3.11 이상이 필요합니다.

> **Windows 참고:** 오프라인 스캐폴딩에는 Windows PowerShell 5.x
> (`powershell.exe`)가 아니라 PowerShell 7+ (`pwsh`)가 필요합니다.
> https://aka.ms/powershell 에서 설치하십시오.

## Linux에서 Git Credential Manager 사용하기

Linux에서 Git 인증 문제가 있는 경우, Git Credential Manager를 설치할 수
있습니다.

```bash
#!/usr/bin/env bash
set -e
echo "Downloading Git Credential Manager v2.6.1..."
wget https://github.com/git-ecosystem/git-credential-manager/releases/download/v2.6.1/gcm-linux_amd64.2.6.1.deb
echo "Installing Git Credential Manager..."
sudo dpkg -i gcm-linux_amd64.2.6.1.deb
echo "Configuring Git to use GCM..."
git config --global credential.helper manager
echo "Cleaning up..."
rm gcm-linux_amd64.2.6.1.deb
```
