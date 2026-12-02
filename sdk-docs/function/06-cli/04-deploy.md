---
sidebar_label: 배포
description: "배포"
---

# 배포

`backend deploy`는 프로젝트를 서버용으로 빌드한 뒤 서버에 배포합니다.  
배포하기 전에 아래 세 가지를 준비해 주세요.  

1. `backend config`로 [뒤끝펑션 인증키를 등록](/sdk-docs/function/cli/setting)합니다. 인증키는 배포할 뒤끝 프로젝트를 정합니다.  
2. `backend login`으로 [뒤끝 콘솔 계정에 로그인](/sdk-docs/function/cli/login)합니다. 로그인한 계정이 그 프로젝트의 소유 계정이거나 소유 계정에 속한 일반 관리자 계정이어야 배포할 수 있습니다. 로그인은 한동안 유지되며, 만료되면 `CONSOLE_LOGIN_REQUIRED`가 표시되므로 `backend login`을 다시 실행합니다.  
3. 로그인한 콘솔 계정에 2단계 인증을 설정하고, 해당 계정의 인증 앱(OTP 앱)을 준비합니다.  

## 배포하기

프로젝트 폴더에서 아래 명령을 실행합니다.  

```powershell
backend deploy
```

1. 어느 인증 정보(프로필)로 배포하는지 표시합니다.  

   ```text
   Target: profile 'dev' (authProfile in C:\work\MyFunction\backend-function.json) -> https://function.uploader.thebackend.io/function/dotnet8
   ```

2. 프로젝트를 서버용으로 빌드합니다.  
3. 빌드가 끝나면 배포할 함수와 **사용할 프로필**, **콘솔 로그인**, **2단계 인증 코드 입력 방법**을 안내하고 확인 질문을 표시합니다.  

   ```text
   Deploy function 'MyFunction' with profile 'dev'
     Profile source: authProfile in C:\work\MyFunction\backend-function.json
     Console:        owner (stored login)
     Two-step code:  asked before sending
     ZIP:            C:\work\MyFunction\.backend\publish.zip
     SHA256:         53d077a3d0a4ee9288166b66c8b3216068c021a5ab83fc9ae01a736296f39dec
     Other profiles: live
     Change the project's profile with "backend config use <profile>", or pass --profile <profile> for one command.
   Deploy function 'MyFunction' with profile 'dev'? [y/N]:
   ```

   | 줄 | 의미 |
   |---|---|
   | `with profile '...'` | 이 프로필에 등록한 뒤끝 프로젝트에 배포됩니다. |
   | `Profile source` | 프로필이 정해진 곳입니다. `authProfile in ...`은 프로젝트에 연결한 프로필, `--profile`은 이번 명령에서 지정한 프로필, `no profile is linked ...`는 연결한 프로필이 없어 `default`를 사용한다는 뜻입니다. |
   | `Console` | 배포에 사용할 콘솔 로그인입니다. `owner (stored login)`은 `backend login`으로 저장한 소유 계정, `GM (stored login)`은 일반 관리자 계정, `BACKEND_CONSOLE_TOKEN (PAT)`은 환경 변수의 CLI 액세스 키입니다. |
   | `Two-step code` | `asked before sending`이면 전송 직전에 터미널에서 코드를 묻습니다. `BACKEND_CONSOLE_OTP`이면 환경 변수에 넣은 코드를 사용하고 묻지 않습니다. |
   | `Other profiles` | 등록되어 있는 다른 프로필입니다. 프로필이 하나뿐이면 표시되지 않습니다. |

4. 배포할 함수와 프로필이 맞으면 `y`를 입력합니다. 다르면 `n`을 입력해 취소합니다.  
5. 인증키와 콘솔 로그인을 확인한 뒤 아래 질문이 표시됩니다. 인증 앱의 현재 6자리 코드를 입력하고 Enter를 누르면 배포 요청을 보냅니다. 입력한 숫자 대신 한 글자마다 `*`가 표시되고, Backspace로 지울 수 있습니다. `123 456`처럼 공백을 넣어도 됩니다.  

   ```text
   Two-step verification code (6 digits): ******
   ```

