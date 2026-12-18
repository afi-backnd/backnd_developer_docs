---
sidebar_label: "게임방 접속 요청"
description: "JoinGameRoom"
---

# JoinGameRoom

public void **JoinGameRoom**(string **roomToken**);

## 파라미터

| Value     | Type   | Description                                                                    |
| :-------- | :----- | :----------------------------------------------------------------------------- |
| roomToken | string | 입장할 게임방 토큰(OnMatchMakingResponse의 `RoomInfo.m_inGameRoomToken`) |

> 게임방 토큰은 [인게임 서버 접속을 위한 정보 문서](/sdk-docs/backend/match/server/request-match/join-game-server)를 참고해 주세요.  

## 설명

게임방에 접속합니다.  

- [OnSessionJoinInServer](/sdk-docs/backend/match/ingame-server/join-game-server/join-server-event)가 성공으로 호출된 뒤에 호출해야 합니다.  
- 접속 결과는 [OnSessionListInServer](/sdk-docs/backend/match/ingame-server/join-session/session-list)와 [OnMatchInGameAccess](/sdk-docs/backend/match/ingame-server/join-session/join-room-event) 이벤트로 전달됩니다.  
- 첫 유저가 게임방에 접속한 뒤 10초 안에 매칭된 유저가 모두 접속하지 않으면 [게임방이 폐기](/sdk-docs/backend/match/ingame-server/delete-session)됩니다.  
  이 경우 이미 게임방에 접속해 있던 유저들은 인게임 서버와의 접속이 종료됩니다. 샌드박스 모드로 성사된 게임은 모든 유저의 접속을 기다리지 않으므로 폐기되지 않습니다.  
- 재접속한 경우에는 게임방에 자동으로 다시 들어가므로 이 함수를 호출하지 않습니다.  
- **매칭 서버의 대기방과 인게임 서버의 게임방은 서로 다른 방입니다.**  

## Example

```csharp
Backend.Match.JoinGameRoom(roomToken);
```

## Exception case

**인게임 서버 접속이 완료되기 전이나 연결이 끊긴 뒤 호출한 경우**  
예외 타입: Exception  
예외 메시지: Not connected.  

**roomToken이 null인 경우**  
예외 타입: ArgumentNullException  

**roomToken이 UTF-8 기준 1,024바이트를 넘는 경우**  
예외 타입: ArgumentException  
