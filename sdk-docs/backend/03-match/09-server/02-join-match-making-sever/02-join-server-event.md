---
sidebar_label: "매칭 서버 접속 이벤트"
description: "OnJoinMatchMakingServer"
---

# OnJoinMatchMakingServer

public JoinChannelEventHandler **OnJoinMatchMakingServer**;

## 전달인자

| Value | Type                 | Description                   |
| :---- | :------------------- | :---------------------------- |
| args  | JoinChannelEventArgs | 매칭 서버 접속 성공/실패 여부 |

## JoinChannelEventArgs

| Value   | Type        | Description    |
| :------ | :---------- | :------------- |
| ErrInfo | [ErrorInfo](/sdk-docs/backend/match/argument#errorinfo) | 에러 정보      |
| Session | [SessionInfo](/sdk-docs/backend/match/argument#sessioninfo) | 접속한 내 세션 정보 |

## 설명

매칭 서버 접속에 성공하거나 실패했을 때 호출되는 이벤트입니다.  
**이 이벤트가 성공으로 호출되어야 매칭 서버 접속에 성공한 것입니다.**  
대기방 생성 같은 매칭 서버 요청은 이 이벤트가 성공으로 호출된 뒤에 보냅니다.  

> 이벤트를 받으려면 [메시지 송수신 함수](/sdk-docs/backend/match/pingpong)를 주기적으로 호출해야 합니다.  

## Example

```csharp
Backend.Match.OnJoinMatchMakingServer = (JoinChannelEventArgs args) =>
{
    if (args.ErrInfo.Category != ErrorCode.Success)
    {
        Debug.Log("매칭 서버 접속 실패 : " + args.ErrInfo);
        return;
    }

    Backend.Match.CreateMatchRoom();
};
```

## ArgumentCase

**매칭 서버 접속에 성공한 경우**  
ErrInfo.Category : ErrorCode.Success  
Session : 내 세션 정보(세션 ID와 닉네임)

**매칭 서버의 모든 주소에 연결하지 못한 경우**  
ErrInfo.Category : ErrorCode.DisconnectFromLocal  
ErrInfo.Detail : ErrorCode.SocketOperationError  
ErrInfo.SocketErrorCode : `발생한 소켓 에러 타입`  
ErrInfo.Reason : Connect failed.

**서버가 연결 요청에 응답하지 않아 연결 시간이 초과된 경우**  
ErrInfo.Category : ErrorCode.NetworkTimeout  
ErrInfo.Reason : Connect timeout.

**암호화 연결(TLS)에 실패한 경우**  
[OnException](/sdk-docs/backend/match/pingpong) 이벤트도 함께 호출됩니다.  
ErrInfo.Category : ErrorCode.Exception  
ErrInfo.Detail : ErrorCode.Exception  
ErrInfo.Reason : 예외 메시지

**유저 인증에 실패한 경우**  
ErrInfo.Category : ErrorCode.AuthenticationFailed  
ErrInfo.Detail : ErrorCode.DisconnectFromRemote  
ErrInfo.Reason : Authorize failed. (뒤에 실패 이유가 붙을 수 있습니다)

**닉네임이 없는 유저가 접속한 경우**  
매칭 서버는 닉네임이 있는 유저만 접속할 수 있습니다. [CreateNickname](/sdk-docs/backend/base/user/nickname/insert)으로 닉네임을 먼저 만들어 주세요.  
ErrInfo.Category : ErrorCode.AuthenticationFailed  
ErrInfo.Detail : ErrorCode.DisconnectFromRemote  
ErrInfo.Reason : Does not support empty nickname.

**접속이 완료되기 전에 서버가 연결을 끊은 경우(서버 점검 등)**  
ErrInfo.Category : ErrorCode.Exception 등 서버가 보낸 에러 코드  
ErrInfo.Detail : ErrorCode.DisconnectFromRemote  
ErrInfo.Reason : 이유

**접속이 완료되기 전에 LeaveMatchMakingServer를 호출한 경우**  
ErrInfo.Category : ErrorCode.DisconnectFromLocal  
ErrInfo.Detail : ErrorCode.DisconnectFromLocal  
ErrInfo.Reason : Canceled by local.
