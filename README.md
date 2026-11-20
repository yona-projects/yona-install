# yona-install

[English](#english)

Yona v2를 **Linux, macOS(셸)와 Windows(PowerShell)에 설치**하는 프로그램과 컨테이너 배포 파일입니다.
신규 설치, 업그레이드, v1.6 이관, 제거를 질문에 답하며 진행하고, 비대화형으로도 실행할 수 있습니다.
(예전의 Python 설치 도구 "Yonafi"는 Yona v1.x용이어서 이 프로그램으로 대신했습니다. 옛 코드는 커밋 `0131390`까지의 이력에 있습니다.)

## 한 줄 설치

```bash
# Linux, macOS: 일반 사용자로 시작해 관리자 권한이 필요한 단계에서만 sudo로 올린다
curl -fsSL https://github.com/yona-projects/yona/releases/latest/download/bootstrap.sh | bash
```
```powershell
# Windows(PowerShell): 관리자 권한이 필요한 단계에서만 UAC로 올린다
irm https://github.com/yona-projects/yona/releases/latest/download/bootstrap.ps1 | iex
```

받아서 읽어 본 뒤 실행하려면 이 저장소의 [`install/`](install/)을 내려받아 `./install/yona-install.sh`(Windows는 `.\install\yona-install.ps1`)를 실행하세요.
한 줄 설치는 릴리스에 설치 묶음(`yona-install.tar.gz`, `yona-install.zip`)과 부트스트랩이 자산으로 올라간 버전부터 쓸 수 있습니다(`install/build-release.sh`가 만든다).

## 할 수 있는 것

- **신규 설치, 업그레이드(같은 버전은 알리고 끝, 다른 버전은 jar 교체), v1.6 이관, 제거**
- **데이터베이스**: PostgreSQL(권장), MariaDB(12.3.3), Cubrid, SQL Server, H2. 컨테이너(Docker, Podman)나 시스템 패키지로 함께 설치하거나 이미 설치된 DB에 접속한다
- **권한**: 일반 사용자로 시작하고 필요한 단계를 모아 한 번에 격상한다. 서비스는 전용 비관리자 계정으로 돈다
- **안전**: 사전 점검을 한 번에 모아 보이고, 실패하면 이번 실행이 만든 것만 되돌린다. 비밀번호는 명령줄이 아니라 파일로 받는다
- **자동화**: `--yes`, 답 파일, 환경 변수, `--dry-run`. 폐쇄 환경은 `--download-only`로 받은 폴더를 옮겨 실행한다
- **언어**: 시스템 언어가 한국어이면 한국어, 아니면 영어(`--lang=ko|en`)

사용법과 옵션은 [install/README.md](install/README.md), 설계와 결정은 [docs/design.md](docs/design.md), [docs/decisions.md](docs/decisions.md), 구현과 시험 결과는 [docs/install-scripts.md](docs/install-scripts.md)에 있습니다.

## 컨테이너 배포

| 방식 | 위치 |
|---|---|
| Dockerfile(비루트, `/data` 볼륨, 읽기 전용 루트 가능) | [deploy/docker](deploy/docker/Dockerfile) |
| docker compose(PostgreSQL, MariaDB 12.3.3, H2) | [deploy/compose](deploy/compose/docker-compose.yml) |
| Helm 차트(복제본 1개 StatefulSet, 외부 DB 기본) | [deploy/helm/yona](deploy/helm/yona) |

## 시험

```bash
BATS_BIN=/path/to/bats YONA_JAR=/path/to/yona.jar install/test/run-all.sh   # shellcheck, bats, bash 3.2, Pester, 통합 시험
```

시험하지 못한 것(Windows와 macOS 실기, 시스템 패키지 DB, systemd 재부팅, 실제 v1.6 이관, 클러스터 설치)은 [docs/install-scripts.md](docs/install-scripts.md)의 3절에 있습니다.

## 라이선스
Yona와 같은 Apache License 2.0을 따릅니다.

---

<a name="english"></a>

# yona-install (English)

Installer scripts and container deployment files for **Yona v2 on Linux, macOS (shell) and Windows (PowerShell)**.
They do fresh installs, upgrades, v1.6 migrations and removal, interactively or non-interactively.
(The old Python tool "Yonafi" targeted Yona v1.x and was replaced; it remains in the history up to commit `0131390`.)

## One-line install

```bash
# Linux, macOS: starts as a normal user and uses sudo only for steps that need it
curl -fsSL https://github.com/yona-projects/yona/releases/latest/download/bootstrap.sh | bash
```
```powershell
# Windows (PowerShell): uses UAC only for steps that need it
irm https://github.com/yona-projects/yona/releases/latest/download/bootstrap.ps1 | iex
```

To read the scripts first, download [`install/`](install/) and run `./install/yona-install.sh` (`.\install\yona-install.ps1` on Windows).
The one-line install works from releases that attach the installer bundle (`yona-install.tar.gz`, `yona-install.zip`) and the bootstrap scripts as assets (built by `install/build-release.sh`).

## Features

- **Fresh install, upgrade (same version: nothing to do; other version: replace the jar), v1.6 migration, uninstall**
- **Database**: PostgreSQL (recommended), MariaDB (12.3.3), Cubrid, SQL Server, H2 - installed together (container or system package) or an existing one
- **Privileges**: starts as a normal user; steps that need administrator rights run together once; the service runs as a dedicated non-admin account
- **Safety**: preflight checks reported all at once; a failed run rolls back only what it created; passwords come from files, never the command line
- **Automation**: `--yes`, answers file, environment variables, `--dry-run`; for closed networks copy the folder prepared with `--download-only`
- **Language**: Korean when the system language is Korean, otherwise English (`--lang=ko|en`)

See [install/README.md](install/README.md) for usage, [docs/design.md](docs/design.md) and [docs/decisions.md](docs/decisions.md) for the design (Korean), and [docs/install-scripts.md](docs/install-scripts.md) for the implementation and test results.

## Containers

| | |
|---|---|
| Dockerfile (non-root, `/data` volume, read-only root supported) | [deploy/docker](deploy/docker/Dockerfile) |
| docker compose (PostgreSQL, MariaDB 12.3.3, H2) | [deploy/compose](deploy/compose/docker-compose.yml) |
| Helm chart (single-replica StatefulSet, external database by default) | [deploy/helm/yona](deploy/helm/yona) |

## Tests and limits

`install/test/run-all.sh` runs shellcheck, bats, a bash 3.2 compatibility check, Pester and (with `YONA_JAR`) container integration tests.
Not verified: real Windows and macOS hosts, system-package database installs, systemd reboots, a real v1.6 migration, cluster installs (see section 3 of [docs/install-scripts.md](docs/install-scripts.md)).

## License
Apache License 2.0, same as Yona.
