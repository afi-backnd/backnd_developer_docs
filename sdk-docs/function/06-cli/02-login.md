---
sidebar_label: 콘솔 로그인
description: "콘솔 로그인"
---

# 콘솔 로그인

`backend deploy`와 `backend delete`는 뒤끝 콘솔 계정으로 로그인한 상태에서만 실행할 수 있습니다.  
`backend login`으로 로그인하면 이 PC에서 한동안 유지되고, 배포할 때 필요하면 자동으로 갱신됩니다. 로그인이 만료되면 `CONSOLE_LOGIN_REQUIRED`가 표시되므로 `backend login`을 다시 실행합니다.  

- 로그인한 계정이 배포하려는 뒤끝 프로젝트의 **소유 계정**이거나, 그 소유 계정에 속한 **일반 관리자 계정**이어야 합니다.  
- 로그인한 콘솔 계정에 **2단계 인증**이 설정돼 있어야 합니다. 배포하거나 삭제할 때마다 해당 계정의 인증 앱(OTP 앱)에 표시된 6자리 코드를 입력합니다. 빌드 서버에서는 [`BACKEND_CONSOLE_OTP`](#자동화-환경에서-배포하기)로 코드를 전달합니다.  
- 콘솔 비밀번호는 브라우저의 뒤끝 콘솔 로그인 화면에만 입력합니다. `backend`는 콘솔 비밀번호를 받지 않습니다.  
- 콘솔 로그인은 뒤끝펑션 인증키를 대신하지 않습니다. 배포할 프로젝트는 지금처럼 [`backend config`로 등록한 인증키](/sdk-docs/function/cli/setting)로 정해집니다.  
- 내 PC에서 실행하는 `backend debug`와 테스트 계정으로 호출하는 `invoke`, `list`, `status`에는 콘솔 로그인이 필요하지 않습니다.  

## 로그인하기

PowerShell 또는 터미널에서 아래 명령을 실행합니다. Windows와 Mac에서 같은 명령을 사용합니다.  

```powershell
backend login
```

1. 브라우저에서 뒤끝 콘솔 로그인 화면이 열리고, 터미널에는 아래 안내가 표시됩니다.  

   ```text
   Opening the BACKND console login in your browser. If it does not open, visit this link:
     https://console.thebackend.io/ko/oauth/authorize?client_id=backnd-cli&...
   Waiting for the login to finish in the browser...
   ```

   브라우저가 열리지 않으면 안내에 표시된 링크를 복사해 브라우저 주소창에 붙여 넣습니다.  

2. 브라우저에서 뒤끝 콘솔 계정으로 로그인합니다. 일반 관리자 계정은 일반 관리자 탭에서 로그인합니다.  
3. 브라우저에 `The BACKND Function CLI received the login. You can close this tab and return to the terminal.`이 표시되면 탭을 닫습니다.  
4. 터미널에 아래 안내가 표시되면 로그인이 끝난 것입니다.  

   ```text
   Logged in to the BACKND console (owner account).
   ```

   일반 관리자 계정으로 로그인했다면 `(GM account)`로 표시됩니다.  

5분 안에 브라우저에서 로그인을 마치지 않으면 `CONSOLE_LOGIN_TIMEOUT` 오류로 끝납니다. `backend login`을 다시 실행해 주세요.  

## 브라우저를 열 수 없는 환경에서 로그인하기

원격 PC나 컨테이너처럼 이 PC에서 브라우저를 열 수 없다면 `--no-browser`를 사용합니다.  

```powershell
backend login --no-browser
```

1. 터미널에 링크가 표시됩니다.  

   ```text
   Open this link on any device, log in to the BACKND console, then type the 8-character code it shows:
     https://console.thebackend.io/ko/oauth/authorize?client_id=backnd-cli&...
   Code:
   ```

2. 다른 PC나 휴대폰의 브라우저에서 링크를 열고 뒤끝 콘솔 계정으로 로그인합니다.  
3. 브라우저에 표시된 8자리 코드를 `Code:` 뒤에 입력하고 Enter를 누릅니다. 영문 I, L, O, U는 코드에 쓰이지 않습니다.  

코드를 잘못 입력하면 다시 묻습니다. 아래 안내가 표시되면 브라우저의 코드를 확인해 다시 입력합니다.  

```text
The console did not accept that code. Check it and type it again.
```

## 로그인 상태 확인하기

```powershell
backend login --status
```

서버에 요청하지 않고 저장된 로그인 정보만 확인합니다.  

| 항목 | 설명 |
|---|---|
| `source` | 배포와 삭제에 사용할 로그인입니다. `stored`는 `backend login`으로 저장한 로그인, `env`는 [자동화 환경](#자동화-환경에서-배포하기)의 `BACKEND_CONSOLE_TOKEN`, `missing`은 로그인하지 않은 상태입니다. |
| `stored.account` | 로그인한 계정 종류입니다. `owner`는 소유 계정, `gm`은 일반 관리자 계정입니다. |
| `stored.expiresAt` | 지금 저장된 로그인 정보의 만료 시각입니다. 만료되어도 배포할 때 자동으로 갱신합니다. |

## 로그아웃하기

```powershell
backend logout
```

서버에서 로그인 정보를 폐기하고 이 PC에 저장된 로그인 정보를 지웁니다.  
여러 사람이 함께 쓰는 PC에서는 작업을 마친 뒤 로그아웃해 주세요.  

```text
The console login was revoked and removed from this computer.
```

## 다른 계정으로 로그인하기

`backend login`을 다시 실행해 다른 계정으로 로그인합니다. 새 로그인을 저장한 뒤 이전 로그인은 서버에서 폐기합니다.  
로그인 정보는 이 PC의 `backend` 설치마다 하나입니다. 프로필(`--profile`)마다 다른 계정으로 로그인할 수는 없습니다.  

## 자동화 환경에서 배포하기

빌드 서버처럼 브라우저로 로그인할 수 없는 환경에서는 일반 관리자 계정의 **CLI 액세스 키**를 환경 변수 `BACKEND_CONSOLE_TOKEN`에 넣습니다.  
프로젝트 폴더에서 뒤끝펑션 인증키를 설정한 뒤 `backend build`를 실행합니다. 빌드가 성공하면 `.backend/publish.zip`이 생깁니다. 그때 인증 앱의 현재 6자리 코드를 `BACKEND_CONSOLE_OTP`에 넣고 바로 배포합니다. 아래 예시의 `MyFunction`은 배포할 함수 이름으로 바꿔 주세요.  

```powershell
$env:BACKEND_CONSOLE_TOKEN = "<CLI 액세스 키>"
$env:BACKEND_AUTH_KEY = "<뒤끝펑션 인증키>"
backend build
if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
$env:BACKEND_CONSOLE_OTP = "<인증 앱의 현재 6자리 코드>"
backend deploy MyFunction .backend/publish.zip --non-interactive --yes
```

- 코드는 한 번만 쓸 수 있으며, 인증 앱에 표시된 뒤 약 30초 안에 보내야 합니다. 배포하거나 삭제할 때마다 `BACKEND_CONSOLE_OTP`를 새 코드로 바꿔 주세요.  
- `--yes`는 배포·삭제 확인 질문만 건너뜁니다. `BACKEND_CONSOLE_OTP`가 있으면 코드를 묻지 않고, 거부되어도 다시 묻지 않고 끝납니다. `--non-interactive`를 사용하거나 터미널에서 입력을 받을 수 없을 때 이 변수가 없으면 `CONSOLE_OTP_REQUIRED`로 끝납니다. 배포 명령은 이 경우 빌드도 시작하지 않습니다.  
- `BACKEND_CONSOLE_TOKEN`이 있으면 `backend login`으로 저장한 로그인보다 먼저 사용합니다. 저장한 로그인을 사용하려면 `BACKEND_CONSOLE_TOKEN`을 지워 주세요.  
- `BACKEND_CONSOLE_TOKEN`이나 `BACKEND_CONSOLE_OTP`가 설정된 터미널에서 `backend login`을 실행하면 브라우저를 자동으로 열지 않고 링크만 표시합니다. 링크를 복사해 브라우저 주소창에 붙여 넣어 로그인합니다.  
- CLI 액세스 키는 일반 관리자 계정에만 발급됩니다. 소유 계정만 사용한다면 일반 관리자 계정을 먼저 만들어 주세요.  
- CLI 액세스 키에는 만료일을 지정하는 것을 권장합니다.  
- `backend`가 실행하는 다른 프로그램(.NET 빌드, 내 PC에서 함수를 실행하는 `backend debug`)에는 이 값이 전달되지 않습니다.  

## 저장 위치

| 운영체제 | 저장 위치 |
|---|---|
| Windows | `%LOCALAPPDATA%\AFI\Function\console\session.json`입니다. 로그인 정보는 현재 Windows 사용자만 복호화할 수 있도록 암호화되어 있습니다. |
| Mac | 로그인 키체인(서비스 이름 `io.thebackend.function.console`)과 `~/Library/Application Support/AFI/Function/console/session.json`입니다. |

## 로그인에 실패한 경우

| 오류 코드 | 원인과 해결 방법 |
|---|---|
| `CONSOLE_LOGIN_TIMEOUT` | 5분 안에 브라우저 로그인을 마치지 않은 경우입니다. `backend login`을 다시 실행합니다. |
| `CONSOLE_LOGIN_FAILED` | 콘솔 로그인이 완료되지 않은 경우입니다. `backend login`을 다시 실행합니다. |
| `CONSOLE_CLI_NOT_ALLOWED` | 이 계정은 CLI 사용이 허용되어 있지 않습니다. 일반 관리자 계정이라면 소유 계정에서 CLI 사용을 허용받아야 합니다. |
| `USAGE` | `--non-interactive`와 `--no-browser`를 함께 사용한 경우입니다. `--no-browser`는 코드를 입력해야 하므로 터미널에서 실행하거나, 자동화 환경에서는 `BACKEND_CONSOLE_TOKEN`을 사용합니다. |
| `BUSY` | 다른 `backend` 명령이 로그인 정보를 갱신하고 있습니다. 잠시 뒤 다시 실행합니다. |
