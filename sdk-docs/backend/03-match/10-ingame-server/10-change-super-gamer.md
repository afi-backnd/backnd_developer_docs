---
sidebar_label: "슈퍼 게이머 변경"
description: "OnChangeSuperGamer"
---

# OnChangeSuperGamer

public MatchInGameChangeSuperGamerEventHandler **OnChangeSuperGamer**;

## 전달인자

| Value | Type                                 | Description                                         |
| :---- | :----------------------------------- | :-------------------------------------------------- |
| args  | MatchInGameChangeSuperGamerEventArgs | 변경 전 슈퍼 게이머 정보와 변경 후 슈퍼 게이머 정보 |

## MatchInGameChangeSuperGamerEventArgs

| Value              | Type                                                                        | Description                   |
| :----------------- | :-------------------------------------------------------------------------- | :---------------------------- |
| ErrInfo            | ErrorCode                                                                   | 에러 코드                     |
| Reason             | string                                                                      | 에러 이유                     |
| OldSuperUserRecord | [MatchUserGameRecord](/sdk-docs/backend/match/argument#matchusergamerecord) | 변경 전 슈퍼 게이머 정보      |
| NewSuperUserRecord | [MatchUserGameRecord](/sdk-docs/backend/match/argument#matchusergamerecord) | 변경 후(현재) 슈퍼 게이머 정보 |

## 설명

슈퍼 게이머가 바뀌었거나, 재접속한 유저에게 현재 슈퍼 게이머를 다시 알려 줄 때 호출되는 이벤트입니다.  
아래 경우에 호출됩니다.  

- 슈퍼 게이머의 연결이 끊겨 서버가 게임방에 연결되어 있는 유저 중 한 명을 새 슈퍼 게이머로 지정한 경우. 게임방에 연결되어 있는 모든 유저에게 호출됩니다.  
- 현재 슈퍼 게이머가 재접속한 경우. 재접속 직후 그 유저에게만 호출되며, OldSuperUserRecord와 NewSuperUserRecord가 모두 자기 자신입니다.  

새 슈퍼 게이머는 아래 규칙으로 지정됩니다.  

- 연결되어 있는 유저 중 게임방에 먼저 입장한 유저가 새 슈퍼 게이머가 됩니다.  
- 연결되어 있는 유저가 없으면 슈퍼 게이머는 바뀌지 않고, 가장 먼저 재접속한 유저가 새 슈퍼 게이머가 됩니다.  
- 연결이 끊겼던 이전 슈퍼 게이머가 재접속해도 슈퍼 게이머는 이전 유저로 돌아가지 않습니다.  

OldSuperUserRecord와 NewSuperUserRecord의 세션 ID가 같으면 슈퍼 게이머가 바뀐 것이 아닙니다. 상태 변화로 처리하지 말고, 자신이 슈퍼 게이머라는 것을 다시 확인한 것으로 처리해 주세요.  

이 이벤트가 호출되면 SDK의 `Backend.Match.IsSuperGamer()` 값도 함께 바뀝니다.  
클라이언트에서 슈퍼 게이머를 직접 바꾸는 기능은 제공하지 않습니다.  

> 이벤트를 받으려면 [메시지 송수신 함수](/sdk-docs/backend/match/pingpong)를 주기적으로 호출해야 합니다.  

## Example

```csharp
Backend.Match.OnChangeSuperGamer = (MatchInGameChangeSuperGamerEventArgs args) =>
{
    if (args.OldSuperUserRecord.m_sessionId == args.NewSuperUserRecord.m_sessionId)
    {
        // 슈퍼 게이머가 바뀌지 않았습니다. 재접속한 자신이 슈퍼 게이머라는 것을 다시 확인한 것입니다.
        return;
    }

    if (Backend.Match.IsSuperGamer())
    {
        // 이 클라이언트가 새 슈퍼 게이머가 되었습니다.
    }
};
```

## ArgumentCase

**슈퍼 게이머가 변경된 경우**  
ErrInfo : ErrorCode.Success  
OldSuperUserRecord : 이전 슈퍼 게이머 정보  
NewSuperUserRecord : 서버가 새로 지정한 슈퍼 게이머 정보

**현재 슈퍼 게이머인 자기 자신이 재접속한 경우**  
ErrInfo : ErrorCode.Success  
OldSuperUserRecord : 자기 자신의 정보  
NewSuperUserRecord : 자기 자신의 정보
