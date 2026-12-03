---
title: Function-1.2.1
date: 2026-12-02T10:00
slug: Function-1-2-1
---

:::info 업데이트 요약
[설치] Windows에서 MSIX로 설치된 앱(Microsoft Store 앱 등)에서 `backend update`를 실행하면 `UNSAFE_INSTALL_ROOT` 오류가 발생하던 문제를 수정했습니다.  
[배포] `backend deploy`가 서버의 배포 처리가 끝날 때까지 결과를 기다리도록 변경했습니다.  
:::

:::caution 1.2.0에서 업데이트 시 주의
1.2.0의 `backend update`는 MSIX로 설치된 앱에서 실행하면 `UNSAFE_INSTALL_ROOT` 오류가 발생합니다.  
1.2.1로 업데이트할 때는 시작 메뉴에서 실행한 PowerShell에서 `backend update`를 실행해 주세요.  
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

이미 설치한 경우 `backend update`로 업데이트할 수 있습니다. [[업데이트]](/sdk-docs/function/upgrade)  

## Versions
뒤끝펑션 SDK는 뒤끝베이스 5.18.17을 베이스로 하고 있습니다.  

## 1.2.1 Update
**[Fix]**
- (Windows) MSIX로 설치된 앱(Microsoft Store 앱 등)에서 `backend update`를 실행하면 `AppData` 폴더에 표시되는 해당 앱의 권한 때문에 `UNSAFE_INSTALL_ROOT` 오류가 발생하던 문제를 수정했습니다. [[Windows 설치]](/sdk-docs/function/work-in-windows/install#설치-폴더-권한-때문에-멈춘-경우)

**[Update]**
- (Windows) MSIX로 설치된 앱에서 설치·업데이트할 때의 동작을 변경했습니다.
  - 설치 폴더가 앱 전용 저장소로 리디렉션되면 설치하지 않고 `INSTALL_ROOT_VIRTUALIZED` 오류를 반환합니다. [[업데이트]](/sdk-docs/function/upgrade#개발-도구-업데이트에-실패한-경우)
  - 설치 명령은 사용자 PATH를 변경하지 않습니다.
  - 설치 폴더 권한 오류로 중단되거나 사용자 PATH를 변경하지 않은 경우, 시작 메뉴에서 실행한 PowerShell에서 다시 실행하도록 안내합니다.
- 서버가 배포 요청을 접수한 뒤 처리하는 경우, `backend deploy`가 처리 결과를 최대 15분 동안 기다립니다. [[배포]](/sdk-docs/function/cli/deploy)
  - 기다리는 중 Ctrl+C로 중단하면 `CANCELLED`로 종료되며, 서버의 배포는 계속 진행됩니다.
  - 15분 안에 처리가 끝나지 않으면 작업 ID와 함께 `REMOTE_TIMEOUT` 오류를 반환합니다.
- 보안 검사에서 배포 패키지가 거부되면(`FUNCTION_PACKAGE_REJECTED`) 서버가 보낸 거부 내역에서 파일과 사유를 최대 5개까지 표시합니다. 서버가 거부 내역을 보내지 않으면 기존 메시지만 표시합니다.
- 오류 코드 `FUNCTION_DEPLOY_FAILED`(배포 작업 실패), `UPLOAD_JOB_NOT_FOUND`(배포 작업 조회 불가)를 추가했습니다. [[배포 오류 코드]](/sdk-docs/function/cli/deploy#배포에-실패한-경우)
