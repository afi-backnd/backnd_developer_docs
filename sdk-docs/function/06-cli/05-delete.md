---
sidebar_label: 삭제
description: "삭제"
---

# 삭제

`backend delete`는 서버에 배포된 함수를 삭제합니다.  
삭제한 함수는 되돌릴 수 없습니다. 클라이언트에서 해당 함수를 더 이상 호출하지 않는지 먼저 확인해 주세요.  
삭제하려면 `backend config`로 [뒤끝펑션 인증키를 등록](/sdk-docs/function/cli/setting)하고, `backend login`으로 [뒤끝 콘솔 계정에 로그인](/sdk-docs/function/cli/login)해야 합니다.  
로그인한 콘솔 계정에는 2단계 인증이 설정돼 있어야 합니다. 해당 계정의 인증 앱(OTP 앱)을 준비해 주세요.  

## 삭제하기

삭제할 함수 이름을 입력합니다.  

```powershell
backend delete MyFunction
```

먼저 어느 인증 정보(프로필)를 사용하는지 표시되고, 이어서 삭제할 함수와 프로필, 콘솔 로그인을 다시 안내한 뒤 확인 질문이 표시됩니다. 프로필을 확인한 뒤 `y`를 입력합니다.  

```text
Target: profile 'dev' (authProfile in C:\work\MyFunction\backend-function.json) -> https://function.uploader.thebackend.io/function

Delete function 'MyFunction' with profile 'dev'
  Profile source: authProfile in C:\work\MyFunction\backend-function.json
  Console:        owner (stored login)
  Two-step code:  asked before sending
  Other profiles: live
  Change the project's profile with "backend config use <profile>", or pass --profile <profile> for one command.
Delete remote function 'MyFunction' with profile 'dev'? [y/N]:
```

`Two-step code`가 `asked before sending`이면 확인 질문에 답하고 인증키와 콘솔 로그인을 확인한 뒤 아래 질문이 표시됩니다. 인증 앱의 현재 6자리 코드를 입력하고 Enter를 누르면 삭제 요청을 보냅니다. 입력한 숫자 대신 한 글자마다 `*`가 표시되고, Backspace로 지울 수 있습니다. `123 456`처럼 공백을 넣어도 됩니다.  

```text
Two-step verification code (6 digits): ******
```

요청을 보낸 뒤 서버가 처리하는 동안에는 기다린 시간이 초 단위로 표시됩니다(`Waiting for the server to delete the function ... 4s`). 터미널에서 실행할 때만 표시됩니다.  

