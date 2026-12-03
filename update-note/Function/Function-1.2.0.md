---
title: Function-1.2.0
date: 2026-12-01T10:00
slug: Function-1-2-0
---

:::info 업데이트 요약
[배포] 함수를 배포·삭제할 때 뒤끝 콘솔 로그인과 2단계 인증이 필요합니다.  
[배포] 배포 시 업로드 진행 상황과 서버 처리 대기 시간을 표시합니다.  
[뒤끝 데이터베이스] 테이블 생성 시 컬럼 기본값의 백슬래시(`\`)가 정상적으로 처리되지 않던 현상을 수정했습니다.  
:::

:::caution 1.1.1 이하 버전 사용 시
1.1.1 이하 버전으로는 함수를 배포하거나 삭제할 수 없습니다. `backend update`로 업데이트해 주세요.  
배포·삭제에 사용할 뒤끝 콘솔 계정에 2단계 인증을 설정해야 합니다. [[콘솔 로그인]](/sdk-docs/function/cli/login)  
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

이미 설치한 경우 `backend update`로 업데이트할 수 있습니다. 프로젝트의 뒤끝펑션 SDK DLL은 `backend update --project <프로젝트 폴더> --yes`로 업데이트합니다. [[업데이트]](/sdk-docs/function/upgrade)  

## Versions
뒤끝펑션 SDK는 뒤끝베이스 5.18.17을 베이스로 하고 있습니다.  

## 1.2.0 Update
**[Update]**
- 뒤끝 콘솔 계정 로그인 명령 `backend login`, `backend logout`을 추가했습니다. [[콘솔 로그인]](/sdk-docs/function/cli/login)
  - 브라우저를 열 수 없는 환경에서는 `backend login --no-browser`로 다른 기기의 브라우저에서 로그인할 수 있습니다.
  - `backend login --status`로 로그인 상태를 확인할 수 있습니다.
- `backend deploy`, `backend delete`는 뒤끝 콘솔에 로그인한 상태에서 2단계 인증 코드를 입력해야 실행됩니다. [[배포]](/sdk-docs/function/cli/deploy) / [[삭제]](/sdk-docs/function/cli/delete)
  - 프로젝트를 소유한 계정 또는 소유 계정에 속한 일반 관리자 계정으로 로그인해야 합니다.
  - 빌드 서버 등 자동화 환경에서는 `BACKEND_CONSOLE_TOKEN`(일반 관리자 계정의 CLI 액세스 키)과 `BACKEND_CONSOLE_OTP`(2단계 인증 코드) 환경 변수로 배포할 수 있습니다. [[자동화 환경에서 배포하기]](/sdk-docs/function/cli/login#자동화-환경에서-배포하기)
- `backend deploy`는 업로드 진행률과 서버 처리 대기 시간을, `backend delete`는 서버 처리 대기 시간을 표시합니다. 터미널에서 실행할 때만 표시되며, 빌드 서버 로그에는 출력되지 않습니다.
- 서버 응답 시간이 초과되면 `REMOTE_TIMEOUT` 오류를 반환하고, 뒤끝 콘솔에서 반영 여부를 확인하도록 안내합니다.
- 보안 검사에서 배포 패키지가 거부되면 `FUNCTION_PACKAGE_REJECTED` 오류를 반환합니다.
- 콘솔 로그인, 2단계 인증 관련 오류 코드를 추가했습니다. [[배포 오류 코드]](/sdk-docs/function/cli/deploy#배포에-실패한-경우)
- 인증키, 시그니처 키, 비밀번호, 2단계 인증 코드를 입력할 때 입력한 문자 대신 `*`를 표시합니다.
- `deploy`, `delete`, `status`, `invoke`, `migrate` 명령의 도움말(`--help`)을 보강했습니다.

**[Fix]**
- [뒤끝 데이터베이스] 테이블 생성 시 컬럼 기본값(`DefaultValue`)의 백슬래시(`\`)가 정상적으로 처리되지 않던 현상을 수정했습니다. [[뒤끝 데이터베이스 사용]](/sdk-docs/function/backnd-features/database)
