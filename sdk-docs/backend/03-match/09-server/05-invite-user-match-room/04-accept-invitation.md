---
sidebar_label: "초대 수락 요청"
description: "AcceptInvitation"
---

# AcceptInvitation

public void **AcceptInvitation**(SessionId **roomId**, string **roomToken**);

## 파라미터

| Value     | Type      | Description                                          |
| :-------- | :-------- | :--------------------------------------------------- |
| roomId    | SessionId | OnMatchMakingRoomSomeoneInvited 이벤트로 받은 RoomId    |
| roomToken | string    | OnMatchMakingRoomSomeoneInvited 이벤트로 받은 RoomToken |

## 설명

다른 유저가 보낸 초대를 수락합니다.  
수락하면 바로 대기방에 입장합니다.  

- 수락 결과는 [OnMatchMakingRoomInviteResponse](/sdk-docs/backend/match/server/invite-user-match-room/invitation-room-response) 이벤트로 확인합니다.  
- 입장에 성공하면 나에게 [OnMatchMakingRoomUserList](/sdk-docs/backend/match/server/join-match-room/session-list) 이벤트가 호출되고, 나를 포함한 대기방의 모든 유저에게 [OnMatchMakingRoomJoin](/sdk-docs/backend/match/server/join-match-room/join-room-event) 이벤트가 호출됩니다.  
- 이미 다른 대기방에 들어가 있으면 수락할 수 없습니다.  
- 초대를 받은 지 10분이 지났거나, 초대받은 대기방이 매칭을 진행하고 있거나 삭제되었으면 수락할 수 없습니다.  

## Example

```csharp
Backend.Match.AcceptInvitation(roomId, roomToken);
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
