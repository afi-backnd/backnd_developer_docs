---
sidebar_label: "재접속 요청"
description: "JoinGameServer"
---

# JoinGameServer

public bool **JoinGameServer**(string **serverAddress**, ushort **serverPort**, bool **isReconnect**, out ErrorInfo **errorInfo**);

## 파라미터

| Value         | Type      | Description                                               |
| :------------ | :-------- | :-------------------------------------------------------- |
| serverAddress | string    | 인게임 서버 주소(IsGameRoomActivate로 받은 `serverPublicHostName`) |
| serverPort    | ushort    | 인게임 서버 포트(IsGameRoomActivate로 받은 `serverPort`)           |
| isReconnect   | bool      | 재접속 여부(true)                                         |
| errorInfo     | ErrorInfo | 성공/실패 정보                                            |

## 설명

진행 중이던 게임의 게임방에 재접속을 시도합니다.  
앱을 다시 실행했거나 자동 재접속에 실패한 뒤에 사용합니다. 게임 도중 네트워크 오류로 끊긴 연결은 SDK가 먼저 자동으로 재접속을 시도합니다. 자세한 내용은 [재접속 구조](/sdk-docs/backend/match/ingame-server/reconnect-game-server/architecture) 문서를 참고해 주세요.  

- isReconnect에 true를 넣어야 재접속됩니다.  
- 리턴값이 true이면 서버에 연결을 시작한 것이고, 재접속이 완료된 것은 아닙니다.  
- 인게임 서버가 유저 인증을 마치면 게임방에 바로 다시 들어갑니다. 재접속 성공/실패 여부는 [OnSessionJoinInServer](/sdk-docs/backend/match/ingame-server/join-game-server/join-server-event) 이벤트로 확인합니다.  
- 연결에 실패하면 SDK가 175초 동안 자동으로 다시 시도합니다.  
- 같은 계정이 다른 기기에서 같은 게임방에 접속해 있었다면 그 기기의 연결은 끊깁니다.  

> JoinGameRoom을 호출할 필요가 없습니다. 재접속한 뒤 JoinGameRoom을 호출하면 [OnMatchInGameAccess](/sdk-docs/backend/match/ingame-server/join-session/join-room-event)가 `InvalidOperation`으로 호출됩니다.  

### 재접속에 성공하면 호출되는 이벤트

자동 재접속과 수동 재접속 모두 아래 이벤트가 호출됩니다.  

**재접속한 유저**  

1. [게임방 유저 리스트 이벤트(OnSessionListInServer)](/sdk-docs/backend/match/ingame-server/join-session/session-list): 세션 정보와 `Backend.Match.IsSuperGamer()` 값이 이 리스트로 다시 설정됩니다.  
2. [인게임 서버 접속 이벤트(OnSessionJoinInServer)](/sdk-docs/backend/match/ingame-server/join-game-server/join-server-event): `ErrInfo.Detail : ErrorCode.NetworkOnline`, `ErrInfo.Reason : Reconnect Success`
3. [슈퍼 게이머 변경 이벤트(OnChangeSuperGamer)](/sdk-docs/backend/match/ingame-server/change-super-gamer): 재접속한 유저가 현재 슈퍼 게이머이면, 변경 전과 변경 후가 모두 자기 자신인 값으로 호출됩니다. 슈퍼 게이머를 포함한 모든 유저의 연결이 끊겨 있던 상태에서 가장 먼저 재접속하면, 재접속한 유저가 새 슈퍼 게이머로 지정되며 호출됩니다.  
4. [게임 시작 이벤트(OnMatchInGameStart)](/sdk-docs/backend/match/ingame-server/match-in-game-start): 이미 시작된 게임에 수동 재접속하면 한 번 호출됩니다. 자동 재접속 뒤에는 연결이 끊기기 직전의 게임 시작 메시지를 받지 못한 경우에만 호출됩니다.  

세션 ID는 연결이 끊기기 전과 같습니다.  

**게임방에 이미 들어와 있던 유저**  

- [다른 유저 재접속 성공 이벤트(OnSessionOnline)](/sdk-docs/backend/match/ingame-server/reconnect-game-server/reconnect-success)

재접속 직후에는 끊긴 동안의 메시지를 받지 못했거나 일부 메시지가 늦게 도착할 수 있습니다. [재접속할 때의 메시지 처리](/sdk-docs/backend/match/ingame-server/reconnect-game-server/architecture#재접속할-때의-메시지-처리)를 참고해 게임 상태를 다시 맞춰 주세요.  

## Example

```csharp
var bro = Backend.Match.IsGameRoomActivate();

if (bro.IsSuccess() == false)
{
    // 재접속할 게임이 없습니다(404).
    return;
}

var roomInfo = bro.GetReturnValuetoJSON();
var addr = roomInfo["serverPublicHostName"].ToString();
var port = Convert.ToUInt16(roomInfo["serverPort"].ToString());
ErrorInfo errorInfo = null;

if (Backend.Match.JoinGameServer(addr, port, true, out errorInfo) == false)
{
    Debug.LogError("재접속 시도 실패 : " + errorInfo);
    return;
}

// 재접속 결과는 OnSessionJoinInServer 이벤트로 전달됩니다.
```

## ReturnCase

ReturnCase와 Exception case는 [인게임 서버 접속 요청](/sdk-docs/backend/match/ingame-server/join-game-server/join-server) 문서를 참고해 주세요.  
