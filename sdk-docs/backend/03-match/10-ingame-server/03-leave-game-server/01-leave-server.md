---
sidebar_label: "인게임 서버 접속 종료 요청"
description: "LeaveGameServer"
---

# LeaveGameServer

public void **LeaveGameServer**();

## 설명

인게임 서버와의 접속을 종료합니다.  

- 게임이 종료되면 이 함수를 호출하지 않아도 **인게임 서버와의 접속이 자동으로 종료**됩니다.  
- 이 함수로 접속을 종료하면 SDK는 자동 재접속을 시도하지 않습니다.  
- 게임 도중에 호출하면 게임방에서 나가는 것이 아니라 연결만 끊깁니다. 다른 유저에게는 [OnSessionOffline](/sdk-docs/backend/match/ingame-server/session-offline)이 호출되고, 게임이 끝나기 전에는 [수동 재접속](/sdk-docs/backend/match/ingame-server/reconnect-game-server/reconnect)으로 같은 게임방에 다시 들어갈 수 있습니다.  
- 인게임 서버 접속이 완료되기 전에 호출하면 접속 시도가 취소되고 [OnSessionJoinInServer](/sdk-docs/backend/match/ingame-server/join-game-server/join-server-event)가 `DisconnectFromLocal`로 호출됩니다. 접속이 완료된 뒤에 호출하면 [OnLeaveInGameServer](/sdk-docs/backend/match/ingame-server/leave-game-server/leave-server-event)가 `Success`로 호출됩니다.  

## Example

```csharp
Backend.Match.LeaveGameServer();
```
