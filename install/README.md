# Yona 설치 프로그램 (X-63)

Yona v2를 Linux, macOS(셸)와 Windows(PowerShell)에 설치, 업그레이드, 제거하고 v1.6에서 이관한다. 설계와 결정은 [`docs/design.md`](../docs/design.md)와 [`docs/install-scripts.md`](../docs/install-scripts.md)에 있다.

## 실행

한 줄로 시작하려면 `curl -fsSL https://github.com/yona-projects/yona/releases/latest/download/bootstrap.sh | bash`를 실행한다. 옵션은 `| bash -s -- install --yes ...`처럼 뒤에 준다.
저장소를 내려받아 이 폴더에서 실행해도 된다. 일반 사용자로 시작하고 관리자 권한이 필요한 단계에서만 `sudo`(Windows는 UAC)로 올린다.

```bash
./yona-install.sh help
./yona-install.sh install --dry-run        # 계획만 보인다(아무것도 설치하지 않는다)
./yona-install.sh install --yes --version=v2.0.0-rc2 --service=true --db=postgresql --db-install=together \
  --db-method=container --db-password-file=/root/db.pw --db-admin-password-file=/root/admin.pw \
  --install-dir=/opt/yona --data-dir=/var/lib/yona
./yona-install.sh uninstall [--purge]
```

모든 질문의 답은 옵션, 답 파일(`--answers=파일`), 환경 변수(`YONA_INSTALL_<키>`)로 미리 줄 수 있다(비대화형: `--yes`).
비밀번호는 명령줄이 아니라 소유자만 읽는 파일로 준다. 필요한 답이 모자라면 아무것도 설치하지 않고 목록을 보인다.

## 제거

`uninstall`은 데이터 폴더와 데이터베이스를 남긴다. `--purge`를 주면 데이터 폴더, 전용 계정, 컨테이너 DB까지 지운다.
배포본 패키지로 설치한 PostgreSQL이나 MariaDB는 다른 프로그램도 쓸 수 있어 `--purge`로도 지우지 않는다. 이때 다시 설치하려면 "따로 설치되어 있음"을 골라 그 DB에 접속한다.

## Java

Yona v2에는 Java 25 이상이 필요하다. Linux에 없으면 설치할지 묻고 배포본 패키지로 설치한다(비대화형은 `--install-jdk`). macOS와 Windows, v1.6 이관에서는 미리 설치해 둔다.
RHEL 8 계열(AlmaLinux 8, Rocky Linux 8)의 저장소에는 Java 25가 없으므로 [Eclipse Temurin 25](https://adoptium.net/temurin/releases/?version=25)를 먼저 설치하고 `JAVA_HOME`으로 알려 준다.

## 폐쇄 환경

인터넷이 되는 곳에서 `yona-install.sh install --download-only --version=v2.0.0-rc2`로 jar와 `.sha256`을 이 폴더에 받는다.
이 폴더째 서버로 옮겨 같은 명령(`--offline`)을 실행한다. JDK와 DB 설치 파일은 받지 않는다.

## 구성

| 경로 | 내용 |
|---|---|
| `yona-install.sh`, `lib/*.sh` | 셸 구현(bash 3.2 호환) |
| `yona-install.ps1`, `lib/ps/*.ps1` | PowerShell 구현(5.1 이상) |
| `messages/{ko,en}.properties` | 두 구현이 함께 읽는 메시지 |
| `templates/` | 설치 폴더에 복사하는 도우미(`wait-for-port.sh`) |
| `bootstrap-*.sh`, `bootstrap.ps1`, `build-release.sh` | 한 줄 설치와 릴리스 묶음 만들기 |
| `scenarios/` | 셸과 PowerShell이 같은 산출물을 만드는지 견주는 공통 골든 파일 |
| `test/` | 시험(bats, Pester, 통합 시험) |

## 시험

```bash
# 한 번에: shellcheck, bats, bash 3.2 호환, Pester. YONA_JAR를 주면 컨테이너 통합 시험도 돈다.
BATS_BIN=/path/to/bats YONA_JAR=/path/to/yona.jar install/test/run-all.sh
install/test/integration/db-container.sh     # 컨테이너 DB(PostgreSQL, MariaDB 12.3.3) 실제 설치와 되돌리기
```

PowerShell 시험은 `yona-pester` 이미지(Pester 5 이상이 든 `mcr.microsoft.com/powershell`)가 필요하다
(`docker commit`으로 만든다. `test/run-all.sh`가 없으면 건너뛴다). Windows 전용 동작(관리자 확인, UAC, WinSW 서비스)은
Linux의 pwsh로 시험할 수 없다.
