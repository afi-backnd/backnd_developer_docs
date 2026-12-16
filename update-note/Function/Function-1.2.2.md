---
title: Function-1.2.2
date: 2026-12-14T10:00
slug: Function-1-2-2
---

:::info 업데이트 요약
[게임 유저] 함수 안에서 `Backend.BMember.WithdrawAccount`(회원 탈퇴)를 호출하면 탈퇴가 처리되지 않고 상태 코드 400을 반환하던 문제를 수정했습니다.  
[데이터베이스] 함수 실행이 겹치면 `OfCurrentUser()`가 함수를 호출한 사용자를 잘못 판단할 수 있던 문제를 수정했습니다.  
[빌드] 프로젝트의 뒤끝펑션 SDK DLL이 개발 도구에 포함된 SDK보다 이전 버전이면 빌드, 디버그, 배포 전에 업데이트할지 묻습니다.  
:::

:::caution 프로젝트 SDK 업데이트 필요
이 수정은 프로젝트의 뒤끝펑션 SDK DLL에 포함되어 있습니다. 개발 도구를 업데이트한 뒤 프로젝트 SDK도 업데이트하고 함수를 다시 배포해 주세요. [[업데이트]](/sdk-docs/function/upgrade)  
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

## 1.2.2 Update
**[Fix]**
- 함수 안에서 `Backend.BMember.WithdrawAccount`를 호출하면 회원 탈퇴가 처리되지 않고 상태 코드 400(`UndefinedParameterException`)을 반환하던 문제를 수정했습니다.
  - 멀티 캐릭터 프로젝트에서는 캐릭터를 선택한 상태의 토큰으로 호출해도 계정과 모든 캐릭터가 탈퇴됩니다.
- 함수 실행이 겹치면 뒤끝 데이터베이스의 `OfCurrentUser()`가 함수를 호출한 사용자를 잘못 판단할 수 있던 문제를 수정했습니다. [[뒤끝 데이터베이스 사용]](/sdk-docs/function/backnd-features/database)

**[Update]**
- 프로젝트의 뒤끝펑션 SDK DLL이 개발 도구에 포함된 SDK보다 이전 버전이면 `backend build`, `backend debug`, `backend deploy`가 빌드하기 전에 프로젝트 SDK를 업데이트할지 묻습니다. [[업데이트]](/sdk-docs/function/upgrade#빌드할-때-업데이트하기)
  - `--yes`나 `--non-interactive`로 실행하거나 IDE에서 디버깅을 시작하면 묻지 않고 경고만 표시한 뒤 기존 DLL로 진행합니다.
