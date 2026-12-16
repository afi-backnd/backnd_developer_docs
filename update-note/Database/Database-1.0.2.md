---
title: Database-1.0.2
date: 2026-12-16T10:00
slug: database-1-0-2
---

:::info 업데이트 요약
로그아웃한 뒤 다른 계정으로 로그인해도 이전 계정의 정보로 요청을 보내던 문제를 수정했습니다.
:::

:::caution 로그인 상태 확인 안내
`Initialize()`를 마친 `Client`로 로그아웃한 상태에서 요청하거나, 요청을 호출한 뒤 전송되기 전에 다른 계정으로 로그인하면 요청을 보내지 않고 `DatabaseException`이 발생합니다.  
로그아웃한 뒤에도 요청을 호출하는 코드가 있다면 로그인 상태를 확인한 뒤 호출하도록 수정해 주세요.
:::

<!--truncate-->

## 설치 및 업데이트
Unity 편집기에서 **Window → Package Manager**를 열고, 드롭다운 메뉴에서 **My Registries**를 선택합니다. 목록에서 **BACKND Database**를 선택한 뒤 **Update** 버튼(설치하지 않았다면 **Install** 버튼)을 클릭합니다.  
처음 설치한다면 [시작하기](/sdk-docs/database/intro)의 Registry 설정부터 진행해 주세요.  
`com.backnd.database` 1.0.2를 설치하면 `com.backnd.tools` 0.0.6이 함께 설치됩니다.

## 1.0.2 Update
**[Fix]**
- `Initialize()`를 호출한 뒤 토큰이 갱신되거나 다른 계정으로 로그인해도 같은 `Client`가 `Initialize()` 때의 로그인 정보로 요청을 보내던 문제를 수정했습니다. 이제 요청마다 현재 로그인한 계정의 정보를 사용합니다.

**[Updates]**
- `Initialize()`를 마친 `Client`로 로그아웃한 상태에서 요청하면 요청을 보내지 않고 `DatabaseException`이 발생합니다.
- 요청을 호출한 뒤 전송되기 전에 다른 계정으로 로그인하면 그 요청은 보내지 않고 `DatabaseException`이 발생합니다. 토큰이 갱신되어도 같은 계정임을 확인할 수 있으면 요청을 계속 처리합니다.
