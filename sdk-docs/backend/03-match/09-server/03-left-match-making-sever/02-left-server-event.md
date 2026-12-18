---
sidebar_label: "매칭 서버 접속 종료 이벤트"
description: "OnLeaveMatchMakingServer"
---

# OnLeaveMatchMakingServer

public LeaveChannelEventHandler **OnLeaveMatchMakingServer**;

## 전달인자

| Value | Type                  | Description                   |
| :---- | :-------------------- | :---------------------------- |
| args  | LeaveChannelEventArgs | 매칭 서버 접속 종료 정보 |

## LeaveChannelEventArgs

| Value   | Type        | Description    |
| :------ | :---------- | :------------- |
| ErrInfo | [ErrorInfo](/sdk-docs/backend/match/argument#errorinfo) | 에러 정보      |
| Session | [SessionInfo](/sdk-docs/backend/match/argument#sessioninfo) | 접속이 종료된 내 세션 정보 |

## 설명

매칭 서버 접속에 성공한 뒤 접속이 종료되었을 때 호출되는 이벤트입니다.  
아래의 경우 이 이벤트가 호출됩니다.  

- [LeaveMatchMakingServer](/sdk-docs/backend/match/server/left-match-making-sever/left-server)로 접속을 종료한 경우
- 같은 계정이 다른 기기나 클라이언트에서 매칭 서버에 접속한 경우
- 매칭 서버와 오랫동안 통신하지 못한 경우
- 네트워크 오류나 서버 점검으로 연결이 끊긴 경우

접속이 종료되면 유저는 대기방에서도 퇴장합니다. 다시 매칭을 신청하려면 매칭 서버에 다시 접속한 뒤 대기방을 새로 만들어야 합니다.  

> 이벤트를 받으려면 [메시지 송수신 함수](/sdk-docs/backend/match/pingpong)를 주기적으로 호출해야 합니다.  

## Example

```csharp
Backend.Match.OnLeaveMatchMakingServer = (LeaveChannelEventArgs args) =>
{
    if (args.ErrInfo.Category == ErrorCode.Success)
    {
        Debug.Log("매칭 서버 접속을 종료했습니다.");
        return;
    }

    Debug.Log("매칭 서버 연결이 끊겼습니다 : " + args.ErrInfo);
};
```

## ArgumentCase

**LeaveMatchMakingServer로 접속을 종료한 경우**  
ErrInfo.Category : ErrorCode.Success  
ErrInfo.Detail : ErrorCode.DisconnectFromLocal

**같은 계정이 다른 기기나 클라이언트에서 매칭 서버에 접속한 경우**  
먼저 접속해 있던 클라이언트에서 호출됩니다.  
ErrInfo.Category : ErrorCode.DuplicateConnection  
ErrInfo.Detail : ErrorCode.DisconnectFromRemote  
ErrInfo.Reason : Duplicate connection.

**매칭 서버와 95초 이상 통신하지 못한 경우(Poll 함수를 호출하지 않음, 게임이 백그라운드로 전환됨, 네트워크 끊김 등)**  
ErrInfo.Category : ErrorCode.NetworkTimeout  
ErrInfo.Reason : 이유

**서버가 연결을 끊은 경우(서버 점검 등)**  
ErrInfo.Category : ErrorCode.Exception 등 서버가 보낸 에러 코드  
ErrInfo.Detail : ErrorCode.DisconnectFromRemote  
ErrInfo.Reason : 이유

**네트워크 오류로 연결이 끊긴 경우**  
[OnException](/sdk-docs/backend/match/pingpong) 이벤트도 함께 호출됩니다.  
ErrInfo.Category : ErrorCode.Exception  
ErrInfo.Detail : ErrorCode.Exception  
ErrInfo.Reason : 예외 메시지
