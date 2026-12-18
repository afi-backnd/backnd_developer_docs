---
sidebar_label: "바이너리 데이터 수신 이벤트"
description: "OnMatchRelay"
---

# OnMatchRelay

public MatchRelayEventHandler **OnMatchRelay**;

## 전달인자

| Value | Type                | Description                                   |
| :---- | :------------------ | :-------------------------------------------- |
| args  | MatchRelayEventArgs | 서버가 브로드캐스팅한 바이너리 데이터 정보 |

## MatchRelayEventArgs

| Value          | Type                                                        | Description                                       |
| :------------- | :---------------------------------------------------------- | :------------------------------------------------ |
| ErrInfo        | ErrorCode                                                   | 에러 코드                                         |
| Reason         | string                                                      | 에러 이유                                         |
| From           | [SessionInfo](/sdk-docs/backend/match/argument#sessioninfo) | 데이터를 보낸 세션 정보(데이터를 보낸 유저 정보) |
| BinaryUserData | byte[]                                                      | 보낸 데이터                                       |

## 설명

클라이언트가 SendDataToInGameRoom으로 보낸 데이터를 서버가 게임방에 연결되어 있는 모든 클라이언트에 브로드캐스팅할 때 호출되는 이벤트입니다.  
자기 자신이 보낸 데이터를 받을 때도 호출됩니다.  

받은 바이너리 데이터는 게임에 맞는 타입으로 변환해 사용합니다.  
한 유저가 보낸 데이터는 보낸 순서대로 도착합니다.  

연결이 끊겨 있던 동안 다른 유저가 보낸 데이터는 재접속한 뒤에도 받을 수 없다고 보고 처리해야 합니다.  
재접속할 때 데이터가 어떻게 전달되는지와 게임에서 할 일은 [재접속할 때의 메시지 처리](/sdk-docs/backend/match/ingame-server/reconnect-game-server/architecture#재접속할-때의-메시지-처리)를 참고해 주세요.  

> 이벤트를 받으려면 [메시지 송수신 함수](/sdk-docs/backend/match/pingpong)를 주기적으로 호출해야 합니다.  

## Example

```csharp
Backend.Match.OnMatchRelay = (MatchRelayEventArgs args) =>
{
    if (args.ErrInfo != ErrorCode.Success)
    {
        Debug.LogWarning("데이터 송신 거절 : " + args.Reason);
        return;
    }

    if (args.From.SessionId == Backend.Match.GetMySessionId())
    {
        // 자기 자신이 보낸 데이터입니다.
    }

    // args.BinaryUserData를 게임 데이터로 변환합니다.
};
```

## ArgumentCase

**바이너리 데이터를 받은 경우**  
ErrInfo : ErrorCode.Success  
From : 보낸 유저 세션 정보  
BinaryUserData : 보낸 데이터

**게임방에 입장하기 전에 데이터를 보낸 경우(보낸 유저에게만 호출됨)**  
ErrInfo : ErrorCode.InvalidOperation  
Reason : Does not joined room.  
BinaryUserData : null