6. 요청을 보내는 동안 ZIP을 보낸 양이 막대로 표시되고, 다 보낸 뒤 서버가 처리하는 동안에는 기다린 시간이 초 단위로 표시됩니다. 서버 처리에는 수십 초가 걸릴 수 있습니다. 막대와 기다린 시간은 터미널에서 실행할 때만 표시되며, 출력을 파일로 보내거나 빌드 서버에서 실행하면 표시되지 않습니다.  

   ```text
   Uploading  [########################] 100%  30.9 MB / 30.9 MB
   Waiting for the uploader ... 4s
   ```

   서버가 배포 패키지를 먼저 접수하고 보안 검사와 배포를 이어서 처리하면 아래 안내가 표시됩니다. `backend`는 결과가 나올 때까지 최대 15분 동안 처리 상태를 확인하며, 기다린 시간은 업로드가 끝난 시각부터 이어서 표시됩니다. 이 동작은 1.2.1부터 지원합니다.  

   ```text
   The uploader accepted the function package and is checking it (upload job <작업 ID>); waiting for the result.
   Waiting for the uploader ... 42s
   ```

   기다리는 동안 Ctrl+C를 누르면 `backend`는 기다림을 멈추고 `CANCELLED`로 끝나지만, 서버의 배포는 계속 진행됩니다. 다시 배포하기 전에 뒤끝 콘솔에서 함수를 확인해 주세요.  

결과에 `"ok": true`가 표시되면 배포가 완료된 것입니다.  
뒤끝 콘솔의 뒤끝펑션 메뉴에서 배포한 함수를 확인할 수 있습니다.  

:::info 배포되는 함수 이름
함수 이름은 `backend-function.json`의 `functionName`입니다. `backend new`로 만들었다면 프로젝트 이름과 같습니다.  
같은 이름의 함수가 이미 서버에 있으면 새로 배포한 내용으로 바뀝니다.  
:::

