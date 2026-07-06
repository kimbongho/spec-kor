# 문서

이 폴더에는 [DocFX](https://dotnet.github.io/docfx/)로 빌드되는 Spec Kit 문서 소스 파일이 들어 있습니다.

## 로컬에서 빌드하기

문서를 로컬에서 빌드하려면:

1. DocFX 설치:

   ```bash
   dotnet tool install -g docfx
   ```

2. 문서 빌드:

   ```bash
   cd docs
   docfx docfx.json --serve
   ```

3. 브라우저에서 `http://localhost:8080`을 열어 문서를 확인합니다.

## 구조

- `docfx.json` - DocFX 설정 파일
- `index.md` - 메인 문서 홈페이지
- `toc.yml` - 목차 설정 파일
- `installation.md` - 설치 가이드
- `quickstart.md` - 빠른 시작 가이드
- `_site/` - 생성된 문서 출력물 (git에서 무시됨)

## 배포

`main` 브랜치에 변경 사항이 푸시되면 문서가 자동으로 빌드되어 GitHub Pages에 배포됩니다. 워크플로는 `.github/workflows/docs.yml`에 정의되어 있습니다.
