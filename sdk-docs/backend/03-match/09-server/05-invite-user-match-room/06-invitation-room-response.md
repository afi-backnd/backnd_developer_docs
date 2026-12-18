---
sidebar_label: "초대 수락/거절 이벤트"
description: "OnMatchMakingRoomInviteResponse"
---

# OnMatchMakingRoomInviteResponse

public MatchMakingResponseInviteEventHandler **OnMatchMakingRoomInviteResponse**;

## 전달인자

| Value | Type                            | Description         |
| :---- | :------------------------------ | :------------------ |
| args  | MatchMakingInteractionEventArgs | 초대 수락/거절 결과 |

## MatchMakingInteractionEventArgs

| Value   | Type      | Description      |
| :------ | :-------- | :--------------- |
| ErrInfo | ErrorCode | 에러 정보        |
| Reason  | string    | 에러에 대한 설명 |

## 설명

다른 유저가 보낸 초대를 수락하거나 거절했을 때 호출되는 이벤트입니다.  

- 초대를 수락하거나 거절한 유저에게만 호출됩니다. 초대한 유저에게는 호출되지 않습니다.  
- 초대를 수락해 대기방에 입장하면 이 이벤트 다음에 [OnMatchMakingRoomUserList](/sdk-docs/backend/match/server/join-match-room/session-list)와 [OnMatchMakingRoomJoin](/sdk-docs/backend/match/server/join-match-room/join-room-event) 이벤트가 호출됩니다.  

> 이벤트를 받으려면 [메시지 송수신 함수](/sdk-docs/backend/match/pingpong)를 주기적으로 호출해야 합니다.  

## Example

```csharp
Backend.Match.OnMatchMakingRoomInviteResponse = (MatchMakingInteractionEventArgs args) =>
{
    if (args.ErrInfo != ErrorCode.Success)
    {
        Debug.Log("초대 수락/거절 실패 : " + args.Reason);
    }
};
```

## ArgumentCase

**초대 수락이나 거절에 성공한 경우**  
ErrInfo : ErrorCode.Success

**초대받은 대기방이 삭제된 뒤 수락하거나 거절한 경우**  
ErrInfo : ErrorCode.Match_Making_InvalidRoom  
Reason : '{roomId}' is invalid room

**초대를 받은 지 10분이 지났거나 RoomToken이 맞지 않는 상태에서 수락한 경우**  
이미 수락한 초대를 다시 수락한 경우도 포함합니다.  
ErrInfo : ErrorCode.Exception  
Reason : Invalid token.

**초대받은 대기방이 매칭을 진행하는 중에 수락한 경우**  
ErrInfo : ErrorCode.Exception  
Reason : Invalid token.

**이미 다른 대기방에 들어가 있는 상태에서 수락한 경우**  
ErrInfo : ErrorCode.InvalidOperation  
Reason : You have already joined the room.
