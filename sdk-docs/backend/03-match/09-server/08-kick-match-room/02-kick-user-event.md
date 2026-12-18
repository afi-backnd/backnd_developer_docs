---
sidebar_label: "유저 강퇴 이벤트"
description: "OnMatchMakingRoomKick"
---

# OnMatchMakingRoomKick

public MatchMakingKickUserEventHandler **OnMatchMakingRoomKick**;

## 전달인자

| Value | Type                            | Description           |
| :---- | :------------------------------ | :-------------------- |
| args  | MatchMakingInteractionEventArgs | 강퇴 성공/실패 여부 |

## MatchMakingInteractionEventArgs

| Value   | Type      | Description      |
| :------ | :-------- | :--------------- |
| ErrInfo | ErrorCode | 에러 정보        |
| Reason  | string    | 에러에 대한 설명 |

## 설명

[KickUser](/sdk-docs/backend/match/server/kick-match-room/kick-user)를 호출한 유저에게만 호출되는 이벤트입니다.  

- 강퇴된 유저의 정보는 대기방의 모든 유저에게 [OnMatchMakingRoomLeave](/sdk-docs/backend/match/server/leave-match-room/leave-room-event) 이벤트로 전달됩니다.  

> 이벤트를 받으려면 [메시지 송수신 함수](/sdk-docs/backend/match/pingpong)를 주기적으로 호출해야 합니다.  

## Example

```csharp
Backend.Match.OnMatchMakingRoomKick = (MatchMakingInteractionEventArgs args) =>
{
    if (args.ErrInfo != ErrorCode.Success)
    {
        Debug.Log("강퇴 실패 : " + args.Reason);
    }
};
```

## ArgumentCase

**강퇴에 성공한 경우**  
ErrInfo : ErrorCode.Success

**대기방에 들어가지 않은 상태에서 강퇴를 시도한 경우**  
ErrInfo : ErrorCode.Match_Making_NotJoinedRoom  
Reason : You are not joined room.

**방장이 아닌 유저가 강퇴를 시도한 경우**  
ErrInfo : ErrorCode.InvalidOperation  
Reason : You are not owner of room.

**매칭 서버에 접속해 있지 않거나 없는 닉네임의 유저를 강퇴한 경우**  
ErrInfo : ErrorCode.Match_Making_NotFoundGamer  
Reason : Not found '{nickName}' gamer.

**자기 자신을 강퇴한 경우**  
ErrInfo : ErrorCode.Match_Making_NotFoundGamer  
Reason : Invalid '{nickName}' gamer.

**대기방에 없는 유저를 강퇴한 경우**  
ErrInfo : ErrorCode.Match_Making_NotFoundGamer  
Reason : '{nickName}' gamer is not in the room.
