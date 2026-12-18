---
sidebar_label: "매칭 신청/취소/성사 이벤트"
description: "OnMatchMakingResponse"
---

# OnMatchMakingResponse

public MatchMakingResponseEventHandler **OnMatchMakingResponse**;

## 전달인자

| Value | Type                         | Description                                  |
| :---- | :--------------------------- | :------------------------------------------- |
| args  | MatchMakingResponseEventArgs | 매칭 신청 접수/취소/성사 정보 |

## MatchMakingResponseEventArgs

| Value           | Type                                                    | Description                                |
| :-------------- | :------------------------------------------------------ | :----------------------------------------- |
| ErrInfo         | ErrorCode                                               | 에러 정보                                  |
| Reason          | string                                                  | 에러에 대한 설명                           |
| MatchCardIndate | string                                                  | 성사된 매칭의 매칭 카드 inDate(성사된 경우에만 값이 있습니다) |
| RoomInfo        | [MatchInGameRoomInfo](/sdk-docs/backend/match/argument#matchingameroominfo) | 접속할 인게임 서버와 게임방 정보(성사된 경우에만 값이 있습니다) |

## 설명

매칭 신청이 접수되거나 거절되었을 때, 매칭이 취소되었을 때, 매칭이 성사되었을 때 호출되는 이벤트입니다.  

- 신청 접수(`Match_InProgress`), 취소(`Match_MatchMakingCanceled`), 성사(`Success`)는 대기방의 모든 유저에게 호출됩니다.  
- 신청이나 취소가 거절된 결과는 요청한 유저에게만 호출됩니다.  
- 매칭이 성사되면 RoomInfo로 인게임 서버에 접속합니다. 자세한 방법은 [인게임 서버 접속](/sdk-docs/backend/match/server/request-match/join-game-server) 문서를 참고해 주세요.  

> 이벤트를 받으려면 [메시지 송수신 함수](/sdk-docs/backend/match/pingpong)를 주기적으로 호출해야 합니다.  

## Example

```csharp
Backend.Match.OnMatchMakingResponse = (MatchMakingResponseEventArgs args) =>
{
    switch (args.ErrInfo)
    {
        case ErrorCode.Success:
            Debug.Log("매칭 성사 : " + args.MatchCardIndate);
            break;

        case ErrorCode.Match_InProgress:
            if (string.IsNullOrEmpty(args.Reason) == false)
            {
                Debug.Log("매칭 신청 실패 : " + args.Reason);
                break;
            }

            Debug.Log("매칭 신청이 접수되었습니다.");
            break;

        case ErrorCode.Match_MatchMakingCanceled:
            Debug.Log("매칭이 취소되었습니다 : " + args.Reason);
            break;

        default:
            Debug.Log("매칭 실패 : " + args.ErrInfo + " " + args.Reason);
            break;
    }
};
```

## ArgumentCase

### 대기방의 모든 유저에게 호출되는 경우

**매칭 신청이 접수된 경우**  
ErrInfo : ErrorCode.Match_InProgress  
Reason : 빈 문자열

**매칭이 성사된 경우**  
ErrInfo : ErrorCode.Success  
MatchCardIndate : 성사된 매칭 카드 inDate  
RoomInfo : 인게임 서버와 입장할 게임방의 정보

**방장이 매칭 신청을 취소한 경우**  
ErrInfo : ErrorCode.Match_MatchMakingCanceled  
Reason : 빈 문자열

**매칭을 진행하는 중에 뒤끝 콘솔에서 매칭 카드를 수정하거나 삭제한 경우**  
ErrInfo : ErrorCode.Match_MatchMakingCanceled  
Reason : Match card has been changed.

**매칭이 성사되었지만 서버에서 게임방을 만들지 못한 경우(다시 매칭을 신청해야 합니다)**  
ErrInfo : ErrorCode.Exception  
Reason : `Internal server error.`로 시작하는 이유

**서버 점검으로 진행 중이던 매칭이 중단된 경우(점검 중에 신청하면 신청한 유저에게 호출됩니다)**  
ErrInfo : ErrorCode.DisconnectFromRemote  
Reason : Matchmaking server is shutting down.

### 요청한 유저에게만 호출되는 경우

**뒤끝 콘솔에 없는 매칭 카드의 inDate로 신청했거나, 매칭 카드 설정으로 매칭을 진행할 수 없는 경우**  
ErrInfo : ErrorCode.InvalidOperation  
Reason : Invalid match making.

**대기방에 들어가지 않은 상태에서 매칭을 신청한 경우**  
ErrInfo : ErrorCode.InvalidOperation  
Reason : You are not joined room.

**방장이 아닌 유저가 매칭을 신청하거나 취소한 경우**  
ErrInfo : ErrorCode.InvalidOperation  
Reason : You are not owner of room.

**이미 매칭을 진행하는 중에 다시 신청한 경우**  
ErrInfo : ErrorCode.InvalidOperation  
Reason : Already matchmaking in-progress.

**대기방에 2명 이상의 유저가 있는데 1:1이나 개인전 매칭을 신청한 경우**  
ErrInfo : ErrorCode.InvalidOperation  
Reason : Squad does not support OneOnOne or Melee mode.

**대기방 인원이 한 팀 인원보다 많은 경우(예: 2:2 팀전에서 대기방에 3명 이상이 있는 경우)**  
ErrInfo : ErrorCode.Match_Making_InvalidRoom  
Reason : There are currently more squad members than are supported.

**대기방 유저 중 같은 매칭 카드로 진행 중인 게임이 있는 유저가 있는 경우**  
ErrInfo 값은 신청 접수와 같지만 Reason에 값이 있습니다.  
ErrInfo : ErrorCode.Match_InProgress  
Reason : Already match making in progress.

**대기방 유저의 전적을 불러오지 못해 신청이 거절된 경우**  
ErrInfo : ErrorCode.Exception  
Reason : `Invalid match making.`으로 시작하는 이유

**대기방에 들어가지 않은 상태에서 매칭을 취소한 경우**  
ErrInfo : ErrorCode.Match_MatchMakingCanceled  
Reason : You are not joined room.

**매칭을 진행하는 중에 LeaveMatchRoom으로 대기방에서 퇴장하려고 한 경우(퇴장 실패)**  
ErrInfo : ErrorCode.InvalidOperation  
Reason : In-progress matchmaking.
