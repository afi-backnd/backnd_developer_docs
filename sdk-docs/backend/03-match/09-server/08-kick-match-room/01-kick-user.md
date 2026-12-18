---
sidebar_label: "유저 강퇴 요청"
description: "KickUser"
---

# KickUser

public void **KickUser**(string **nickName**);

## 파라미터

| Value    | Type   | Description          |
| :------- | :----- | :------------------- |
| nickName | string | 강퇴할 유저의 닉네임 |

## 설명

대기방에서 유저를 강퇴합니다.  

- 방장만 호출할 수 있습니다.  
- 강퇴 요청 결과는 호출한 유저에게 [OnMatchMakingRoomKick](/sdk-docs/backend/match/server/kick-match-room/kick-user-event) 이벤트로 전달됩니다.  
- 강퇴에 성공하면 강퇴된 유저를 포함한 대기방의 모든 유저에게 [OnMatchMakingRoomLeave](/sdk-docs/backend/match/server/leave-match-room/leave-room-event) 이벤트가 `Match_Making_KickedByOwner`로 호출됩니다.  

## Example

```csharp
Backend.Match.KickUser("강퇴할 유저의 닉네임");
```

## Exception case

**nickName이 null인 경우**  
예외 타입: ArgumentNullException

**nickName이 UTF-8로 1024바이트를 넘는 경우**  
예외 타입: ArgumentException  
예외 메시지: The nickName can't exceed 1024 bytes in UTF-8.  

**매칭 서버 접속에 성공하기 전이나 연결이 끊긴 뒤 호출한 경우**  
예외 타입: Exception  
예외 메시지: Not connected  
