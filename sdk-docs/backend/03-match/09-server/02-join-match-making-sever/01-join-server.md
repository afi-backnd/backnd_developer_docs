---
sidebar_label: "매칭 서버 접속 요청"
description: "JoinMatchMakingServer"
---

# JoinMatchMakingServer

public bool **JoinMatchMakingServer**(out ErrorInfo **errorInfo**);

## 파라미터

| Value     | Type      | Description    |
| :-------- | :-------- | :------------- |
| errorInfo | ErrorInfo | 성공/실패 정보 |

## 설명

매칭 서버 접속을 시도합니다.  

- 리턴값이 true이면 서버와 연결을 시작한 것이며, 접속이 완료된 것은 아닙니다.  
- 접속은 매칭 서버가 유저 인증을 마친 뒤에 완료됩니다. **접속 성공/실패 여부는 [OnJoinMatchMakingServer](/sdk-docs/backend/match/server/join-match-making-sever/join-server-event) 이벤트**로 확인합니다.  
- 매칭 서버 주소가 여러 IP 주소(IPv4, IPv6)로 조회되면 차례로 연결을 시도합니다. 모든 주소에 연결하지 못하면 OnJoinMatchMakingServer 이벤트가 실패로 호출됩니다.  
- 서버와 암호화 연결(TLS)이 맺어지기 전에 다시 호출하면 진행 중이던 연결을 닫고 새로 연결합니다. 이전 연결의 성공 이벤트는 호출되지 않습니다.  
- 이전 연결에서 아직 호출되지 않은 이벤트(OnLeaveMatchMakingServer 등)가 남아 있으면, JoinMatchMakingServer가 리턴하기 전에 남은 이벤트가 먼저 호출될 수 있습니다.  

## 접속 상태 확인

public bool **IsMatchServerConnect**();

매칭 서버 접속이 완료되어 요청을 보낼 수 있는 상태인지 확인합니다.  

- 서버 인증이 끝나기 전에는 소켓이 연결되어 있어도 false입니다. OnJoinMatchMakingServer 이벤트가 성공으로 호출된 뒤부터 true입니다.  
- 연결이 끊기거나 메시지 송신에 실패하면 false가 됩니다.  
- 대기방 생성, 초대, 매칭 신청 같은 매칭 서버 요청은 이 값이 false일 때 호출하면 예외가 발생합니다.  

```csharp
if (Backend.Match.IsMatchServerConnect() == false)
{
    ErrorInfo errorInfo;
    Backend.Match.JoinMatchMakingServer(out errorInfo);
}
```

## Example

```csharp
ErrorInfo errorInfo;

if (Backend.Match.JoinMatchMakingServer(out errorInfo) == false)
{
    Debug.Log("매칭 서버 연결 실패 : " + errorInfo);
}
```

## ReturnCase

### Success cases

**매칭 서버 연결을 시작한 경우**  
true  
errorInfo.Category : ErrorCode.Success

### Error cases

**매칭 서버 주소를 조회하지 못한 경우**  
false  
errorInfo.Category : ErrorCode.Exception  
errorInfo.SocketErrorCode : `발생한 소켓 에러 타입`  
errorInfo.Reason : 이유

**매칭 서버와 소켓 연결에 바로 실패한 경우**  
false  
errorInfo.Category : ErrorCode.SocketOperationError  
errorInfo.SocketErrorCode : `발생한 소켓 에러 타입`  
errorInfo.Reason : 이유

**JoinMatchMakingServer가 리턴하기 전에 호출된 이벤트에서 JoinMatchMakingServer를 다시 호출한 경우**  
먼저 호출한 JoinMatchMakingServer가 false를 리턴하고, 이벤트에서 다시 호출한 JoinMatchMakingServer가 연결을 시작합니다.  
false  
errorInfo.Category : ErrorCode.InvalidOperation  
errorInfo.Reason : Another join is in progress.

**JoinMatchMakingServer가 리턴하기 전에 호출된 이벤트에서 LeaveMatchMakingServer를 호출한 경우**  
false  
errorInfo.Category : ErrorCode.DisconnectFromLocal  
errorInfo.Detail : ErrorCode.DisconnectFromLocal  
errorInfo.Reason : Canceled by local.

## Exception case

**매칭 서버와 연결된 뒤(서버 인증 중 포함) 다시 호출한 경우**  
예외 타입: Exception  
예외 메시지: TCP Client is working.  
