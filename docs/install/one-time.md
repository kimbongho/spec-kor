# 일회성 사용 (uvx)

Spec Kit을 영구적으로 설치하지 않고 사용해보고 싶다면, `uvx`를 사용해 직접
실행하십시오. 이는 도구를 임시 환경에 다운로드하며, 명령이 끝나면 해당
환경은 폐기됩니다.

> [!NOTE]
> 아래 명령들은 **[uv](https://docs.astral.sh/uv/)**가 필요합니다.
> `command not found: uvx`가 표시된다면 [먼저 uv를 설치](uv.md)하십시오.

## Specify CLI 실행하기

```bash
# Create a new project (latest from main)
uvx --from git+https://github.com/github/spec-kit.git specify init <PROJECT_NAME>

# Or target a specific release (replace vX.Y.Z with a tag from Releases)
uvx --from git+https://github.com/github/spec-kit.git@vX.Y.Z specify init <PROJECT_NAME>

# Initialize in the current directory
uvx --from git+https://github.com/github/spec-kit.git specify init . --integration copilot

# Or use the --here flag
uvx --from git+https://github.com/github/spec-kit.git specify init --here --integration copilot
```

## 대신 영구 설치를 사용해야 하는 경우

Spec Kit을 정기적으로 사용할 계획이라면 영구 설치를 권장합니다.

- 도구가 설치된 상태로 유지되며 PATH에서 사용 가능합니다
- 매번 실행할 때마다 다시 다운로드하지 않습니다
- `uv tool list`, `uv tool upgrade`, `uv tool uninstall`로 더 나은 도구 관리가 가능합니다

영구 설치 방법은 메인 [설치 가이드](../installation.md)를 참고하십시오.
