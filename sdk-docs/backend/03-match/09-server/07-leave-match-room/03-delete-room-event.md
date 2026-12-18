---
sidebar_label: "대기방 삭제 이벤트"
description: "OnMatchMakingRoomDestory"
---

# OnMatchMakingRoomDestory

public MatchMakingDestoryRoomEventHandler **OnMatchMakingRoomDestory**;

## 전달인자

| Value | Type                            | Description |
| :---- | :------------------------------ | :---------- |
| args  | MatchMakingInteractionEventArgs | 삭제 정보   |

## MatchMakingInteractionEventArgs

| Value   | Type      | Description      |
| :------ | :-------- | :--------------- |
| ErrInfo | ErrorCode | 에러 정보        |
| Reason  | string    | 에러에 대한 설명 |

## 설명

방장이 대기방에서 나가 대기방이 삭제되었을 때 호출되는 이벤트입니다.  

- 방장이 [LeaveMatchRoom](/sdk-docs/backend/match/server/leave-match-room/leave-room)으로 퇴장하거나 매칭 서버 접속을 종료하면 대기방이 삭제됩니다.  
- 삭제된 대기방에 있던 모든 유저에게 호출됩니다. 방장이 LeaveMatchRoom으로 퇴장한 경우에는 방장에게도 호출됩니다.  
- 매칭을 진행하는 중에 방장이 매칭 서버 접속을 종료하면 대기방이 삭제되고 매칭도 중단됩니다. 이때 [OnMatchMakingResponse](/sdk-docs/backend/match/server/request-match/responses) 이벤트로 취소가 따로 전달되지 않으므로, 이 이벤트를 받으면 매칭이 중단된 것으로 처리해 주세요.  

> 이벤트를 받으려면 [메시지 송수신 함수](/sdk-docs/backend/match/pingpong)를 주기적으로 호출해야 합니다.  

## Example

```csharp
Backend.Match.OnMatchMakingRoomDestory = (MatchMakingInteractionEventArgs args) =>
{
    Debug.Log("대기방이 삭제되었습니다.");
};
```

## ArgumentCase

**대기방이 삭제된 경우**  
ErrInfo : ErrorCode.Success
