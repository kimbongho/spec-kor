# 모노레포에서 Spec Kit 사용하기

Spec Kit 프로젝트는 **디렉터리 범위**를 갖습니다. 프로젝트는 `.specify/`를
포함하는 디렉터리가 됩니다. 모노레포는 하나의 저장소 루트 아래에 여러 개의
독립적인 Spec Kit 프로젝트를 가질 수 있으며, 각각 고유한 `.specify/`,
`specs/`, 헌장(constitution), 기능 번호 체계를 갖습니다.

루트 확인(root resolution)은 이미 Git 최상위 디렉터리보다 **가장 가까운**
`.specify/`를 우선시하므로, 멤버 프로젝트 내부에서 실행되는 명령은 저장소
루트가 아니라 그 프로젝트로 확인됩니다.

## 레이아웃

```text
my-monorepo/
├── .git/                     # 루트에 있는 단일 Git 저장소
├── apps/
│   ├── web/
│   │   └── .specify/         # Spec Kit 프로젝트 "web"
│   │       └── memory/constitution.md
│   └── api/
│       └── .specify/         # Spec Kit 프로젝트 "api"
│           └── memory/constitution.md
└── packages/
    └── ui/
        └── .specify/         # Spec Kit 프로젝트 "ui"
```

각 멤버 프로젝트를 독립적으로 초기화합니다.

```bash
specify init apps/web --integration claude
specify init apps/api --integration claude
```

각 프로젝트는 자체 `specs/` 디렉터리를 유지하며 기능 번호를 독립적으로
매깁니다(`apps/web/specs/001-…`, `apps/api/specs/001-…`).

## 멤버 프로젝트 내부에서 작업하기

기본 워크플로는 변경되지 않습니다. 프로젝트 디렉터리로 이동한 후 슬래시
명령을 실행하십시오. 루트 확인은 가장 가까운 `.specify/`를 찾습니다.

```bash
cd apps/web
# 그런 다음 에이전트에서 /speckit.specify, /speckit.plan, … 실행
```

## 저장소 루트에서 멤버 프로젝트 대상으로 지정하기

`cd`를 하고 싶지 않은 비대화형 또는 CI 실행의 경우, **`SPECIFY_INIT_DIR`**을
멤버 프로젝트 루트(`.specify/`를 *포함하는* 디렉터리)로 설정하십시오. 상대
경로는 현재 디렉터리를 기준으로 확인됩니다.

```bash
# cd 없이 모노레포 루트에서 apps/web을 대상으로 작업
export SPECIFY_INIT_DIR=apps/web
```

이 경로는 존재해야 하며 `.specify/`를 포함해야 합니다. 그렇지 않으면 명령은
**오류를 내며 현재 디렉터리나 Git 최상위 디렉터리로 대체(fallback)되지
않습니다.** 이는 의도된 동작입니다. 오타 하나가 잘못된 프로젝트에 스펙을
쓰는 일이 없도록 하기 위함입니다. 존재하지 않는 경로는 입력한 그대로
보고되고, 존재하지만 Spec Kit 프로젝트가 아닌 경로는 그 확인된 절대 경로로
보고됩니다.

```text
# SPECIFY_INIT_DIR=apps/wbe  (오타: 그런 디렉터리가 없음)
ERROR: SPECIFY_INIT_DIR does not point to an existing directory: apps/wbe

# SPECIFY_INIT_DIR=apps  (존재하지만 자체 .specify/가 없음)
ERROR: SPECIFY_INIT_DIR is not a Spec Kit project (no .specify/ directory): /home/you/my-monorepo/apps
```

`SPECIFY_INIT_DIR`은 **프로젝트**를 선택하고, `SPECIFY_FEATURE_DIRECTORY`는
그 안의 **기능**을 선택합니다. 이 둘은 조합됩니다. 프로젝트와 기능을
비대화형으로 선택하려면 둘 다 설정하십시오. 전체 계약과 두 축 모델은
[`SPECIFY_INIT_DIR` 레퍼런스](../reference/core.md#environment-variables)를
참고하십시오.

`specify` CLI의 프로젝트 범위 하위 명령들도 동일한 변수를 따르므로, `cd` 없이
루트에서 멤버 프로젝트를 대상으로 지정할 수 있습니다.

```bash
export SPECIFY_INIT_DIR=apps/web
specify workflow list          # apps/web의 워크플로 목록 표시
specify integration status     # apps/web의 통합 상태 보고
```

검증 규칙은 동일합니다. 경로는 존재해야 하고 `.specify/`를 포함해야 하며,
현재 디렉터리로의 대체는 없습니다.

## `SPECIFY_INIT_DIR`이 에이전트에 전달되는 방식

`SPECIFY_INIT_DIR`은 슬래시 명령이 호출하는 셸 스크립트(Bash의
`get_repo_root`, PowerShell의 `Get-RepoRoot`)에 의해 읽힙니다. 이는 해당
스크립트를 실행하는 셸의 환경에 존재할 때만 적용됩니다.

- **스크립트 / CI 실행**: 명령을 구동하는 동일한 셸에서 이 변수를 export
  하십시오. 이 경우에는 신뢰할 수 있게 동작합니다.
- **대화형 에이전트**: export된 변수가 에이전트가 사용하는 셸 도구에 전달
  되는지 여부는 에이전트마다 다릅니다. 에이전트를 실행하기 *전에*
  `SPECIFY_INIT_DIR`을 export하고, 한 번은 직접 확인하십시오(예:
  `/speckit.specify`를 실행하여 새 기능이 의도한 프로젝트의 `specs/` 아래에
  생성되었는지 확인).

## 모노레포에서의 Git

> [!NOTE]
> Spec Kit 프로젝트 파일은 **확인된 프로젝트 루트**에 범위가 한정되지만, Git
> 작업은 여전히 그것을 포함하는 Git 작업 트리에서 실행됩니다. 루트에 단일
> Git 저장소가 있고 하위 디렉터리에 여러 프로젝트가 있는 모노레포에서는,
> 기능 브랜치 생성이 공유된 루트 저장소에서 브랜치를 생성하거나 전환합니다.
> 스펙 디렉터리는 여전히 선택된 멤버 프로젝트 아래에 존재하는 반면, Git
> 브랜치 네임스페이스는 모노레포 전체가 공유합니다. 저장소 루트에서
> 브랜치와 커밋을 관리하거나, 프로젝트별로 격리된 브랜치 네임스페이스를
> 원한다면 멤버 프로젝트별로 Git을 초기화하십시오.

## 헌장(Constitutions)

각 멤버 프로젝트는 자체 `.specify/memory/constitution.md`를 가지며,
`/speckit.constitution`은 해당 로컬 프로젝트의 파일을 편집합니다. Spec Kit은
기본/상속 메커니즘을 내장하여 제공하지 않습니다. 하나의 헌장이 모노레포
내 다른 곳의 공유 규칙을 참조하도록 하려면, 그 연결을 직접 유지 관리해야
합니다. 그렇지 않다면 프로젝트별로 공유 엔지니어링 규칙을 복제하거나
동기화하십시오.
