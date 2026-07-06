# pipx로 설치하기

[pipx](https://pipx.pypa.io/)는 Python CLI 애플리케이션을 격리된 환경에
설치하는 도구입니다. [uv](https://docs.astral.sh/uv/)를 필요로 하지
않습니다.

## Specify CLI 설치하기

안정성을 위해 특정 릴리스 태그를 고정하십시오(최신 태그는
[Releases](https://github.com/github/spec-kit/releases)에서 확인).

```bash
# Install a specific stable release (recommended — replace vX.Y.Z with the latest tag)
pipx install git+https://github.com/github/spec-kit.git@vX.Y.Z

# Or install latest from main (may include unreleased changes)
pipx install git+https://github.com/github/spec-kit.git
```

## 확인

```bash
specify version
```

## 업그레이드

```bash
pipx install --force git+https://github.com/github/spec-kit.git@vX.Y.Z
```

## 제거

```bash
pipx uninstall specify-cli
```

## 다음 단계

첫 프로젝트를 초기화하려면 [빠른 시작](../quickstart.md)으로 이동하십시오.
