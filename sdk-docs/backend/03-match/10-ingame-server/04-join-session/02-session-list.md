---
sidebar_label: "게임방에 존재하는 유저 리스트 이벤트"
description: "OnSessionListInServer"
---

# OnSessionListInServer

public MatchInGameSessionListEventHandler **OnSessionListInServer**;

## 전달인자

| Value | Type                            | Description      |
| :---- | :------------------------------ | :--------------- |
| args  | MatchInGameSessionListEventArgs | 현재 게임방 정보 |

## MatchInGameSessionListEventArgs

| Value       | Type                                                                                 | Description                                  |
| :---------- | :----------------------------------------------------------------------------------- | :------------------------------------------- |
| ErrInfo     | ErrorCode                                                                            | 에러 코드                                    |
| Reason      | string                                                                               | 에러 이유                                    |
| RoomInfo    | [MatchInGameRoomInfo](/sdk-docs/backend/match/argument#matchingameroominfo)          | 접속한 게임방의 정보                         |
| GameRecords | List <[MatchUserGameRecord](/sdk-docs/backend/match/argument#matchusergamerecord)> | 현재 게임방에 입장해 있는 유저들의 전적 리스트 |

## 설명

게임방 접속에 성공했을 때, 입장한 유저에게만 한 번 호출되는 이벤트입니다.  
자신을 포함해 **현재 게임방에 입장해 있는** 유저들의 세션 정보와 전적이 들어 있습니다. 연결이 끊긴 상태로 게임방에 남아 있는 유저도 포함됩니다.  

인게임 서버에 재접속했을 때도 재접속한 유저에게 한 번 호출됩니다.  
재접속하면 SDK가 이 리스트로 세션 정보와 슈퍼 게이머 여부(`Backend.Match.IsSuperGamer()`)를 다시 설정합니다.  
자신이 슈퍼 게이머인지는 GameRecords에서 자기 세션의 `m_isSuperGamer` 값으로도 확인할 수 있습니다.  

> 이벤트를 받으려면 [메시지 송수신 함수](/sdk-docs/backend/match/pingpong)를 주기적으로 호출해야 합니다.  

### 이벤트 호출 규칙

**이미 게임방에 입장해 있던 유저와 방금 입장한 유저**의 정보가 GameRecords에 들어 있습니다.  

- A, B, C 유저가 매칭되었습니다.  
- 게임방에 아무도 입장하지 않은 상황에서 A가 접속하면, A의 GameRecord만 들어 있는 OnSessionListInServer 이벤트가 A에게 호출됩니다.  
- 이어서 B가 접속하면, A와 B의 GameRecord가 들어 있는 OnSessionListInServer 이벤트가 B에게 호출됩니다.  
- 마지막으로 C가 접속하면, A, B, C의 GameRecord가 들어 있는 OnSessionListInServer 이벤트가 C에게 호출됩니다.  

## Example

```csharp
Backend.Match.OnSessionListInServer = (MatchInGameSessionListEventArgs args) =>
{
    if (args.ErrInfo != ErrorCode.Success)
    {
        return;
    }

    foreach (var record in args.GameRecords)
    {
        Debug.Log(record.m_nickname + " / 슈퍼 게이머 : " + record.m_isSuperGamer);
    }
};
```

## ArgumentCase

**유저가 게임방에 입장했거나 재접속한 경우(입장한 유저에게만 호출됨)**  
ErrInfo : ErrorCode.Success  
RoomInfo : 게임방 정보  
GameRecords : 현재 게임방에 입장해 있는 유저들의 정보

**유저가 게임방 접속에 실패한 경우**  
호출되지 않습니다. 실패 이유는 [OnMatchInGameAccess](/sdk-docs/backend/match/ingame-server/join-session/join-room-event)로 전달됩니다.  
