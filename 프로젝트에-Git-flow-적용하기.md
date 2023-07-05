# Git-flow를 사용하는 이유
- `main`과 `develop`을 중심으로 기능별 브랜치를 생성하여 여러 기능을 병렬로 개발하고 독립적으로 테스트 할 수 있습니다.
- `main` 브랜치는 항상 배포 가능한 한정한 상태를 유지하여 검증된 기능들을 통합합니다. `develop` 브랜치에서는 다수의 기능들이 개발중이기 때문에 상대적으로 불안정할 수 있습니다. 이를 통해 배포 가능한 상태를 유지하면서 새로운 기능을 유지할 수 있습니다.
- 각 팀원이 독립적으로 기능 브랜치를 생성하고 개발을 진행하기 때문에 팀원간 충돌을 최소화 하고 기능 단위로 협업을 진행할 수 있습니다.
- 깃 플로우는 각각의 이슈를 관리할 수 있습니다. 각 기능 브랜치는 특정 이슈에 대응하고 해당 이슈가 해결되면 `develop` 브랜치로 병합합니다. 이를 통해 이슈들을 효과적으로 추적할 수 있습니다.

# Git-flow 사용 방식
개발 프로세스는 다음과 같습니다. 총 2명의 팀원이 우선순위에 따라 나열된 작업 중 우선순위가 높은 작업부터 하나씩 선택하여 이슈를 처리합니다. 그리고 현재 버전에 포함될 필수 작업과 다음에 언젠가 배포될 작업을을 병렬로 진행합니다. 병렬로 처리하던 이슈들이 완료되면 가까운 배포 주기에 포함시켜 배포합니다.

# Git Repository 구성
Git Repository 구성은 다음과 같습니다.

Repository는 크게 Upstream Repository, Origin Repository, Local Repository로 구성됩니다. Upstream Repository는 팀웜들이 공유하는 저장소로 최신 소스코드가 저장되어 있는 원격 저장소입니다. Origin Repository는 Upstream Repository를 Fork한 원격 저장소입니다. Local Repository는 로컬에 저장되어 있는 개인 저장소 입니다.
<img width="941" alt="Git-flow" src="https://github.com/f-lab-edu/commerce-market/assets/96982575/f46a6fa6-eb22-418e-a83f-742127ee41b8">

위 그림은 Git Repository 구성과 워크플로우를 나타냅니다. Local Repository에서 작업을 완료한 후 작업 브랜치를 Origin Repository에 push 합니다. 이후 push 한 브랜치를 Upstream Repository로 merge하는 Pull Request를 생성하고 코드리뷰 단계를 거친 후 merge를 진행합니다. 다시 새로운 작업을 시작할 때 Local Repository에서 Upstream Repository를 pull 하여 진행해야합니다.

이런 워크플로우를 두는 이유는 다음과 같습니다. 특정 기능을 구현하기 위해 여러 기술을 비교하고 분석하는 단계가 필요합니다. 깃허브 레포지토리에서 이런 과정을 진행하기에는 리스크가 있다고 생각했고 그에따라 Fork된 Repository를 통해 부담없이 원하는 실험이 가능하다고 생각했습니다. 무엇보다 이런 구조를 통해 개발자가 해야 할 작업들이 늘거나 크게 복잡해지지 않게 됩니다.


# 작업할 때 지켜야할 약속
1. 작업을 시작하기전에 티켓을 생성합니다.
2. 커밋 그래프는 최대한 단순하게 가져합니다.
3. 서로 공유하고 있는 브랜치의 커밋 그래프는 임의로 변경하지 않습니다.
4. 멘토님과 팀원에게 리뷰를 받습니다.
5. 자신의 Pull Request는 스스로 merge 합니다

# Git-flow 전략 살펴보기
Git-flow의 전체적인 브랜치 구조는 주요 개발 브랜치인 `master` 와 `develop` 을 중심으로 하고, 기능 개발을 위한 `feature`, 배포를 위한 `release`, 긴급한 버그 수정을 위한 `hotfix` 브랜치로 구성됩니다.

하지만 진행하는 프로젝트 특성상 `release` 브랜치와 `hotfix` 브랜치는 당장 필요하지 않다고 판단했습니다. 따라서 `main(master)`, `develop`, `feature` 브랜치만 가져가도 충분할 것으로 판단했습니다. 

저희 프로젝트의 일반적인 개발 흐름은 다음과 같을 것으로 예상됩니다. `feature` 브랜치를 사용하여 개발 기능을 독립적으로 관리하고 `main` 브랜치로 병합하는 방식으로 진행합니다. 처음에는 
 `develop`브랜치 운영을 고려했지만 실제 운영하는 서비스를 개발하는 프로젝트가 아니기 때문에 `main` 브랜치를 `develop` 브랜치 처럼 운영하기로 결정했습니다.

# Git-flow 적용 방식

### 1. 티켓 처리하기

특정 기능을 구현하기 전에 여러 개의 티켓으로 작업을 먼저 나눠야 합니다. 나눠진 티켓 중 “로그인 기능 구현”이라는 티켓이 있고 해당 티켓을 처리한다고 가정하겠습니다.

1. `upstream/feature-user` 브랜치에서 작업 브랜치(`bfm-100_login`)를 생성합니다.
2. 작업 브랜치에서 소스코드를 작성합니다.
3. 작업 브랜치에서 변경사항을 commit 합니다.
4. 깃허브에서 `bfm-100_login` 브랜치를 `feature-user`에 merge하는 Pull Request를 생성합니다.
5. 멘토님과 팀원에게 코드리뷰를 받고 Pull Request를 merge 합니다.

### 2. develop 변경사항을 feature로 가져오기

작업을 진행하게 되면 브랜치 수명은 되도록 짧게 가져가는 것이 좋지만 feature 브랜치에서 기능을 완료해야 할 작업들이 많다면 오래걸릴수 있습니다. 그러다보면 develop에 추가된 기능들이 필요한 경우가 생기게됩니다. 이때 feature 브랜치에 develop의 변경사항을 가져와야합니다.

1. `feature-user` 브랜치에 `upstream/develop` 브랜치를 merge 합니다.
2. `upstream/develop`의 변경사항이 merge된 `feature-user`를 upstream에 push 합니다.