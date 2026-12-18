---
sidebar_label: "인게임 서버 접속 종료 이벤트"
description: "OnLeaveInGameServer"
---

# OnLeaveInGameServer

public MatchInGameLeaveSessionEventHandler **OnLeaveInGameServer**;

## 전달인자

| Value | Type                        | Description         |
| :---- | :-------------------------- | :------------------ |
| args  | MatchInGameSessionEventArgs | 접속 종료 정보 |

## MatchInGameSessionEventArgs

| Value      | Type                                                                        | Description                           |
| :--------- | :-------------------------------------------------------------------------- | :------------------------------------ |
| ErrInfo    | ErrorCode                                                                   | 에러 코드                             |
| Reason     | string                                                                      | 에러 이유                             |
| GameRecord | [MatchUserGameRecord](/sdk-docs/backend/match/argument#matchusergamerecord) | 세션의 정보(세션 ID, 닉네임, 전적 등) |

## 설명

인게임 서버와의 접속이 종료되었을 때 호출되는 이벤트입니다.  
아래 경우에 호출됩니다.  

- 클라이언트에서 [LeaveGameServer](/sdk-docs/backend/match/ingame-server/leave-game-server/leave-server)로 접속을 종료한 경우
- 게임방에서 게임이 종료된 경우(결과 처리 완료, 매치 제한 시간 초과, [게임방 폐기](/sdk-docs/backend/match/ingame-server/delete-session))
- 서버가 접속 종료 메시지를 보내고 연결을 끊은 경우(같은 계정이 다른 기기에서 같은 게임방에 접속한 경우 등)
- SDK가 175초 동안 자동 재접속을 시도했지만 성공하지 못한 경우
- 다른 유저가 게임방에서 완전히 나간 경우

통신 상태 불량, 서버의 연결 종료, 95초 동안 응답 없음처럼 네트워크 오류로 연결이 끊기면 이 이벤트 대신 [OnSessionOffline](/sdk-docs/backend/match/ingame-server/session-offline)이 호출되고 SDK가 자동으로 재접속을 시도합니다.  
자세한 내용은 [재접속 구조](/sdk-docs/backend/match/ingame-server/reconnect-game-server/architecture) 문서를 참고해 주세요.  

GameRecord는 접속이 종료된 유저의 정보입니다.  
자기 자신의 접속 종료인지는 `args.GameRecord.m_sessionId`와 `Backend.Match.GetMySessionId()`를 비교해 확인합니다.  
자기 자신의 접속이 종료된 경우 GameRecord에는 세션 ID와 닉네임만 들어 있습니다.  

> 이벤트를 받으려면 [메시지 송수신 함수](/sdk-docs/backend/match/pingpong)를 주기적으로 호출해야 합니다.  

## Example

```csharp
Backend.Match.OnLeaveInGameServer = (MatchInGameSessionEventArgs args) =>
{
    if (args.GameRecord.m_sessionId != Backend.Match.GetMySessionId())
    {
        // 다른 유저가 게임방에서 나갔습니다.
        return;
    }

    if (args.ErrInfo != ErrorCode.Success)
    {
        Debug.LogError("인게임 서버 접속 종료 : " + args.ErrInfo + " " + args.Reason);
    }
};
```

## ArgumentCase

**게임이 종료되고 서버에서 접속을 끊은 경우(결과 처리 성공, 결과 없이 종료, 게임방 폐기 모두 포함)**  
ErrInfo : ErrorCode.Success

**LeaveGameServer로 접속을 종료한 경우**  
ErrInfo : ErrorCode.Success

**같은 계정이 다른 기기나 새 연결로 같은 게임방에 접속해 기존 연결이 끊긴 경우**  
ErrInfo : ErrorCode.DuplicateConnection  
Reason : Duplicate connection.

**자동 재접속을 175초 동안 시도했지만 성공하지 못한 경우**  
ErrInfo : ErrorCode.Exception  
Reason : Fail To Reconnect

**자동 재접속을 시도했지만 재접속할 게임이 없는 경우(연결이 끊긴 동안 게임이 끝난 경우 등)**  
ErrInfo : ErrorCode.AuthenticationFailed  
Reason : Invalid rars operation.

**서버에서 받은 데이터를 처리하지 못해 SDK가 접속을 종료한 경우**  
ErrInfo : ErrorCode.DisconnectFromLocal  
Reason : "이유"

**다른 유저가 게임방에서 완전히 나간 경우(연결이 끊긴 지 1시간이 지난 경우 등)**  
ErrInfo : ErrorCode.Success  
GameRecord : 나간 유저의 정보
