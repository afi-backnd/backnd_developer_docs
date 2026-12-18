---
sidebar_label: "초대 요청 수신 이벤트"
description: "OnMatchMakingRoomSomeoneInvited"
---

# OnMatchMakingRoomSomeoneInvited

public MatchMakingInvitedRoomEventHandler **OnMatchMakingRoomSomeoneInvited**;

## 전달인자

| Value | Type                            | Description |
| :---- | :------------------------------ | :---------- |
| args  | MatchMakingInvitedRoomEventArgs | 초대 정보   |

## MatchMakingInvitedRoomEventArgs

| Value          | Type                                            | Description                                |
| :------------- | :---------------------------------------------- | :----------------------------------------- |
| ErrInfo        | ErrorCode                                       | 에러 정보                                  |
| Reason         | string                                          | 에러에 대한 설명                           |
| RoomId         | SessionId                                       | 초대받은 대기방의 ID       |
| RoomToken      | string                                          | 초대 토큰. 초대를 수락하거나 거절할 때 RoomId와 함께 넣습니다. |
| InviteUserInfo | [MatchMakingUserInfo](/sdk-docs/backend/match/argument#matchmakinguserinfo) | 초대한 유저 정보                           |

## 설명

다른 유저가 나를 대기방으로 초대했을 때 호출되는 이벤트입니다.  

- 받은 RoomId와 RoomToken으로 [AcceptInvitation](/sdk-docs/backend/match/server/invite-user-match-room/accept-invitation)을 호출하면 초대를 수락하고, [DeclineInvitation](/sdk-docs/backend/match/server/invite-user-match-room/decline-invitation)을 호출하면 거절합니다.  
- 초대는 10분 동안 유효합니다. 10분이 지난 뒤에는 수락할 수 없습니다.  
- 아직 수락하지 않은 초대가 있는 대기방에서 다시 초대를 받으면 이전과 같은 RoomToken이 전달되고, 유효 시간이 그때부터 다시 10분으로 늘어납니다.  

> 이벤트를 받으려면 [메시지 송수신 함수](/sdk-docs/backend/match/pingpong)를 주기적으로 호출해야 합니다.  

## Example

```csharp
Backend.Match.OnMatchMakingRoomSomeoneInvited = (MatchMakingInvitedRoomEventArgs args) =>
{
    Debug.Log(args.InviteUserInfo.m_nickName + "님이 대기방에 초대했습니다.");

    Backend.Match.AcceptInvitation(args.RoomId, args.RoomToken);
};
```

## ArgumentCase

**다른 유저에게 초대를 받은 경우**  
ErrInfo : ErrorCode.Success  
RoomId : 대기방 ID  
RoomToken : 초대 토큰  
InviteUserInfo : 초대한 유저 정보(세션 ID와 닉네임)
