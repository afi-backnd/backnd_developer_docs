---
sidebar_label: "대기방 생성 이벤트"
description: "OnMatchMakingRoomCreate"
---

# OnMatchMakingRoomCreate

public MatchMakingCreateRoomEventHandler **OnMatchMakingRoomCreate**;

## 전달인자

| Value | Type                            | Description            |
| :---- | :------------------------------ | :--------------------- |
| args  | MatchMakingInteractionEventArgs | 대기방 생성 성공/실패 정보 |

## MatchMakingInteractionEventArgs

| Value   | Type      | Description      |
| :------ | :-------- | :--------------- |
| ErrInfo | ErrorCode | 에러 정보        |
| Reason  | string    | 에러에 대한 설명 |

## 설명

대기방 생성을 요청한 유저에게 호출되는 이벤트입니다.  
대기방을 생성했을 때는 [OnMatchMakingRoomJoin](/sdk-docs/backend/match/server/join-match-room/join-room-event) 이벤트가 호출되지 않습니다.  

> 이벤트를 받으려면 [메시지 송수신 함수](/sdk-docs/backend/match/pingpong)를 주기적으로 호출해야 합니다.  

## Example

```csharp
Backend.Match.OnMatchMakingRoomCreate = (MatchMakingInteractionEventArgs args) =>
{
    if (args.ErrInfo != ErrorCode.Success)
    {
        Debug.Log("대기방 생성 실패 : " + args.Reason);
        return;
    }

    Debug.Log("대기방을 생성했습니다.");
};
```

## ArgumentCase

**대기방 생성에 성공한 경우**  
ErrInfo : ErrorCode.Success

**이미 대기방에 들어가 있는 경우**  
ErrInfo : ErrorCode.InvalidOperation  
Reason : You have already joined the room.
