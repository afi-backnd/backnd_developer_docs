---
sidebar_label: "대기방 퇴장 요청"
description: "LeaveMatchRoom"
---

# LeaveMatchRoom

public void **LeaveMatchRoom**();

## 설명

대기방에서 퇴장합니다.  

- 퇴장하면 나를 포함한 대기방의 모든 유저에게 [OnMatchMakingRoomLeave](/sdk-docs/backend/match/server/leave-match-room/leave-room-event) 이벤트가 호출됩니다.  
- 매칭을 진행하는 중에는 퇴장할 수 없습니다. 이때는 [OnMatchMakingResponse](/sdk-docs/backend/match/server/request-match/responses) 이벤트가 `InvalidOperation`으로 호출됩니다. 방장이 매칭을 취소한 뒤 퇴장해 주세요.  
- 방장이 대기방에서 퇴장하면 대기방이 삭제됩니다.  
  > 대기방이 삭제되면 대기방에 있던 모든 유저가 대기방에서 퇴장하고, [OnMatchMakingRoomDestory](/sdk-docs/backend/match/server/leave-match-room/delete-room-event) 이벤트가 호출됩니다.  

## Example

```csharp
Backend.Match.LeaveMatchRoom();
```

## Exception case

**매칭 서버 접속에 성공하기 전이나 연결이 끊긴 뒤 호출한 경우**  
예외 타입: Exception  
예외 메시지: Not connected  
