---
sidebar_label: "인게임 서버 접속 요청"
description: "JoinGameServer"
---

# JoinGameServer

public bool **JoinGameServer**(string **serverAddress**, ushort **serverPort**, bool **isReconnect**, out ErrorInfo **errorInfo**);

## 파라미터

| Value         | Type      | Description                                                                                                                                   |
| :------------ | :-------- | :-------------------------------------------------------------------------------------------------------------------------------------------- |
| serverAddress | string    | 인게임 서버 주소(OnMatchMakingResponse의 `RoomInfo.m_inGameServerEndPoint.m_address`)                                                         |
| serverPort    | ushort    | 인게임 서버 포트(OnMatchMakingResponse의 `RoomInfo.m_inGameServerEndPoint.m_port`)                                                            |
| isReconnect   | bool      | 재접속 여부. 처음 접속할 때는 false입니다. 재접속 방법은 [재접속 요청 문서](/sdk-docs/backend/match/ingame-server/reconnect-game-server/reconnect)를 참고해 주세요. |
| errorInfo     | ErrorInfo | 성공/실패 정보                                                                                                                                |

> 인게임 서버 주소와 포트는 [인게임 서버 접속을 위한 정보 문서](/sdk-docs/backend/match/server/request-match/join-game-server)를 참고해 주세요.  

## 설명

인게임 서버에 접속을 시도합니다.  

- 리턴값이 true이면 서버에 연결을 시작한 것이고, 접속이 완료된 것은 아닙니다.  
- 소켓 연결, 암호화 연결(TLS), 유저 인증이 모두 끝나야 인게임 서버 접속이 완료됩니다. **접속 성공/실패 여부는 [OnSessionJoinInServer](/sdk-docs/backend/match/ingame-server/join-game-server/join-server-event) 이벤트**로 확인합니다.  
- 인게임 서버 주소가 여러 IP 주소(IPv4, IPv6)로 조회되면 차례로 연결을 시도합니다. 모든 주소에 연결하지 못하면 OnSessionJoinInServer 이벤트가 실패로 호출됩니다.  
- 암호화 연결(TLS)이 맺어지기 전에 다시 호출하면 진행 중이던 연결을 닫고 새로 연결합니다.  
- 이전 연결에서 아직 호출되지 않은 이벤트(OnLeaveInGameServer 등)가 남아 있으면, 그 이벤트가 이 함수 안에서 먼저 호출될 수 있습니다.  

## Example

```csharp
string serverAddress;
ushort serverPort;

void Start()
{
    Backend.Match.OnMatchMakingResponse += (args) =>
    {
        if (args.ErrInfo != ErrorCode.Success)
        {
            return;
        }

        // 매칭이 성사되면 인게임 서버 주소와 포트가 전달됩니다.
        serverAddress = args.RoomInfo.m_inGameServerEndPoint.m_address;
        serverPort = args.RoomInfo.m_inGameServerEndPoint.m_port;

        JoinInGameServer();
    };
}

void JoinInGameServer()
{
    ErrorInfo errorInfo = null;

    if (Backend.Match.JoinGameServer(serverAddress, serverPort, false, out errorInfo) == false)
    {
        Debug.LogError("인게임 서버 연결 실패 : " + errorInfo);
        return;
    }

    // 접속 결과는 OnSessionJoinInServer 이벤트로 전달됩니다.
}
```

## ReturnCase

### Success cases

**인게임 서버 연결을 시작한 경우**  
true  
errorInfo.Category : ErrorCode.Success

### Error cases

**인게임 서버 주소를 조회하지 못했거나(DNS 조회 실패 등) 예외가 발생한 경우**  
false  
errorInfo.Category : ErrorCode.Exception  
errorInfo.SocketErrorCode : `발생한 소켓 에러 타입`  
errorInfo.Reason : "이유"

**인게임 서버와 소켓 연결에 바로 실패한 경우**  
false  
errorInfo.Category : ErrorCode.SocketOperationError  
errorInfo.SocketErrorCode : `발생한 소켓 에러 타입`

**이 함수가 이벤트를 먼저 호출하는 동안, 이벤트 안에서 JoinGameServer를 다시 호출한 경우**  
바깥 호출의 리턴값입니다. 안쪽 호출은 정상적으로 연결을 시작합니다.  
false  
errorInfo.Category : ErrorCode.InvalidOperation  
errorInfo.Reason : "Another join is in progress."

**이 함수가 이벤트를 먼저 호출하는 동안, 이벤트 안에서 LeaveGameServer를 호출한 경우**  
false  
errorInfo.Category : ErrorCode.DisconnectFromLocal  
errorInfo.Detail : ErrorCode.DisconnectFromLocal  
errorInfo.Reason : "Canceled by local."

## Exception case

**인게임 서버와 연결된 뒤(서버 인증 중 포함) 다시 호출한 경우**  
예외 타입: Exception  
예외 메시지: TCP Client is working.  
