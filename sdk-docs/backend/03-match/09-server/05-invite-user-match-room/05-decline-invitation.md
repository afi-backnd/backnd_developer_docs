---
sidebar_label: "초대 거절 요청"
description: "DeclineInvitation"
---

# DeclineInvitation

public void **DeclineInvitation**(SessionId **roomId**, string **roomToken**);

## 파라미터

| Value     | Type      | Description                                          |
| :-------- | :-------- | :--------------------------------------------------- |
| roomId    | SessionId | OnMatchMakingRoomSomeoneInvited 이벤트로 받은 RoomId    |
| roomToken | string    | OnMatchMakingRoomSomeoneInvited 이벤트로 받은 RoomToken |

## 설명

다른 유저가 보낸 초대를 거절합니다.  

- 거절 결과는 [OnMatchMakingRoomInviteResponse](/sdk-docs/backend/match/server/invite-user-match-room/invitation-room-response) 이벤트로 확인합니다.  
- 초대를 거절해도 초대한 유저에게는 이벤트가 호출되지 않습니다.  

## Example

```csharp
Backend.Match.DeclineInvitation(roomId, roomToken);
```

## Exception case

**roomToken이 null인 경우**  
예외 타입: ArgumentNullException

**roomToken이 UTF-8로 1024바이트를 넘는 경우**  
예외 타입: ArgumentException  
예외 메시지: The roomToken can't exceed 1024 bytes in UTF-8.  

**매칭 서버 접속에 성공하기 전이나 연결이 끊긴 뒤 호출한 경우**  
예외 타입: Exception  
예외 메시지: Not connected  
