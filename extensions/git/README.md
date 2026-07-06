# Git 브랜칭 워크플로 확장

Spec Kit을 위한 Git 저장소 초기화, 기능 브랜치 생성, 번호 매기기(순차/타임스탬프), 검증, 원격 감지, 자동 커밋 기능입니다.

## 개요

이 확장은 선택적이고 독립적인 모듈로서 Git 작업을 제공합니다. 다음을 관리합니다:

- 구성 가능한 커밋 메시지를 사용한 **저장소 초기화**
- 순차(`001-feature-name`) 또는 타임스탬프(`20260319-143022-feature-name`) 번호 매기기를 사용한 **기능 브랜치 생성**
- 브랜치가 명명 규칙을 따르는지 확인하는 **브랜치 검증**
- GitHub 통합(예: 이슈 생성)을 위한 **Git 원격 감지**
- 핵심 명령 이후의 **자동 커밋**(명령별로 사용자 지정 메시지와 함께 구성 가능)

## 명령

| 명령 | 설명 |
|---------|-------------|
| `speckit.git.initialize` | 구성 가능한 커밋 메시지로 Git 저장소를 초기화합니다 |
| `speckit.git.feature` | 순차 또는 타임스탬프 번호 매기기로 기능 브랜치를 생성합니다 |
| `speckit.git.validate` | 현재 브랜치가 기능 브랜치 명명 규칙을 따르는지 검증합니다 |
| `speckit.git.remote` | GitHub 통합을 위해 Git 원격 URL을 감지합니다 |
| `speckit.git.commit` | 변경 사항을 자동 커밋합니다(명령별로 활성화/비활성화 및 메시지 구성 가능) |

## 훅

| 이벤트 | 명령 | 선택 사항 | 설명 |
|-------|---------|----------|-------------|
| `before_constitution` | `speckit.git.initialize` | 아니오 | constitution 이전에 git 저장소를 초기화 |
| `before_specify` | `speckit.git.feature` | 아니오 | 명세 작성 이전에 기능 브랜치를 생성 |
| `before_clarify` | `speckit.git.commit` | 예 | clarification 이전에 남은 변경 사항을 커밋 |
| `before_plan` | `speckit.git.commit` | 예 | 계획 수립 이전에 남은 변경 사항을 커밋 |
| `before_tasks` | `speckit.git.commit` | 예 | 작업 생성 이전에 남은 변경 사항을 커밋 |
| `before_implement` | `speckit.git.commit` | 예 | 구현 이전에 남은 변경 사항을 커밋 |
| `before_checklist` | `speckit.git.commit` | 예 | 체크리스트 이전에 남은 변경 사항을 커밋 |
| `before_analyze` | `speckit.git.commit` | 예 | 분석 이전에 남은 변경 사항을 커밋 |
| `before_taskstoissues` | `speckit.git.commit` | 예 | 이슈 동기화 이전에 남은 변경 사항을 커밋 |
| `after_constitution` | `speckit.git.commit` | 예 | constitution 업데이트 후 자동 커밋 |
| `after_specify` | `speckit.git.commit` | 예 | 명세 작성 후 자동 커밋 |
| `after_clarify` | `speckit.git.commit` | 예 | clarification 후 자동 커밋 |
| `after_plan` | `speckit.git.commit` | 예 | 계획 수립 후 자동 커밋 |
| `after_tasks` | `speckit.git.commit` | 예 | 작업 생성 후 자동 커밋 |
| `after_implement` | `speckit.git.commit` | 예 | 구현 후 자동 커밋 |
| `after_checklist` | `speckit.git.commit` | 예 | 체크리스트 후 자동 커밋 |
| `after_analyze` | `speckit.git.commit` | 예 | 분석 후 자동 커밋 |
| `after_taskstoissues` | `speckit.git.commit` | 예 | 이슈 동기화 후 자동 커밋 |

## 구성

구성은 `.specify/extensions/git/git-config.yml`에 저장됩니다.

```yaml
# 브랜치 번호 매기기 전략: "sequential" 또는 "timestamp"
branch_numbering: sequential

# git init을 위한 사용자 지정 커밋 메시지
init_commit_message: "[Spec Kit] Initial commit"

# 명령별 자동 커밋(기본적으로 모두 비활성화)
# 예: specify 이후 자동 커밋 활성화
auto_commit:
  default: false
  after_specify:
    enabled: true
    message: "[Spec Kit] Add specification"
```

## 설치

```bash
# 번들된 git 확장 설치(네트워크 불필요)
specify extension add git
```

## 비활성화

```bash
# git 확장 비활성화
specify extension disable git

# 다시 활성화
specify extension enable git
```

## 우아한 성능 저하(Graceful Degradation)

Git이 설치되어 있지 않거나 디렉터리가 Git 저장소가 아닌 경우:
- 명세 디렉터리는 여전히 `specs/` 아래에 생성됩니다
- 브랜치 생성은 경고와 함께 건너뜁니다
- 브랜치 검증은 경고와 함께 건너뜁니다
- 원격 감지는 빈 결과를 반환합니다

## 스크립트

이 확장은 크로스 플랫폼 스크립트를 번들로 제공합니다.

- `scripts/bash/create-new-feature-branch.sh` — Bash 구현(브랜치 생성 전용)
- `scripts/bash/git-common.sh` — 공유 Git 유틸리티(Bash)
- `scripts/powershell/create-new-feature-branch.ps1` — PowerShell 구현(브랜치 생성 전용)
- `scripts/powershell/git-common.ps1` — 공유 Git 유틸리티(PowerShell)
