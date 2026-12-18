---
sidebar_label: "유저 입장 이벤트"
description: "OnMatchMakingRoomJoin"
---

# OnMatchMakingRoomJoin

public MatchMakingJoinUserInRoomEventHandler **OnMatchMakingRoomJoin**;

## 전달인자

| Value | Type                                | Description               |
| :---- | :---------------------------------- | :------------------------ |
| args  | MatchMakingGamerInfoInRoomEventArgs | 대기방에 입장한 유저 정보 |

## MatchMakingGamerInfoInRoomEventArgs

| Value    | Type                                            | Description               |
| :------- | :---------------------------------------------- | :------------------------ |
| ErrInfo  | ErrorCode                                       | 에러 정보                 |
| Reason   | string                                          | 에러에 대한 설명          |
| UserInfo | [MatchMakingUserInfo](/sdk-docs/backend/match/argument#matchmakinguserinfo) | 대기방에 입장한 유저 정보 |

## 설명

대기방에 유저가 입장했을 때 호출되는 이벤트입니다.  

- 유저가 입장할 때마다 대기방에 있는 모든 유저에게 호출됩니다.  
- 입장한 유저에게도 호출됩니다.  
- **대기방을 생성했을 때는 호출되지 않습니다.**  

> 이벤트를 받으려면 [메시지 송수신 함수](/sdk-docs/backend/match/pingpong)를 주기적으로 호출해야 합니다.  

## Example

```csharp
Backend.Match.OnMatchMakingRoomJoin = (MatchMakingGamerInfoInRoomEventArgs args) =>
{
    Debug.Log(args.UserInfo.m_nickName + "님이 대기방에 입장했습니다.");
};
```

## ArgumentCase

**대기방에 유저가 입장한 경우**  
ErrInfo : ErrorCode.Success  
UserInfo : 대기방에 입장한 유저 정보
