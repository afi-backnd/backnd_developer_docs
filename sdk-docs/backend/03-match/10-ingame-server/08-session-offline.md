---
sidebar_label: "게임방 연결 끊김 이벤트"
description: "OnSessionOffline"
---

# OnSessionOffline

public MatchInGameOfflineSessionEventHandler **OnSessionOffline**;

## 전달인자

| Value | Type                        | Description         |
| :---- | :-------------------------- | :------------------ |
| args  | MatchInGameSessionEventArgs | 연결이 끊긴 세션 정보 |

## MatchInGameSessionEventArgs

| Value      | Type                                                                        | Description                           |
| :--------- | :-------------------------------------------------------------------------- | :------------------------------------ |
| ErrInfo    | ErrorCode                                                                   | 에러 코드                             |
| Reason     | string                                                                      | 에러 이유                             |
| GameRecord | [MatchUserGameRecord](/sdk-docs/backend/match/argument#matchusergamerecord) | 세션의 정보(세션 ID, 닉네임, 전적 등) |

## 설명

클라이언트 오류, 통신 상태 불량 같은 비정상적인 상황에서 유저와 인게임 서버의 연결이 끊긴 경우 호출되는 이벤트입니다.  

- **다른 유저의 연결이 끊긴 경우:** 서버가 연결이 끊긴 것을 확인하면 게임방에 연결되어 있는 모든 유저에게 호출됩니다. 연결이 끊긴 유저는 게임방에 남아 있으며, 재접속하면 [OnSessionOnline](/sdk-docs/backend/match/ingame-server/reconnect-game-server/reconnect-success)이 호출됩니다.  
- **자기 자신의 연결이 끊긴 경우:** SDK가 연결이 끊긴 것을 감지하고 자동 재접속을 시작할 때 한 번 호출됩니다. GameRecord에는 자기 세션 ID와 닉네임만 들어 있습니다. 자동 재접속은 [재접속 구조](/sdk-docs/backend/match/ingame-server/reconnect-game-server/architecture) 문서를 참고해 주세요.  

연결이 끊긴 유저가 슈퍼 게이머였다면 이어서 [OnChangeSuperGamer](/sdk-docs/backend/match/ingame-server/change-super-gamer)가 호출될 수 있습니다.  

서버가 연결이 끊긴 것을 확인하기 전에 그 유저가 새 연결로 재접속하면(모바일 네트워크 전환 등), 다른 유저에게는 이 이벤트 없이 OnSessionOnline만 호출됩니다.  

> 이벤트를 받으려면 [메시지 송수신 함수](/sdk-docs/backend/match/pingpong)를 주기적으로 호출해야 합니다.  

## Example

```csharp
Backend.Match.OnSessionOffline = (MatchInGameSessionEventArgs args) =>
{
    Debug.Log(args.GameRecord.m_nickname + " 님의 연결이 끊겼습니다.");
};
```

## ArgumentCase

**다른 유저의 연결이 끊긴 경우**  
ErrInfo : ErrorCode.Success  
GameRecord : 연결이 끊긴 유저 정보

**서버가 자기 자신의 연결을 끊은 경우**  
ErrInfo : ErrorCode.Exception  
Reason : Disconnected from server.  
GameRecord : 자기 세션 ID와 닉네임

**자기 자신이 95초 동안 서버의 응답을 받지 못한 경우**  
ErrInfo : ErrorCode.NetworkTimeout  
Reason : Session Disconnect (0)  
GameRecord : 자기 세션 ID와 닉네임

**자기 자신의 연결에서 소켓 오류나 암호화 연결(TLS) 오류가 발생한 경우**  
ErrInfo : ErrorCode.Exception  
Reason : 발생한 예외 메시지  
GameRecord : 자기 세션 ID와 닉네임
