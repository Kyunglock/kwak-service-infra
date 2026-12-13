# 배포

세 서비스 저장소는 main 에 머지되면 운영 맥에 자동으로 반영됩니다.
`Investor-game` 과 같은 방식입니다. 왜 이렇게 정했는지는 `CI-CD.md` 를 보세요.

> 워크플로 파일은 문법 검사(actionlint)까지만 했습니다. 러너·변수·`deploy.sh` 를
> 준비한 뒤 **맥에서 처음 돌려 봐야** 실제 동작이 확인됩니다.

## 흐름

```
main 에 머지
   └─ CI (GitHub 러너)                      ← 기존 검사 그대로
        └─ 성공하면 Deploy (운영 맥의 러너, 라벨 kwak-prod)
             ├─ CI 가 검사한 그 커밋을 받는다
             └─ ~/srv/kwak-service/<이름>/deploy.sh 를 부른다
```

- 배포 워크플로는 각 서비스 저장소의 `.github/workflows/deploy.yml` 입니다. 세 파일은
  저장소 이름과 `deploy.sh` 경로만 다릅니다.
- PR 에서는 돌지 않습니다. main 에 push 되어 돈 CI 가 성공했을 때, 또는
  Actions 탭 → Deploy → Run workflow 로 수동 실행했을 때만 돕니다.
- CI 가 실패하면 배포하지 않습니다.
- 저장소마다 따로 돕니다. BE 와 collector 를 함께 고친 변경은 **먼저 반영돼야 하는
  쪽을 먼저 머지**하세요(예: collector 가 컬럼을 만들고 BE 가 그 컬럼을 읽는 경우).

| 저장소 | 부르는 스크립트 |
|---|---|
| `kwak-service-fe` | `~/srv/kwak-service/fe/deploy.sh` |
| `kwak-service-be` | `~/srv/kwak-service/be/deploy.sh` |
| `collector` | `~/srv/kwak-service/collector/deploy.sh` |

## 맥에서 한 번 해 둘 것

저장소 세 곳에 각각 합니다. 순서대로 하세요 — 4번(변수)을 먼저 켜면 러너가 없는
동안 job 이 대기하다 24시간 뒤 취소됩니다.

1. **러너 등록.** 저장소 → Settings → Actions → Runners → New self-hosted runner 의
   안내대로 설치하되, 라벨에 `kwak-prod` 를 넣습니다. 개인 계정 저장소는 러너를
   저장소 단위로만 붙일 수 있어서 **저장소마다 하나씩** 필요합니다.
   설치 위치는 `~/srv/kwak-service/<이름>/actions-runner` 를 권합니다.
   재부팅 뒤에도 뜨도록 서비스로 등록합니다(`./svc.sh install` → `./svc.sh start`).
2. **`deploy.sh` 작성.** 위 표의 경로에 두고 실행 권한을 줍니다(`chmod +x`).
   아래 "deploy.sh" 절을 보세요.
3. **Environment.** 워크플로가 `production` 이라는 Environment 를 씁니다. 없으면
   처음 돌 때 저절로 만들어지고 바로 배포됩니다. 머지 후 **버튼을 눌러야 배포되게**
   하려면 저장소 → Settings → Environments → production → Required reviewers 에
   본인을 넣습니다. (private 저장소인 collector 는 요금제에 따라 이 설정이 없을 수 있습니다.)
4. **변수 켜기.** 저장소 → Settings → Secrets and variables → Actions → Variables 에
   `DEPLOY_ENABLED` = `true`. 이 변수가 없으면 배포 job 은 건너뜁니다.
5. **확인.** Actions 탭 → Deploy → Run workflow (브랜치 main).

끄고 싶으면 `DEPLOY_ENABLED` 변수를 지우면 됩니다.

## deploy.sh

실제 교체 절차는 저장소가 아니라 서버의 `deploy.sh` 가 맡습니다. `.env`, BE 의
compose·Dockerfile 처럼 **서버에만 있는 파일**을 다뤄야 하기 때문입니다.

워크플로가 넘기는 값:

| 환경변수 | 내용 |
|---|---|
| `DEPLOY_SOURCE` | 방금 받은 소스 폴더 (러너 작업공간) |
| `DEPLOY_SHA` | 배포할 커밋 |

