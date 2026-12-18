---
sidebar_label: "초대 요청 송신 이벤트"
description: "OnMatchMakingRoomInvite"
---

# OnMatchMakingRoomInvite

public MatchMakingInviteUserEventHandler **OnMatchMakingRoomInvite**;

## 전달인자

| Value | Type                            | Description                |
| :---- | :------------------------------ | :------------------------- |
| args  | MatchMakingInteractionEventArgs | 유저 초대 성공/실패 여부 |

## MatchMakingInteractionEventArgs

| Value   | Type      | Description      |
| :------ | :-------- | :--------------- |
| ErrInfo | ErrorCode | 에러 정보        |
| Reason  | string    | 에러에 대한 설명 |

## 설명

[InviteUser](/sdk-docs/backend/match/server/invite-user-match-room/invite-user)를 호출한 유저에게 호출되는 이벤트입니다.  

- **초대 요청을 보내는 데 성공했는지**를 확인할 수 있습니다.  
- 초대받은 유저가 수락하거나 거절했는지는 이 이벤트로 알 수 없습니다. 초대받은 유저가 수락하면 대기방의 모든 유저에게 [OnMatchMakingRoomJoin](/sdk-docs/backend/match/server/join-match-room/join-room-event) 이벤트가 호출됩니다. 거절했을 때는 초대한 유저에게 아무 이벤트도 호출되지 않습니다.  

> 이벤트를 받으려면 [메시지 송수신 함수](/sdk-docs/backend/match/pingpong)를 주기적으로 호출해야 합니다.  

## Example

```csharp
Backend.Match.OnMatchMakingRoomInvite = (MatchMakingInteractionEventArgs args) =>
{
    if (args.ErrInfo != ErrorCode.Success)
    {
        Debug.Log("초대 실패 : " + args.Reason);
    }
};
```

## ArgumentCase

**초대 요청을 보내는 데 성공한 경우**  
ErrInfo : ErrorCode.Success

**대기방에 들어가지 않은 상태에서 초대한 경우**  
ErrInfo : ErrorCode.Match_Making_NotJoinedRoom  
Reason : You are not joined room.

**초대할 유저가 매칭 서버에 접속해 있지 않거나 없는 닉네임인 경우**  
ErrInfo : ErrorCode.Match_Making_NotFoundGamer  
Reason : Not found '{nickName}' gamer.

**자기 자신을 초대한 경우**  
ErrInfo : ErrorCode.Match_Making_NotFoundGamer  
Reason : Invalid '{nickName}' gamer.

**이미 같은 대기방이나 다른 대기방에 들어가 있는 유저를 초대한 경우**  
ErrInfo : ErrorCode.Match_Making_AlreadyJoinedRoom  
Reason : '{nickName}' Gamer already joined the another room.

**대기방에서 수락을 기다리는 초대가 64개인 상태에서 다른 유저를 초대한 경우**  
ErrInfo : ErrorCode.InvalidOperation  
Reason : Too many pending invitations.