:::caution 배포할 뒤끝 프로젝트가 맞는지 확인하세요
확인 질문의 `with profile '...'`이 배포하려는 뒤끝 프로젝트의 프로필인지 확인해 주세요. 프로필이 다르면 다른 뒤끝 프로젝트(예: 라이브 프로젝트)에 같은 이름의 함수가 바로 배포됩니다.  
개발 프로젝트와 라이브 프로젝트를 함께 쓴다면 프로젝트에는 개발 프로필을 연결해 두고(`backend config use dev`), 라이브 배포에만 `--profile live`를 붙이는 방법을 권장합니다. 자세한 내용은 [인증 정보 등록](/sdk-docs/function/cli/setting#개발-프로젝트와-라이브-프로젝트-나눠-쓰기)을 참고해 주세요.  
`--yes`는 확인 질문만 건너뛰며 2단계 인증 코드를 대신하지 않습니다. 빌드 서버에서는 [자동화 환경에서 배포하기](/sdk-docs/function/cli/login#자동화-환경에서-배포하기)를 참고해 주세요.  
:::

:::info 배포 직후 호출
배포 직후 몇 초 동안은 서버에서 함수를 준비하므로 `backend invoke`가 `ResourceConflictException`(`The function is currently in the following state: Pending`)으로 실패할 수 있습니다. 잠시 기다린 뒤 다시 호출해 주세요.  
:::

## 함수 이름과 설명 지정하기

다른 이름으로 배포하려면 함수 이름을 함께 입력합니다.  

```powershell
backend deploy MyFunction2
```

함수 설명을 함께 등록하려면 `--description`을 사용합니다.  
지정하지 않으면 `backend-function.json`의 `description` 값을 사용합니다.  

```powershell
backend deploy --description "출석 보상을 지급하는 함수"
```

함수 이름은 영문, 숫자, `_`, `-`로 최대 64자입니다. 한글은 사용할 수 없습니다.  

## 배포 전에 확인만 하기

`--dry-run`을 추가하면 빌드와 업로드 없이 배포할 함수 이름, 파일 위치, 사용할 프로필을 보여 줍니다. 인증 정보가 없어도 실행할 수 있습니다.  

```powershell
backend deploy --dry-run
```

```json
{
  "command": "deploy",
  "data": {
    "buildRequired": true,
    "consoleSession": "valid",
    "dryRun": true,
    "endpoint": "https://function.uploader.thebackend.io/function/dotnet8/",
    "function": "MyFunction",
    "manifest": "C:\\work\\MyFunction\\backend-function.json",
    "method": "POST",
    "profile": "default",
    "profileSource": "default",
    "project": "C:\\work\\MyFunction",
    "sha256": null,
    "twoStepCode": "terminal",
    "zip": "C:\\work\\MyFunction\\.backend/publish.zip"
  },
  "error": null,
  "ok": true,
  "schemaVersion": 1
}
```

`profile`은 사용할 프로필 이름이고, `profileSource`는 그 프로필이 어디서 정해졌는지를 알려 줍니다. `flag`는 `--profile`, `project`는 프로젝트의 `authProfile`(`--project`로 프로젝트를 직접 지정하면 `authProfile`이 없어도 `project`로 표시됩니다), `default`는 기본값입니다.  
`consoleSession`은 콘솔 로그인 상태입니다. `valid`는 로그인되어 있음, `expired`는 저장된 로그인의 만료 시각이 지남(배포할 때 자동으로 갱신), `env`는 `BACKEND_CONSOLE_TOKEN` 사용, `missing`은 로그인하지 않음입니다. `missing`이면 실제 배포는 `CONSOLE_LOGIN_REQUIRED`로 끝납니다.  
`twoStepCode`는 실제 배포에서 코드를 받을 방법입니다. `env`는 `BACKEND_CONSOLE_OTP`가 설정되어 있고, `terminal`은 전송 직전에 코드를 묻는다는 뜻입니다. `missing`이면 코드를 받을 수 없어 실제 배포는 빌드 전에 `CONSOLE_OTP_REQUIRED`로 끝납니다.  

## 이미 만든 배포 파일 올리기

`backend build`로 만든 ZIP 파일을 그대로 올리려면 함수 이름과 파일 경로를 함께 입력합니다.  

```powershell
backend deploy MyFunction C:\work\MyFunction\.backend\publish.zip
```

ZIP 파일을 직접 올릴 때는 프로젝트 정보를 사용하지 않으므로 사용할 프로필을 명확히 해야 합니다.  
현재 폴더가 `authProfile`이 지정된 프로젝트 안인데 `--profile`이나 `--project`가 없으면, 프로젝트의 프로필과 `default` 중 어느 쪽인지 알 수 없어 아래 오류로 끝납니다.  

```json
"error": {
  "code": "PROFILE_AMBIGUOUS",
  "message": "This directory belongs to the project in C:\\work\\MyFunction\\backend-function.json, which uses profile 'live', but an explicit ZIP deploy would use profile 'default'. Pass --profile live (or --profile default) or --project <dir> to choose."
}
```

메시지대로 `--profile`로 프로필을 지정해 다시 실행합니다.  

```powershell
backend deploy MyFunction C:\work\MyFunction\.backend\publish.zip --profile live
```

## 배포 후 확인하기

- 배포 직후 처음 호출할 때는 함수가 활성화되는 시간 때문에 응답이 느릴 수 있습니다. [응답 시간](/sdk-docs/function/basic/respone-time) 문서를 참고해 주세요.  
- 내 PC에서 실행할 때와 서버에서 실행할 때는 실행 환경과 권한이 다릅니다. 배포한 뒤 유니티에서 실제로 호출해 결과를 확인해 주세요.  

## 배포에 실패한 경우

터미널에서 입력한 코드를 서버가 거부하면 배포되지 않습니다. 아래 안내가 나오면 인증 앱의 현재 코드를 입력합니다. 배포 명령 한 번에 코드를 최대 3개까지 보냅니다.  

```text
The uploader did not accept that two-step verification code; nothing was changed. Type the current code from the authenticator app.
```

방금 거부된 코드를 다시 입력하면 서버로 보내지 않고 아래 안내를 표시합니다. 인증 앱에 다음 코드가 표시될 때까지 기다려 주세요.  

```text
That code was just refused. Wait until the authenticator app shows the next code, then type it.
```

아래 표에서 `CONSOLE_OTP_`로 시작하는 오류의 종료 코드는 모두 `3`입니다.  

| 오류 코드 | 원인과 해결 방법 |
|---|---|
| `AUTH_REQUIRED` | 인증키가 등록되어 있지 않습니다. `Target:` 줄의 프로필을 확인하고 [인증 정보 등록](/sdk-docs/function/cli/setting)을 진행합니다. |
| `CONSOLE_LOGIN_REQUIRED` | 콘솔에 로그인하지 않았거나 로그인이 만료된 경우입니다. `backend login`을 실행합니다. 로그인 상태는 빌드 전에 확인하므로 이때는 빌드도 진행되지 않습니다. [콘솔 로그인](/sdk-docs/function/cli/login) |
| `CONSOLE_OTP_REQUIRED` | 코드를 입력할 수 없는 환경인데 `BACKEND_CONSOLE_OTP`가 설정되어 있지 않거나, 서버에 코드가 전달되지 않은 경우입니다. 터미널에서 입력하거나 `BACKEND_CONSOLE_OTP`에 현재 코드를 넣어 다시 실행합니다. |
| `CONSOLE_OTP_INVALID` | 코드가 틀렸거나 만료되었거나 이미 사용된 경우입니다. 이때 함수는 배포되지 않습니다. `BACKEND_CONSOLE_OTP`의 값이 숫자 6자리가 아니어도 이 오류가 납니다. 인증 앱의 새 6자리 코드로 다시 실행합니다. |
| `CONSOLE_OTP_NOT_ENABLED` | 로그인한 계정에 2단계 인증이 설정되어 있지 않습니다. 뒤끝 콘솔에서 해당 계정에 2단계 인증을 설정한 뒤 다시 실행합니다. |
| `CONSOLE_OTP_LOCKED` | 잘못된 코드를 반복해서 보내 2단계 인증이 잠긴 경우입니다. 최대 15분 기다린 뒤 새 코드로 다시 실행합니다. |
| `CONSOLE_PROJECT_FORBIDDEN` | 로그인한 콘솔 계정이 이 프로젝트의 소유 계정이나 그 계정의 일반 관리자가 아니거나, 계정 또는 프로젝트가 정지된 경우입니다. 프로젝트를 만든 계정으로 다시 로그인(`backend login`)하거나, `Profile source`의 프로필이 맞는지 확인합니다. |
| `FUNCTION_AUTH_KEY_INVALID` | 서버가 뒤끝펑션 인증키를 거부한 경우입니다. 뒤끝 콘솔에서 인증키를 다시 복사해 `backend config`로 등록합니다. |
| `CONSOLE_UNAUTHORIZED` | 콘솔 로그인을 갱신한 뒤에도 서버가 로그인을 받아들이지 않는 경우입니다. `backend login`으로 다시 로그인합니다. 계속 같은 오류가 나면 아래 `CONSOLE_CLI_NOT_ALLOWED` 항목도 확인합니다. |
| `CONSOLE_TOKEN_INVALID` | `BACKEND_CONSOLE_TOKEN`의 CLI 액세스 키가 비어 있거나, 형식이 틀렸거나, 만료·폐기된 경우입니다. 값에는 `Bearer ` 없이 키만 넣습니다. |
| `CONSOLE_CLI_NOT_ALLOWED` | 로그인한 계정에 CLI 사용이 허용되어 있지 않아 콘솔 로그인을 갱신할 수 없는 경우입니다. 소유 계정에서 CLI 사용을 허용받은 뒤 다시 실행합니다. |
| `CONSOLE_REFRESH_FAILED` | 네트워크 또는 서버 오류로 콘솔 로그인을 갱신할 수 없는 경우입니다. 이때 함수는 배포되지 않습니다. 잠시 뒤 다시 실행하고, 계속 실패하면 `backend login`으로 다시 로그인합니다. |
| `CONSOLE_SESSION_CHANGED` | 배포하는 동안 다른 창에서 `backend login`이나 `backend logout`을 실행한 경우입니다. 다른 계정으로 배포되지 않도록 `backend`가 배포를 멈춥니다. 다시 실행합니다. |
| `REMOTE_UNAVAILABLE` | 서버가 일시적으로 콘솔 로그인을 확인할 수 없는 경우입니다. `backend`는 요청을 자동으로 다시 보내지 않습니다. 배포가 반영되었는지 확실하지 않으므로 뒤끝 콘솔에서 함수를 확인한 뒤 잠시 뒤 다시 실행합니다. |
| `ARTIFACT_CHANGED` | 콘솔 로그인을 갱신하거나 2단계 인증 코드를 다시 입력하는 동안 배포 파일(ZIP)이 바뀐 경우입니다. `backend`는 바뀐 파일을 다시 보내지 않으므로 다시 실행합니다. |
| `PROFILE_AMBIGUOUS` | ZIP 파일을 직접 올릴 때 사용할 프로필을 정할 수 없습니다. `--profile` 또는 `--project`를 지정합니다. |
| `INVALID_ARGUMENT` | 함수 이름이 규칙(영문, 숫자, `_`, `-`로 최대 64자)에 맞지 않거나, 직접 올린 파일이 ZIP이 아니거나, ZIP의 최상위에 `BackendFunction.dll`이 없습니다. 메시지를 확인합니다. |
| `FUNCTION_PACKAGE_REJECTED` | 서버의 보안 검사에서 배포 패키지가 거부된 경우입니다. 이때 함수는 배포되지 않습니다. 1.2.1부터는 메시지 끝의 `Reasons (static scan):` 또는 `Reasons (AI review):` 뒤에 거부된 파일과 사유가 최대 5개까지 표시됩니다. 보안 검사가 허용하지 않는 코드를 함수에서 뺀 뒤 다시 빌드해 배포합니다. 원인을 알 수 없으면 뒤끝에 문의해 주세요. |
| `FUNCTION_DEPLOY_FAILED` | 서버가 배포 패키지를 접수한 뒤 배포 작업이 실패한 경우입니다. 메시지 끝에 실패 사유가 표시됩니다. 뒤끝 콘솔에서 함수를 확인한 뒤 다시 배포합니다. 1.2.1부터 표시됩니다. |
| `UPLOAD_JOB_NOT_FOUND` | 서버가 접수한 배포 작업의 결과를 조회할 수 없는 경우입니다. 배포가 반영되었을 수 있으므로 뒤끝 콘솔에서 함수를 확인한 뒤 다시 실행합니다. 1.2.1부터 표시됩니다. |
| `PROJECT_NOT_FOUND` | 프로젝트 폴더 밖에서 ZIP 파일 없이 배포한 경우입니다. 프로젝트 폴더로 이동하거나 `--project`로 지정합니다. |
| `CONFIRMATION_REQUIRED` | 확인 질문에 답할 수 없는 환경입니다. 자동화 스크립트에서는 `--yes`를 함께 입력합니다. |
| `CANCELLED` | 확인 질문에 `y`(또는 `yes`) 외의 값을 입력해 취소한 경우입니다. 서버의 처리 결과를 기다리는 동안 Ctrl+C로 멈춘 경우에도 이 오류로 끝나며, 이때 서버의 배포는 계속 진행됩니다. 다시 배포하기 전에 뒤끝 콘솔에서 함수를 확인합니다. |
| `REMOTE_HTTP` | 서버가 요청을 거부한 경우입니다. `error.details`의 응답 내용을 확인합니다. 인증키가 올바른지, 뒤끝펑션이 활성화되어 있는지 확인합니다. |
| `REMOTE_TIMEOUT` | 서버의 응답 시간이 초과되었거나, 서버가 접수한 배포 작업이 15분 안에 끝나지 않은 경우입니다. 서버에서는 배포가 완료되었거나 계속 진행 중일 수 있으므로, 다시 배포하기 전에 뒤끝 콘솔에서 함수를 확인합니다. |
| `REMOTE_TRANSPORT` | 네트워크에 연결할 수 없는 경우입니다. 인터넷 연결과 방화벽 설정을 확인합니다. |
| `BUILD_FAILED` | 빌드에 실패한 경우입니다. [빌드](/sdk-docs/function/cli/build#빌드에-실패한-경우) 문서를 참고해 주세요. |