지켜야 할 것:

- 실패하면 0 이 아닌 값으로 끝낼 것(`set -euo pipefail`). 그래야 Actions 에 실패로 보입니다.
- `DEPLOY_SOURCE` 는 **매번 깨끗이 비워진 뒤** 새로 받습니다. 거기에 손으로 넣어 둔
  파일은 다음 배포 때 사라집니다. 필요한 파일은 스크립트가 매번 운영 폴더에서
  복사해 넣어야 합니다.
- compose 의 프로젝트 이름은 폴더 이름에서 나옵니다. 지금 떠 있는 컨테이너와 같은
  프로젝트로 붙도록 `-p <이름>` 을 고정하세요(`docker compose ls` 로 확인).
  안 그러면 같은 서비스가 두 벌 뜨거나 이름·포트가 충돌합니다.

### 예시

**아래는 출발점입니다.** 예전 `deploy.yml` 과 저장소의 compose 파일을 보고 쓴 것이라
지금 서버의 실제 구성(네트워크, 포트, 프로젝트 이름)과 다를 수 있습니다.
`docker inspect` / `docker compose ls` 로 현재 값을 확인해 맞추세요.

`~/srv/kwak-service/fe/deploy.sh`

```bash
#!/bin/bash
set -euo pipefail
cd "$DEPLOY_SOURCE"

docker build -t inv-fe:latest .
docker rm -f inv-fe 2>/dev/null || true
# 네트워크·포트는 지금 떠 있는 컨테이너와 같게 (docker inspect inv-fe)
docker run -d --name inv-fe --restart unless-stopped -p 80:80 inv-fe:latest
docker image prune -f
```

`~/srv/kwak-service/be/deploy.sh` — compose 파일과 Dockerfile 이 저장소에 없으므로
운영 폴더에서 복사해 넣습니다.

```bash
#!/bin/bash
set -euo pipefail
OPS="$HOME/srv/kwak-service/be"

# 서버에만 있는 파일을 소스 위에 덮는다 (compose, Dockerfile 들, .env)
cp -R "$OPS/overlay/." "$DEPLOY_SOURCE/"
cd "$DEPLOY_SOURCE"

docker compose -p <프로젝트이름> up --build -d
docker image prune -f
```

`~/srv/kwak-service/collector/deploy.sh`

```bash
#!/bin/bash
set -euo pipefail
OPS="$HOME/srv/kwak-service/collector"

cp "$OPS/.env" "$DEPLOY_SOURCE/.env"
cd "$DEPLOY_SOURCE"

docker compose -p <프로젝트이름> up --build -d
docker image prune -f
```

배포 뒤 확인(헬스 체크)과 실패 시 되돌리기는 예시에 없습니다. 필요하면
`Investor-game` 의 `deploy.sh` 처럼 덧붙이세요.

## 보안: public 저장소와 self-hosted 러너

`kwak-service-fe` 와 `kwak-service-be` 는 public 입니다. self-hosted 러너가 붙은
public 저장소에서는 **fork PR 이 러너에서 외부 코드를 실행할 수 있습니다.**
배포 워크플로의 조건으로는 막을 수 없습니다 — `pull_request` 이벤트는 PR 브랜치의
워크플로 파일을 쓰므로, 공격자가 자기 fork 에서 `runs-on: [self-hosted, kwak-prod]`
를 써넣으면 됩니다.

지금 이것을 막고 있는 것은 저장소 설정입니다. **러너를 붙여 둔 동안에는 풀면 안 됩니다.**

- fe/be 의 PR 생성이 `collaborators_only` 로 잠겨 있어 외부인이 PR 을 열 수 없습니다.
- 추가로 Settings → Actions → General 의 "Fork pull request workflows" 승인 설정을
  "Require approval for all external contributors" 로 두기를 권합니다.

러너는 운영 맥에서 본인 계정으로 돕니다. 운영 호스트와 분리하지 않은 것은
`Investor-game` 과 같은 선택입니다(맥 한 대가 서버).

관련 이슈: Kyunglock/kwak-service-fe#32 · Kyunglock/kwak-service-be#22 · Kyunglock/collector#47
