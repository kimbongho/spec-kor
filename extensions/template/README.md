# 확장 템플릿

Spec Kit 확장을 만들기 위한 시작 템플릿입니다.

## 빠른 시작

1. **이 템플릿을 복사**합니다:

   ```bash
   cp -r extensions/template my-extension
   cd my-extension
   ```

2. **`extension.yml`을 사용자 지정**합니다:
   - 확장 ID, 이름, 설명 변경
   - 작성자와 저장소 업데이트
   - 명령 정의

3. **명령을 생성**합니다:
   - `commands/` 디렉터리에 명령 파일 추가
   - YAML 프런트매터가 포함된 Markdown 형식 사용

4. **구성 템플릿을 생성**합니다:
   - 구성 옵션 정의
   - 모든 설정 문서화

5. **문서를 작성**합니다:
   - 사용 지침으로 README.md 업데이트
   - 예제 추가

6. **로컬에서 테스트**합니다:

   ```bash
   cd /path/to/spec-kit-project
   specify extension add --dev /path/to/my-extension
   ```

7. **게시**(선택 사항)합니다:
   - GitHub 저장소 생성
   - 릴리스 생성
   - 카탈로그에 제출(EXTENSION-PUBLISHING-GUIDE.md 참고)

## 이 템플릿에 포함된 파일

- `extension.yml` - 확장 매니페스트(이것을 사용자 지정하세요)
- `config-template.yml` - 구성 템플릿(이것을 사용자 지정하세요)
- `commands/example.md` - 예제 명령(이것을 교체하세요)
- `README.md` - 확장 문서(이것을 교체하세요)
- `LICENSE` - MIT 라이선스(이것을 검토하세요)
- `CHANGELOG.md` - 버전 이력(이것을 업데이트하세요)
- `.gitignore` - Git 무시 규칙

## 사용자 지정 체크리스트

- [ ] `extension.yml`을 확장 세부 정보로 업데이트
- [ ] 확장 ID를 자신의 확장 이름으로 변경
- [ ] 작성자 정보 업데이트
- [ ] 명령 정의
- [ ] `commands/`에 명령 파일 생성
- [ ] 구성 템플릿 업데이트
- [ ] 사용 지침이 담긴 README 작성
- [ ] 예제 추가
- [ ] 필요 시 LICENSE 업데이트
- [ ] 확장을 로컬에서 테스트
- [ ] git 저장소 생성
- [ ] 첫 릴리스 생성

## 도움이 필요하신가요?

- **개발 가이드**: EXTENSION-DEVELOPMENT-GUIDE.md 참고
- **API 레퍼런스**: EXTENSION-API-REFERENCE.md 참고
- **게시 가이드**: EXTENSION-PUBLISHING-GUIDE.md 참고
- **사용자 가이드**: EXTENSION-USER-GUIDE.md 참고

## 템플릿 버전

- 버전: 1.0.0
- 최종 업데이트: 2026-01-28
- 호환되는 Spec Kit 버전: >=0.1.0
