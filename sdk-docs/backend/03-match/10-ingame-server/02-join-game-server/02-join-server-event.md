---
sidebar_label: "인게임 서버 접속 이벤트"
description: "OnSessionJoinInServer"
---

# OnSessionJoinInServer

public JoinChannelEventHandler **OnSessionJoinInServer**;

## 전달인자

| Value | Type                 | Description                     |
| :---- | :------------------- | :------------------------------ |
| args  | JoinChannelEventArgs | 인게임 서버 접속 성공/실패 여부 |

## JoinChannelEventArgs

| Value   | Type                                                        | Description    |
| :------ | :---------------------------------------------------------- | :------------- |
| ErrInfo | [ErrorInfo](/sdk-docs/backend/match/argument#errorinfo)     | 에러 정보      |
| Session | [SessionInfo](/sdk-docs/backend/match/argument#sessioninfo) | 접속 세션 정보 |

## 설명

인게임 서버 접속에 성공하거나 실패했을 때 호출되는 이벤트입니다.  

- 이 이벤트가 성공으로 호출되어야 인게임 서버 접속이 완료된 것입니다. 성공한 뒤에 [JoinGameRoom](/sdk-docs/backend/match/ingame-server/join-session/join-room)을 호출해 주세요.  
- 재접속에 성공했을 때도 호출됩니다. 이때 ErrInfo.Detail은 ErrorCode.NetworkOnline입니다.  

> 이벤트를 받으려면 [메시지 송수신 함수](/sdk-docs/backend/match/pingpong)를 주기적으로 호출해야 합니다.  

## Example

```csharp
Backend.Match.OnSessionJoinInServer += (args) =>
{
    if (args.ErrInfo.Category != ErrorCode.Success)
    {
        Debug.LogError("인게임 서버 접속 실패 : " + args.ErrInfo);
        return;
    }

    if (args.ErrInfo.Detail == ErrorCode.NetworkOnline)
    {
        // 재접속에 성공했습니다. 게임방에 다시 들어가 있으므로 JoinGameRoom을 호출하지 않습니다.
        return;
    }

    // roomToken은 매칭이 성사될 때 OnMatchMakingResponse의 RoomInfo.m_inGameRoomToken에서 저장한 값입니다.
    Backend.Match.JoinGameRoom(roomToken);
};
```

## ArgumentCase

**인게임 서버 접속에 성공한 경우**  
ErrInfo.Category : ErrorCode.Success

**자기 자신이 인게임 서버 재접속에 성공한 경우**  
ErrInfo.Category : ErrorCode.Success  
ErrInfo.Detail : ErrorCode.NetworkOnline  
ErrInfo.Reason : Reconnect Success

**인게임 서버와 소켓 연결에 실패한 경우**  
ErrInfo.Category : ErrorCode.DisconnectFromLocal  
ErrInfo.Detail : ErrorCode.SocketOperationError  
ErrInfo.SocketErrorCode : 발생한 소켓 에러 타입  
ErrInfo.Reason : Connect failed.

**암호화 연결(TLS) 중 오류가 발생한 경우**  
ErrInfo.Category : ErrorCode.Exception  
ErrInfo.Reason : 발생한 예외 메시지

**연결을 시작한 뒤 95초 안에 연결이 끝나지 않은 경우**  
ErrInfo.Category : ErrorCode.NetworkTimeout  
ErrInfo.Reason : Connect timeout.

**서버에서 유저 인증에 실패한 경우**  
ErrInfo.Category : ErrorCode.AuthenticationFailed  
ErrInfo.Detail : ErrorCode.DisconnectFromRemote  
ErrInfo.Reason : Authorize failed. (인증 서버 응답이 있으면 `Authorize failed. code: 상태 코드, reason: 응답`)

**닉네임이 없는 유저가 접속한 경우**  
ErrInfo.Category : ErrorCode.AuthenticationFailed  
ErrInfo.Detail : ErrorCode.DisconnectFromRemote  
ErrInfo.Reason : Does not support empty nickname.

**수동 재접속을 시도했지만 재접속할 게임이 없는 경우(게임이 이미 끝난 경우 등)**  
ErrInfo.Category : ErrorCode.AuthenticationFailed  
ErrInfo.Detail : ErrorCode.DisconnectFromRemote  
ErrInfo.Reason : Invalid rars operation.

**수동 재접속을 175초 동안 시도했지만 성공하지 못한 경우**  
ErrInfo.Category : ErrorCode.Exception  
ErrInfo.Reason : Fail To Reconnect

**접속이 완료되기 전에 LeaveGameServer를 호출한 경우**  
ErrInfo.Category : ErrorCode.DisconnectFromLocal  
ErrInfo.Detail : ErrorCode.DisconnectFromLocal  
ErrInfo.Reason : Canceled by local.
