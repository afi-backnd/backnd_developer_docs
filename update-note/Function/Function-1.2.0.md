---
title: Function-1.2.0
date: 2026-12-01T10:00
slug: Function-1-2-0
---

:::info 업데이트 요약
`backend deploy`와 `backend delete`는 뒤끝 콘솔 계정으로 로그인(`backend login`)한 상태에서, 로그인한 계정의 2단계 인증 코드를 입력해야 실행됩니다.  
배포할 때 업로드 진행 상황과 서버 처리 대기 시간이 표시됩니다.  
함수에서 뒤끝 데이터베이스 테이블을 만들 때 컬럼 기본값의 백슬래시(`\`)를 일반 값과 같은 규칙으로 처리하도록 수정했습니다.  
:::

:::caution 1.1.1 이하 버전을 사용하고 있다면
1.1.1 이하 버전으로는 함수를 배포하거나 삭제할 수 없습니다. `backend update`로 1.2.0으로 업데이트해 주세요.  
배포·삭제에 사용할 뒤끝 콘솔 계정에 2단계 인증을 먼저 설정해 주세요. 빌드 서버에서 배포한다면 일반 관리자 계정의 CLI 액세스 키가 필요합니다. 자세한 내용은 [콘솔 로그인](/sdk-docs/function/cli/login) 문서를 참고해 주세요.  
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

이미 설치했다면 `backend update`로 업데이트합니다. 프로젝트의 뒤끝펑션 SDK DLL은 `backend update --project <프로젝트 폴더> --yes`로 업데이트합니다. 자세한 방법은 [업데이트](/sdk-docs/function/upgrade) 문서를 참고해 주세요.  

## Versions
뒤끝펑션 SDK는 뒤끝베이스 5.18.17을 베이스로 하고 있습니다.  

## 1.2.0 Update
**[콘솔 로그인]**
- `backend login`으로 뒤끝 콘솔 계정에 로그인하고, `backend logout`으로 로그아웃합니다. 로그인 정보는 Windows에서는 현재 사용자만 복호화할 수 있는 형태로, Mac에서는 키체인에 저장되며 배포할 때 필요하면 자동으로 갱신됩니다. [콘솔 로그인](/sdk-docs/function/cli/login)
- 브라우저를 열 수 없는 환경에서는 `backend login --no-browser`로 다른 기기의 브라우저에서 로그인한 뒤 표시된 코드를 입력합니다.
- `backend login --status`로 저장된 로그인 상태를 확인합니다.

**[배포와 삭제]**
- `backend deploy`와 `backend delete`는 콘솔에 로그인한 상태에서만 실행됩니다. 로그인한 계정은 배포할 프로젝트의 소유 계정이거나, 그 소유 계정에 속한 일반 관리자 계정이어야 합니다. [배포](/sdk-docs/function/cli/deploy) / [삭제](/sdk-docs/function/cli/delete)
- 배포·삭제할 때마다 로그인한 계정의 인증 앱(OTP 앱)에 표시된 6자리 코드를 입력합니다. 입력한 숫자 대신 `*`가 표시됩니다.
- 빌드 서버에서는 일반 관리자 계정의 CLI 액세스 키를 `BACKEND_CONSOLE_TOKEN`에, 인증 앱의 현재 코드를 `BACKEND_CONSOLE_OTP`에 넣어 배포합니다. [자동화 환경에서 배포하기](/sdk-docs/function/cli/login#자동화-환경에서-배포하기)
- 확인 질문 위에 사용할 콘솔 로그인과 2단계 인증 코드를 받는 방법을 함께 안내합니다.
- 배포할 때 ZIP을 보낸 양을 막대로, 서버가 처리하는 동안 기다린 시간을 초 단위로 표시합니다. 삭제할 때도 서버 처리 대기 시간을 표시합니다. 터미널에서 실행할 때만 표시됩니다.
- 서버 응답 시간이 초과되면 `REMOTE_TIMEOUT`으로 끝나고, 서버에서는 반영되었을 수 있으므로 다시 실행하기 전에 뒤끝 콘솔에서 확인하라고 안내합니다.
- 서버의 보안 검사가 배포 패키지를 거부하면 `FUNCTION_PACKAGE_REJECTED`로 끝납니다.
- 콘솔 로그인과 2단계 인증 오류 코드를 추가했습니다. [배포에 실패한 경우](/sdk-docs/function/cli/deploy#배포에-실패한-경우)

**[인증 정보]**
- `backend config`에서 인증키, 시그니처 키, 테스트 계정 비밀번호를 입력할 때 입력한 글자 대신 `*`를 표시합니다. [인증 정보 등록](/sdk-docs/function/cli/setting)
- `deploy`, `delete`, `status`, `invoke`, `migrate` 명령의 도움말(`--help`)을 보강했습니다.

**[뒤끝펑션 SDK]**
- 뒤끝 데이터베이스 테이블을 만들 때 컬럼 기본값(`DefaultValue`)의 백슬래시(`\`)를 일반 값과 같은 규칙으로 처리하도록 수정했습니다. [뒤끝 데이터베이스 사용](/sdk-docs/function/backnd-features/database)

**[개발자 문서]**
- [콘솔 로그인](/sdk-docs/function/cli/login) 문서를 추가하고, 배포·삭제 문서와 튜토리얼에 로그인과 2단계 인증 단계를 추가했습니다.
- [뒤끝 데이터베이스 사용](/sdk-docs/function/backnd-features/database) 문서에 실행 환경에 따른 권한(사용자 모드·슈퍼 모드) 안내를 추가했습니다.
