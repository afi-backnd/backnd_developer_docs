---
sidebar_label: "재접속 가능 여부 확인"
description: "IsGameRoomActivate"
---

# IsGameRoomActivate

public BackendReturnObject **IsGameRoomActivate**();  
public void **IsGameRoomActivate**(Backend.BackendCallback **callback**);

## 설명

유저가 진행 중이던 게임이 있는지 확인하는 함수입니다.  
재접속할 수 있는 게임이 있으면 그 게임의 인게임 서버 주소, 포트, 매치 타입, 매치 모드 타입, 게임방 토큰이 리턴됩니다.  
리턴된 서버 주소와 포트로 [재접속을 요청](/sdk-docs/backend/match/ingame-server/reconnect-game-server/reconnect)할 수 있습니다.  

- 매치 제한 시간 초과 등으로 결과 없이 끝난 게임은 끝난 뒤에도 일정 시간 동안 진행 중인 게임으로 리턴될 수 있습니다. 이 게임에 재접속을 요청하면 [OnSessionJoinInServer](/sdk-docs/backend/match/ingame-server/join-game-server/join-server-event)가 `AuthenticationFailed`로 호출됩니다.  

## Example

### 동기

```csharp
var bro = Backend.Match.IsGameRoomActivate();
```

### 비동기

```csharp
Backend.Match.IsGameRoomActivate((callback) =>
{
    // 이후 처리
});
```

### SendQueue

```csharp
SendQueue.Enqueue(Backend.Match.IsGameRoomActivate, (callback) =>
{
    // 이후 처리
});
```

## ReturnCase

### Success cases

**재접속 가능한 게임이 있을 때**  
statusCode : 200  
ReturnValue : GetReturnValuetoJSON 참조

### Error cases

**재접속 가능한 게임이 없을 때**  
statusCode : 404  
ErrorCode : NotFoundError  
Message : room token을 찾을 수 없을 때

## GetReturnValuetoJSON

```json
{
    "roomToken": "게임방 토큰",
    "serverPort": 50001,
    "serverPublicHostName": "인게임 서버 주소",
    "matchModeType": 1,
    "matchType": 1,
    "enable_sandbox_mode": false,
    "match_card_inDate": "2026-12-07T23:37:31.423Z"
}
```

| Key | Type | Description |
| :--- | :--- | :--- |
| roomToken | string | 게임방 토큰 |
| serverPort | number | 인게임 서버 포트 |
| serverPublicHostName | string | 인게임 서버 주소 |
| matchModeType | number | 매치 모드 타입. byte로 바꾼 뒤 MatchModeType으로 타입캐스팅해 사용합니다. |
| matchType | number | 매치 타입. byte로 바꾼 뒤 MatchType으로 타입캐스팅해 사용합니다. |
| enable_sandbox_mode | bool | 성사된 매칭의 샌드박스 모드 여부 |
| match_card_inDate | string | 성사된 매칭의 매칭 카드 inDate |

```csharp
var roomInfo = bro.GetReturnValuetoJSON();
var matchType = (MatchType)byte.Parse(roomInfo["matchType"].ToString());
var matchModeType = (MatchModeType)byte.Parse(roomInfo["matchModeType"].ToString());
```
