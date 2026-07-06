# 커뮤니티 번들

> [!NOTE]
> 커뮤니티 번들은 각 작성자가 독립적으로 만들고 유지 관리합니다. 관리자는 제출된 메타데이터가 완전하고 형식이 올바른지만 확인하며, 번들 코드나 그것이 설치하는 구성 요소를 **검토, 감사, 보증, 지원하지 않습니다**. 설치 및 사용 전에 번들 매니페스트, 구성 요소 카탈로그, 소스 저장소를 직접 검토하고 본인의 판단하에 사용하세요.

번들은 확장, 프리셋, 워크플로, 스텝 등 기존 Spec Kit 구성 요소를 조합하여 하나의 역할 또는 팀 스택으로 만듭니다. 여러 개별 설치 명령을 따로 실행하는 대신, 검증된 구성 요소 세트를 한 번에 설치할 수 있어야 할 때 유용합니다.

승인된 커뮤니티 번들 항목은 커뮤니티 번들 카탈로그가 제공되는 대로 여기에 게시될 예정입니다. 번들을 검토용으로 제출하려면 [Bundle Submission](https://github.com/github/spec-kit/issues/new?template=bundle_submission.yml) 이슈를 등록하세요.

## 제출해야 할 것

번들 제출에는 다음이 포함되어야 합니다:

- 유효한 `bundle.yml` 매니페스트가 있는 공개 저장소.
- `specify bundle build`로 생성된 번들 아티팩트가 포함된 버전이 지정된 GitHub 릴리스.
- 의도한 역할, 설치되는 구성 요소, 필요한 카탈로그, 예상 워크플로를 설명하는 문서.
- 번들 메타데이터와 구성 요소 개수를 담은 제안된 카탈로그 항목.
- 깨끗한 Spec Kit 프로젝트에서의 테스트 증거.

## 구성 요소 해석

번들 카탈로그 항목은 번들 아티팩트를 다운로드할 위치를 설명하지만, 사용자가 이를 설치할 때 번들의 구성 요소 참조는 여전히 해석되어야 합니다. 참조는 번들에 포함된 구성 요소, 이미 설치된 구성 요소, 또는 활성화된 확장·프리셋·워크플로·스텝 카탈로그에서 해석될 수 있습니다.

번들이 기본 Spec Kit 카탈로그에서 제공되지 않는 구성 요소에 의존한다면, 필요한 카탈로그 URL을 제출물과 README에 포함하세요. 제출 전에 해당 카탈로그를 추가한 깨끗한 프로젝트에서 전체 설치 경로를 테스트하세요.

예시:

```bash
specify preset catalog add https://example.com/presets.json --name example-bundle --install-allowed
specify extension catalog add https://example.com/extensions.json --name example-bundle --install-allowed
curl -L -o example-bundle-1.0.0.zip https://example.com/example-bundle-1.0.0.zip
specify bundle install ./example-bundle-1.0.0.zip

# 또는 install-allowed 번들 카탈로그에서 id로 설치
specify bundle catalog add https://example.com/bundles.json --id example-bundle-catalog --policy install-allowed
specify bundle install example-bundle
```

## 검토 범위

관리자는 다음을 확인합니다:

- 제출 항목이 완전하고 형식이 올바른지.
- 릴리스 아티팩트와 문서 URL에 접근할 수 있는지.
- 저장소에 `bundle.yml` 매니페스트가 포함되어 있는지.
- 제출물이 필요한 구성 요소 카탈로그를 명확히 명시하는지.
- 제안된 카탈로그 항목이 예상되는 번들 카탈로그 항목 형식을 따르는지.

관리자는 설치된 확장, 프리셋, 워크플로, 스텝, 스크립트의 동작을 감사하지 않습니다. 사용자는 커뮤니티 번들을 설치하기 전에 해당 구성 요소를 직접 검토해야 합니다.

## 번들 업데이트하기

제출한 번들을 업데이트하려면 새 버전, 다운로드 URL, 변경된 구성 요소 목록, 업데이트된 테스트 증거를 담아 또 다른 [Bundle Submission](https://github.com/github/spec-kit/issues/new?template=bundle_submission.yml) 이슈를 등록하세요. 해당 이슈가 기존 번들 항목을 업데이트하는 것임을 명시하세요.
