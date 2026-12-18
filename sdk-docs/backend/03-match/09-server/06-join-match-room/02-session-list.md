---
sidebar_label: "대기방 유저 목록 이벤트"
description: "OnMatchMakingRoomUserList"
---

# OnMatchMakingRoomUserList

public MatchMakingUserListInRoomEventHandler **OnMatchMakingRoomUserList**;

## 전달인자

| Value | Type                                    | Description                     |
| :---- | :-------------------------------------- | :------------------------------ |
| args  | MatchMakingGamerInfoListInRoomEventArgs | 대기방에 있는 유저들의 정보 |

## MatchMakingGamerInfoListInRoomEventArgs

| Value     | Type                                                   | Description                                                   |
| :-------- | :----------------------------------------------------- | :------------------------------------------------------------ |
| ErrInfo   | ErrorCode                                              | 에러 정보                                                     |
| Reason    | string                                                 | 에러에 대한 설명                                              |
| UserInfos | List&lt;[MatchMakingUserInfo](/sdk-docs/backend/match/argument#matchmakinguserinfo)&gt; | 대기방에 있는 유저 목록(입장한 나도 포함) |

## 설명

초대를 수락해 대기방에 입장했을 때 호출되는 이벤트입니다.  

- **대기방에 입장한 유저에게만 호출됩니다.**  
- 대기방을 생성했을 때는 호출되지 않습니다.  

> 이벤트를 받으려면 [메시지 송수신 함수](/sdk-docs/backend/match/pingpong)를 주기적으로 호출해야 합니다.  

## Example

```csharp
Backend.Match.OnMatchMakingRoomUserList = (MatchMakingGamerInfoListInRoomEventArgs args) =>
{
    foreach (MatchMakingUserInfo userInfo in args.UserInfos)
    {
        Debug.Log("대기방 유저 : " + userInfo.m_nickName);
    }
};
```

## ArgumentCase

**초대받은 대기방에 입장한 경우**  
ErrInfo : ErrorCode.Success  
UserInfos : 대기방에 있는 모든 유저의 정보
