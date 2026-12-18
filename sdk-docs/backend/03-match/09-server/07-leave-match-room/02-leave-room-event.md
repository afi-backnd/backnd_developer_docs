---
sidebar_label: "대기방 퇴장 이벤트"
description: "OnMatchMakingRoomLeave"
---

# OnMatchMakingRoomLeave

public MatchMakingLeaveUserInRoomEventHandler **OnMatchMakingRoomLeave**;

## 전달인자

| Value | Type                                | Description           |
| :---- | :---------------------------------- | :-------------------- |
| args  | MatchMakingGamerInfoInRoomEventArgs | 대기방 퇴장 유저 정보 |

## MatchMakingGamerInfoInRoomEventArgs

| Value    | Type                                            | Description               |
| :------- | :---------------------------------------------- | :------------------------ |
| ErrInfo  | ErrorCode                                       | 에러 정보                 |
| Reason   | string                                          | 에러에 대한 설명          |
| UserInfo | [MatchMakingUserInfo](/sdk-docs/backend/match/argument#matchmakinguserinfo) | 대기방에서 퇴장한 유저 정보 |

## 설명

대기방에서 유저가 퇴장했을 때 대기방의 모든 유저에게 호출되는 이벤트입니다.  

- 다른 유저가 퇴장하거나 매칭 서버 접속을 종료하면 호출됩니다.  
- 내가 [LeaveMatchRoom](/sdk-docs/backend/match/server/leave-match-room/leave-room)으로 퇴장한 경우에도 호출됩니다.  
- 대기방에서 [강퇴](/sdk-docs/backend/match/server/kick-match-room/kick-user)된 경우에도 강퇴된 유저를 포함한 모든 유저에게 호출됩니다.  
- 매칭을 진행하는 중에 방장이 아닌 유저가 강퇴되거나 매칭 서버 접속을 종료하면, 남은 유저로 매칭이 계속 진행됩니다.  
- **방장이 퇴장해 대기방이 삭제되면 남아 있던 유저에게는 아래와 같이 호출됩니다.**
  - 방장의 퇴장 이벤트는 호출됩니다.  
  - 자기 자신의 퇴장 이벤트는 호출되지 않습니다. 대신 [OnMatchMakingRoomDestory](/sdk-docs/backend/match/server/leave-match-room/delete-room-event) 이벤트가 호출됩니다.  

> 이벤트를 받으려면 [메시지 송수신 함수](/sdk-docs/backend/match/pingpong)를 주기적으로 호출해야 합니다.  

## Example

```csharp
Backend.Match.OnMatchMakingRoomLeave = (MatchMakingGamerInfoInRoomEventArgs args) =>
{
    if (args.ErrInfo == ErrorCode.Match_Making_KickedByOwner)
    {
        Debug.Log(args.UserInfo.m_nickName + "님이 강퇴되었습니다.");
        return;
    }

    if (args.ErrInfo == ErrorCode.Success)
    {
        Debug.Log(args.UserInfo.m_nickName + "님이 퇴장했습니다.");
    }
};
```

## ArgumentCase

**나 혹은 다른 유저가 퇴장한 경우**  
ErrInfo : ErrorCode.Success  
UserInfo : 퇴장한 유저 정보

**나 혹은 다른 유저가 강퇴된 경우**  
ErrInfo : ErrorCode.Match_Making_KickedByOwner  
UserInfo : 강퇴된 유저 정보

**대기방에 들어가지 않은 상태에서 LeaveMatchRoom을 호출한 경우**  
ErrInfo : ErrorCode.InvalidOperation  
Reason : You are not joined room.  
UserInfo : null
