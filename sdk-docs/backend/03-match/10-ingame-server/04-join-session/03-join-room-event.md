---
sidebar_label: "게임방 접속 이벤트"
description: "OnMatchInGameAccess"
---

# OnMatchInGameAccess

public MatchInGameAccessEventHandler **OnMatchInGameAccess**;

## 전달인자

| Value | Type                        | Description        |
| :---- | :-------------------------- | :----------------- |
| args  | MatchInGameSessionEventArgs | 접속한 유저의 전적 |

## MatchInGameSessionEventArgs

| Value      | Type                                                                        | Description                           |
| :--------- | :-------------------------------------------------------------------------- | :------------------------------------ |
| ErrInfo    | ErrorCode                                                                   | 에러 코드                             |
| Reason     | string                                                                      | 에러 이유                             |
| GameRecord | [MatchUserGameRecord](/sdk-docs/backend/match/argument#matchusergamerecord) | 세션의 정보(세션 ID, 닉네임, 전적 등) |

## 설명

유저가 게임방에 입장할 때마다 호출되는 이벤트입니다.  

- 입장한 유저(자기 자신)에게 호출됩니다.  
- 이미 게임방에 접속해 있던 모든 유저에게 호출됩니다.  
- 게임방 접속에 실패하면 접속을 요청한 유저에게만 에러 정보와 함께 호출됩니다. 이때 GameRecord는 null입니다.  

> 이벤트를 받으려면 [메시지 송수신 함수](/sdk-docs/backend/match/pingpong)를 주기적으로 호출해야 합니다.  

### 이벤트 호출 규칙

**입장한 유저의 정보**가 GameRecord에 들어 있습니다.  

- A, B, C 유저가 매칭되었습니다.  
- A가 게임방에 접속하면, A의 GameRecord가 들어 있는 OnMatchInGameAccess 이벤트가 A에게 호출됩니다.  
- A가 접속해 있는 상태에서 B가 접속하면, B의 GameRecord가 들어 있는 OnMatchInGameAccess 이벤트가 A와 B에게 호출됩니다.  
- 이어서 C가 접속하면, C의 GameRecord가 들어 있는 OnMatchInGameAccess 이벤트가 A, B, C에게 호출됩니다.  

## Example

```csharp
Backend.Match.OnMatchInGameAccess = (MatchInGameSessionEventArgs args) =>
{
    if (args.ErrInfo != ErrorCode.Success)
    {
        Debug.LogError("게임방 접속 실패 : " + args.ErrInfo + " " + args.Reason);
        return;
    }

    Debug.Log(args.GameRecord.m_nickname + " 님이 입장했습니다.");
};
```

## ArgumentCase

**게임방 접속에 성공한 경우**  
ErrInfo : ErrorCode.Success  
GameRecord : 접속한 유저의 전적

**게임방 토큰이 빈 문자열인 경우**  
ErrInfo : ErrorCode.Match_InGame_AuthroizeFailed  
Reason : Room token is empty.

**게임방 토큰이 올바르지 않거나 만료된 경우**  
ErrInfo : ErrorCode.Match_InGame_AuthroizeFailed  
Reason : Invalid room token.

**매칭되지 않은 게임방에 접속을 시도한 경우**  
ErrInfo : ErrorCode.Match_InGame_AuthroizeFailed  
Reason : Not a participant of this room.

**이미 끝난 게임의 게임방에 접속을 시도한 경우**  
ErrInfo : ErrorCode.Match_InGame_AuthroizeFailed  
Reason : The game room is closed.

**일시적으로 게임방을 찾지 못한 경우(다시 시도할 수 있음)**  
ErrInfo : ErrorCode.Exception  
Reason : Room server is not reachable. Please retry.

**이미 게임방에 들어가 있는 상태에서 JoinGameRoom을 다시 호출한 경우(재접속 뒤 호출 포함)**  
ErrInfo : ErrorCode.InvalidOperation
