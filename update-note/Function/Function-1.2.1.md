---
title: Function-1.2.1
date: 2026-12-02T10:00
slug: Function-1-2-1
---

:::info 업데이트 요약
AI 코딩 도구처럼 Microsoft Store 형식(MSIX)으로 설치된 앱이 연 터미널에서 `backend update`를 실행하면 `UNSAFE_INSTALL_ROOT` 오류로 멈추던 문제를 수정했습니다.  
서버가 배포 패키지를 먼저 접수하고 이어서 처리하는 경우, `backend deploy`가 결과가 나올 때까지 처리 상태를 확인하며 기다립니다.  
서버의 보안 검사가 배포 패키지를 거부하면 거부된 파일과 사유를 함께 표시합니다.  
:::

:::caution 1.2.0에서 업데이트한다면
1.2.0의 `backend update`는 Microsoft Store 형식으로 설치된 앱이 연 터미널에서 실행하면 계속 `UNSAFE_INSTALL_ROOT` 오류로 멈춥니다. 1.2.1로 업데이트할 때는 시작 메뉴에서 연 PowerShell에서 `backend update`를 실행해 주세요.  
:::

<!--truncate-->
## 설치

**Windows** (PowerShell)

```powershell
irm https://developer.thebackend.io/sdk/BackendFunction/live/install.ps1 | iex
```

**Mac** (터미널)

```bash
curl -fsSL https://developer.thebackend.io/sdk/BackendFunction/live/install.sh | bash
```

이미 설치했다면 `backend update`로 업데이트합니다. 자세한 방법은 [업데이트](/sdk-docs/function/upgrade) 문서를 참고해 주세요.  

## Versions
뒤끝펑션 SDK는 뒤끝베이스 5.18.17을 베이스로 하고 있습니다.  

## 1.2.1 Update
**[설치와 업데이트]**
- AI 코딩 도구처럼 Microsoft Store 형식(MSIX)으로 설치된 앱이 연 터미널에서 `backend update`를 실행하면, Windows가 그 앱에만 보여 주는 `AppData` 폴더 권한 때문에 `UNSAFE_INSTALL_ROOT` 오류로 멈추던 문제를 수정했습니다. [설치 폴더 권한 때문에 멈춘 경우](/sdk-docs/function/work-in-windows/install#설치-폴더-권한-때문에-멈춘-경우)
- 그런 터미널에서 설치 폴더가 그 앱 전용 저장소에 있거나 Windows가 새 폴더를 그 앱 전용 저장소에 만드는 경우에는 `INSTALL_ROOT_VIRTUALIZED` 오류로 멈추고 아무것도 바꾸지 않습니다. 그대로 설치하면 그 앱 밖의 프로그램에서는 `backend`를 찾을 수 없기 때문입니다. [업데이트에 실패한 경우](/sdk-docs/function/upgrade#개발-도구-업데이트에-실패한-경우)
- 설치 명령이 그런 터미널에서 설치 폴더 권한 때문에 멈추면, 시작 메뉴에서 연 PowerShell에서 다시 실행하라는 안내를 메시지에 함께 표시합니다.
- 그런 터미널에서 `AppData` 밖의 폴더를 지정해 설치 명령으로 설치하면 사용자 PATH를 바꾸지 않고 안내를 표시합니다. 그 앱 안에서 바꾼 사용자 PATH는 그 앱 안에서만 보이기 때문입니다.

**[배포]**
- 서버가 배포 패키지를 먼저 접수하고 보안 검사와 배포를 이어서 처리하면, `backend deploy`가 결과가 나올 때까지 최대 15분 동안 처리 상태를 확인하며 기다립니다. 기다린 시간은 업로드가 끝난 시각부터 이어서 표시합니다. [배포](/sdk-docs/function/cli/deploy)
- 결과를 기다리는 동안 Ctrl+C로 멈추면 `CANCELLED`로 끝나고, 서버의 배포는 계속 진행되므로 뒤끝 콘솔에서 함수를 확인하라고 안내합니다.
- 서버의 보안 검사가 배포 패키지를 거부하면(`FUNCTION_PACKAGE_REJECTED`) 거부된 파일과 사유를 최대 5개까지 메시지에 표시합니다.
- 접수된 배포 작업이 실패하면 `FUNCTION_DEPLOY_FAILED`, 작업 결과를 조회할 수 없으면 `UPLOAD_JOB_NOT_FOUND`로 끝납니다. 15분 안에 끝나지 않으면 작업 ID와 함께 `REMOTE_TIMEOUT`으로 끝납니다. [배포에 실패한 경우](/sdk-docs/function/cli/deploy#배포에-실패한-경우)

**[개발자 문서]**
- [영수증 검증](/sdk-docs/function/backnd-features/receipt-check/validate-receipt) 문서의 `UsedReceipt` 예제가 `errorData`를 `GetErrorData()`로 읽도록 수정했습니다. 오류 응답에서는 `GetReturnValuetoJSON()`이 `null`을 반환합니다.
- 오류 코드 표의 원인 설명을 오류가 나는 경우를 기준으로 정리했습니다.
