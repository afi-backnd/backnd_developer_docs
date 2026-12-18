---
sidebar_label: "다른 유저 재접속 성공 이벤트"
description: "OnSessionOnline"
---

# OnSessionOnline

public MatchInGameOnlineSessionEventHandler **OnSessionOnline**;

## 전달인자

| Value | Type                        | Description        |
| :---- | :-------------------------- | :----------------- |
| args  | MatchInGameSessionEventArgs | 재접속한 세션 정보 |

## MatchInGameSessionEventArgs

| Value      | Type                                                                        | Description                           |
| :--------- | :-------------------------------------------------------------------------- | :------------------------------------ |
| ErrInfo    | ErrorCode                                                                   | 에러 코드                             |
| Reason     | string                                                                      | 에러 이유                             |
| GameRecord | [MatchUserGameRecord](/sdk-docs/backend/match/argument#matchusergamerecord) | 세션의 정보(세션 ID, 닉네임, 전적 등) |

## 설명

다른 유저가 게임방에 재접속했을 때 호출되는 이벤트입니다.  
**자기 자신이 재접속했을 때는 호출되지 않습니다.** 자기 자신의 재접속 성공은 [OnSessionJoinInServer](/sdk-docs/backend/match/ingame-server/join-game-server/join-server-event)로 확인합니다.  

서버가 연결이 끊긴 것을 확인하기 전에 다른 유저가 새 연결로 재접속한 경우(모바일 네트워크 전환 등)에는 [OnSessionOffline](/sdk-docs/backend/match/ingame-server/session-offline) 없이 이 이벤트만 호출될 수 있습니다.  

재접속한 유저는 끊긴 동안의 게임 상태를 모르므로, 이 이벤트를 받으면 슈퍼 게이머가 현재 게임 상태를 다시 보내는 방식을 권장합니다. 자세한 방법은 [재접속할 때의 메시지 처리](/sdk-docs/backend/match/ingame-server/reconnect-game-server/architecture#재접속할-때의-메시지-처리)를 참고해 주세요.  

> 이벤트를 받으려면 [메시지 송수신 함수](/sdk-docs/backend/match/pingpong)를 주기적으로 호출해야 합니다.  

## Example

```csharp
Backend.Match.OnSessionOnline = (MatchInGameSessionEventArgs args) =>
{
    Debug.Log(args.GameRecord.m_nickname + " 님이 재접속했습니다.");
};
```

## ArgumentCase

**다른 유저가 재접속에 성공한 경우**  
ErrInfo : ErrorCode.Success  
GameRecord : 재접속한 유저의 정보
