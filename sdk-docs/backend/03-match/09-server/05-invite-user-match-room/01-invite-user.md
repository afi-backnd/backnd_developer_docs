---
sidebar_label: "유저 초대 요청"
description: "InviteUser"
---

# InviteUser

public void **InviteUser**(string **nickName**);

## 파라미터

| Value    | Type   | Description        |
| :------- | :----- | :----------------- |
| nickName | string | 초대할 유저의 닉네임 |

## 설명

내가 들어가 있는 대기방에 유저를 초대합니다.  

- 대기방에 들어가 있는 유저만 초대할 수 있습니다. 방장이 아닌 유저도 초대할 수 있습니다.  
- 초대할 유저는 매칭 서버에 접속해 있고, 다른 대기방에 들어가 있지 않아야 합니다.  
- 초대 요청 결과는 [OnMatchMakingRoomInvite](/sdk-docs/backend/match/server/invite-user-match-room/invite-room-event) 이벤트로 확인합니다.  
- 초대받은 유저에게는 [OnMatchMakingRoomSomeoneInvited](/sdk-docs/backend/match/server/invite-user-match-room/invited-room-event) 이벤트가 호출됩니다.  
- 초대는 10분 동안 유효합니다. 아직 수락하지 않은 유저를 다시 초대하면 그때부터 다시 10분 동안 유효합니다.  

## Example

```csharp
Backend.Match.InviteUser("초대할 유저의 닉네임");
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