`--yes`는 삭제 확인 질문만 건너뛰며 2단계 인증 코드를 대신하지 않습니다. [자동화 환경](/sdk-docs/function/cli/login#자동화-환경에서-배포하기)에서 환경 변수에 현재 코드를 넣으면 `Two-step code:  BACKEND_CONSOLE_OTP`가 표시됩니다. 이때는 코드를 묻지 않고, 거부되어도 다시 묻지 않고 끝납니다.  

결과에 `"ok": true`가 표시되면 삭제가 완료된 것입니다.  
프로젝트 폴더에서 실행할 때는 함수 이름을 생략할 수 있으며, 이때는 `backend-function.json`의 `functionName`을 삭제합니다.  

:::caution 사용하는 프로필을 확인하세요
프로필은 `--profile`, 프로젝트의 `authProfile`(`backend config use`로 연결한 프로필), `default` 순서로 정해집니다.  
프로젝트 폴더 안에서 실행하면 함수 이름을 입력해도(`backend delete MyFunction`) 그 프로젝트의 `authProfile`을 사용합니다. 프로젝트 폴더가 아닌 곳에서 실행하면 `default`를 사용하므로, 다른 프로필의 함수를 삭제하려면 `--profile`을 함께 입력해 주세요.  
확인 질문의 `with profile '...'`이 삭제하려는 뒤끝 프로젝트의 프로필인지 확인해 주세요. 자세한 내용은 [인증 정보 등록](/sdk-docs/function/cli/setting#여러-프로필-사용하기)을 참고해 주세요.  
:::

## 삭제 전에 확인만 하기

`--dry-run`을 추가하면 서버에 요청하지 않고 삭제할 함수 이름, 사용할 프로필, 2단계 인증 코드를 받을 방법을 보여 줍니다. 인증 정보가 없어도 실행할 수 있습니다.  

```powershell
backend delete MyFunction --dry-run
```

```json
{
  "command": "delete",
  "data": {
    "consoleSession": "valid",
    "dryRun": true,
    "endpoint": "https://function.uploader.thebackend.io/function",
    "function": "MyFunction",
    "manifest": "C:\\work\\MyFunction\\backend-function.json",
    "method": "DELETE",
    "profile": "default",
    "profileSource": "default",
    "project": "C:\\work\\MyFunction",
    "twoStepCode": "terminal"
  },
  "error": null,
  "ok": true,
  "schemaVersion": 1
}
```

`profile`이 사용할 프로필이고, `profileSource`가 그 프로필이 정해진 곳(`flag`는 `--profile`, `project`는 프로젝트의 `authProfile`, `default`는 기본값)입니다. `--project`로 프로젝트를 직접 지정하면 `authProfile`이 없어도 `project`로 표시됩니다.  
`consoleSession`은 콘솔 로그인 상태(`valid`, `expired`, `env`, `missing`)입니다. 뜻은 [배포](/sdk-docs/function/cli/deploy#배포-전에-확인만-하기) 문서와 같습니다.  
`twoStepCode`가 `env`이면 `BACKEND_CONSOLE_OTP`가 설정되어 있고, `terminal`이면 실제 삭제 시 터미널에서 코드를 묻습니다. `missing`이면 코드를 받을 수 없어 실제 삭제는 `CONSOLE_OTP_REQUIRED`로 끝납니다.  

## 삭제에 실패한 경우

터미널에서 입력한 코드를 서버가 거부하면 함수는 삭제되지 않습니다. 새 코드를 입력해 주세요. 한 번의 삭제 명령에서 코드를 최대 3개까지 보내며, 방금 거부된 코드를 다시 입력하면 보내지 않습니다. 안내 문구는 [배포에 실패한 경우](/sdk-docs/function/cli/deploy#배포에-실패한-경우)와 같습니다.  
아래 표에서 `CONSOLE_OTP_`로 시작하는 오류의 종료 코드는 모두 `3`입니다.  

| 오류 코드 | 원인과 해결 방법 |
|---|---|
| `AUTH_REQUIRED` | 인증키가 등록되어 있지 않습니다. `Target:` 줄의 프로필을 확인하고 [인증 정보 등록](/sdk-docs/function/cli/setting)을 진행합니다. |
| `CONSOLE_LOGIN_REQUIRED` | 콘솔에 로그인하지 않았거나 로그인이 만료된 경우입니다. `backend login`을 실행합니다. [콘솔 로그인](/sdk-docs/function/cli/login) |
| `CONSOLE_OTP_REQUIRED` | 코드를 입력할 수 없는 환경인데 `BACKEND_CONSOLE_OTP`가 설정되어 있지 않거나, 서버에 코드가 전달되지 않은 경우입니다. 터미널에서 입력하거나 `BACKEND_CONSOLE_OTP`에 현재 코드를 넣어 다시 실행합니다. |
| `CONSOLE_OTP_INVALID` | 코드가 틀렸거나 만료되었거나 이미 사용된 경우입니다. 이때 함수는 삭제되지 않습니다. `BACKEND_CONSOLE_OTP`의 값이 숫자 6자리가 아니어도 이 오류가 납니다. 인증 앱의 새 6자리 코드로 다시 실행합니다. |
| `CONSOLE_OTP_NOT_ENABLED` | 로그인한 계정에 2단계 인증이 설정되어 있지 않습니다. 뒤끝 콘솔에서 해당 계정에 2단계 인증을 설정한 뒤 다시 실행합니다. |
| `CONSOLE_OTP_LOCKED` | 잘못된 코드를 반복해서 보내 2단계 인증이 잠긴 경우입니다. 최대 15분 기다린 뒤 새 코드로 다시 실행합니다. |
| `CONSOLE_PROJECT_FORBIDDEN`, `FUNCTION_AUTH_KEY_INVALID`, `CONSOLE_UNAUTHORIZED`, `CONSOLE_TOKEN_INVALID`, `CONSOLE_CLI_NOT_ALLOWED`, `CONSOLE_REFRESH_FAILED`, `CONSOLE_SESSION_CHANGED`, `REMOTE_UNAVAILABLE` | 원인과 해결 방법은 [배포에 실패한 경우](/sdk-docs/function/cli/deploy#배포에-실패한-경우)와 같습니다. |
| `PROJECT_NOT_FOUND` | 프로젝트 폴더 밖에서 함수 이름 없이 실행한 경우입니다. 함수 이름을 입력하거나, 프로젝트 폴더로 이동하거나, `--project`로 프로젝트를 지정합니다. |
| `CONFIRMATION_REQUIRED` | 확인 질문에 답할 수 없는 환경입니다. 자동화 스크립트에서는 `--yes`를 함께 입력합니다. |
| `CANCELLED` | 확인 질문에 `y`(또는 `yes`) 외의 값을 입력해 취소한 경우입니다. |
| `REMOTE_HTTP` | 서버가 요청을 거부한 경우입니다. `error.details`의 응답 내용에서 함수 이름과 인증키를 확인합니다. |
| `REMOTE_TIMEOUT` | 서버의 응답 시간이 초과된 경우입니다. 서버에서는 삭제가 완료되었을 수 있으므로, 다시 삭제하기 전에 뒤끝 콘솔에서 함수를 확인합니다. |
| `REMOTE_TRANSPORT` | 네트워크에 연결할 수 없는 경우입니다. 인터넷 연결과 방화벽 설정을 확인합니다. 삭제가 완료되었는지 알 수 없으므로 뒤끝 콘솔에서 함수를 확인합니다. |
