---
title: Function-1.1.1
date: 2026-11-03T10:00
slug: Function-1-1-1
---

:::info 업데이트 요약
[개발 도구] 개발 도구를 명령줄 도구 `backend`로 통합했습니다. 설치, 프로젝트 생성, 로컬 실행, 배포, 업데이트를 `backend`로 진행합니다.  
펑션 함수들이 뒤끝베이스 5.18.17 버전을 기반으로 동작하도록 업데이트하였습니다.  
:::

:::caution 1.0.2 이하 버전 사용 시
1.1.1부터는 설치 프로그램(Setup.exe, pkg), Visual Studio 프로젝트 템플릿(VSIX), Visual Studio Code 확장 대신 `backend`를 사용합니다.  
Windows에서는 기존 개발 도구를 제거한 뒤 설치해 주세요. 기존 프로젝트는 `backend migrate`로 변환할 수 있습니다. [[기존 버전에서 옮기기]](/sdk-docs/function/migrate-from-old-version)  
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

이미 설치한 경우 `backend update`로 업데이트할 수 있습니다. [[Windows 설치]](/sdk-docs/function/work-in-windows/install) / [[Mac 설치]](/sdk-docs/function/work-in-ios/install)  

## Versions
뒤끝펑션 SDK는 뒤끝베이스 5.18.17을 베이스로 하고 있습니다.  

## 1.1.1 Update
**[Update]**
- 설치 프로그램, Visual Studio 프로젝트 템플릿, Visual Studio Code 확장을 명령줄 도구 `backend`로 대체했습니다. [[Backend CLI]](/sdk-docs/function/cli/backend-cli)
  - Windows(x64)와 Apple Silicon Mac(arm64)을 지원합니다. Intel 프로세서를 사용하는 Mac은 지원하지 않습니다.
  - 관리자 권한 없이 사용자 폴더에 설치됩니다.
- `backend update`로 개발 도구를, `backend update --project <프로젝트 폴더> --yes`로 프로젝트의 뒤끝펑션 SDK DLL을 업데이트할 수 있습니다. [[업데이트]](/sdk-docs/function/upgrade)
  - 내려받은 파일의 서명과 게시자를 확인한 뒤 설치합니다.
  - 프로젝트의 DLL은 교체 전에 프로젝트 안에 백업됩니다.
- `backend new`로 Visual Studio(`--vs`, Windows 전용) 또는 Visual Studio Code(`--vscode`) 프로젝트를 생성할 수 있습니다. [[Visual Studio]](/sdk-docs/function/work-in-windows/visual-studio/create) / [[Visual Studio Code (Windows)]](/sdk-docs/function/work-in-windows/visual-studio-code/create) / [[Visual Studio Code (Mac)]](/sdk-docs/function/work-in-ios/visual-studio-code/create)
  - 기본 템플릿은 뒤끝펑션 SDK를 초기화(`Backend.Initialize`)하는 코드로 생성됩니다. 빈 함수로 시작하려면 `--template empty`를 사용합니다. [[뒤끝펑션 템플릿]](/sdk-docs/function/template)
- `backend migrate`로 1.0.2 이하 버전에서 만든 프로젝트를 새 형식으로 변환할 수 있습니다. 함수 코드는 변경되지 않습니다.
- `backend config`로 뒤끝펑션 인증키, 클라이언트 앱 ID, 시그니처 키, 패키지 이름, 테스트 계정을 등록할 수 있습니다. [[인증 정보 등록]](/sdk-docs/function/cli/setting)
  - 프로필을 여러 개 등록하고 `backend config use <프로필>`로 프로젝트마다 사용할 프로필을 지정할 수 있습니다.
- `backend debug`로 PC에서 함수를 실행할 수 있습니다. `--user` 옵션을 사용하면 등록한 테스트 계정으로 로그인한 상태에서 실행합니다. [[로컬 실행]](/sdk-docs/function/cli/debug)
- Visual Studio, Visual Studio Code에서 F5로 중단점 디버깅을 할 수 있습니다.
- `backend deploy`, `backend delete`, `backend list`, `backend status`, `backend invoke`로 서버의 함수를 배포·삭제·조회·호출할 수 있습니다. [[Backend CLI]](/sdk-docs/function/cli/backend-cli)
- 펑션 함수들이 뒤끝베이스 5.18.17 버전을 기반으로 동작하도록 업데이트하였습니다. [[뒤끝 기능 호출]](/sdk-docs/function/backnd-features/call-features)
- 영수증 검증 함수 `ValidateReceipt`(Unity IAP 5.x, 원스토어)를 사용할 수 있습니다. 뒤끝펑션에서는 스토어 타입을 직접 지정합니다. [[영수증 검증]](/sdk-docs/function/backnd-features/receipt-check/validate-receipt)
- 함수에서 뒤끝 데이터베이스를 사용할 수 있습니다. [[뒤끝 데이터베이스 사용]](/sdk-docs/function/backnd-features/database)
