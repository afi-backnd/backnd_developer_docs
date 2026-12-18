---
sidebar_label: "대기방 생성 요청"
description: "CreateMatchRoom"
---

# CreateMatchRoom

public void **CreateMatchRoom**();

## 설명

대기방을 생성합니다.  

- 대기방을 생성한 유저는 생성과 동시에 대기방에 입장합니다.  
- 대기방을 생성한 유저가 [**방장**](/sdk-docs/backend/match/supervisor-and-superuser)이 됩니다.  
- 이미 대기방에 들어가 있으면 생성할 수 없습니다.  
- 생성 결과는 [OnMatchMakingRoomCreate](/sdk-docs/backend/match/server/create-match-room/create-room-event) 이벤트로 확인합니다.  

## Example

```csharp
Backend.Match.CreateMatchRoom();
```

## Exception case

**매칭 서버 접속에 성공하기 전이나 연결이 끊긴 뒤 호출한 경우**  
예외 타입: Exception  
예외 메시지: Not connected  
