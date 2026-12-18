---
sidebar_label: "매칭 서버 접속 종료 요청"
description: "LeaveMatchMakingServer"
---

# LeaveMatchMakingServer

public void **LeaveMatchMakingServer**();

## 설명

매칭 서버와의 접속을 종료합니다.  

- 매칭 서버 접속에 성공한 상태에서 호출하면 [OnLeaveMatchMakingServer](/sdk-docs/backend/match/server/left-match-making-sever/left-server-event) 이벤트가 호출됩니다. **이 이벤트가 호출되어야 매칭 서버와의 접속이 종료된 것입니다.**  
- 대기방에 있는 상태에서 접속을 종료하면 대기방에서도 퇴장합니다. 방장이 접속을 종료하면 대기방이 삭제됩니다.  
- JoinMatchMakingServer를 호출한 뒤 서버 인증이 끝나기 전에 호출하면 접속을 취소합니다. 이때는 OnLeaveMatchMakingServer 대신 [OnJoinMatchMakingServer](/sdk-docs/backend/match/server/join-match-making-sever/join-server-event) 이벤트가 `DisconnectFromLocal`로 호출됩니다.  
- 매칭 서버에 접속을 시도한 적이 없거나 이미 접속이 종료된 뒤 호출하면 아무 이벤트도 호출되지 않습니다.  
- 호출한 뒤 바로 JoinMatchMakingServer를 호출해 다시 접속할 수 있습니다.  

## Example

```csharp
Backend.Match.LeaveMatchMakingServer();
```
