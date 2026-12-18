---
sidebar_label: "게임 결과 메시지 전송"
description: "MatchEnd"
---

# MatchEnd

public void **MatchEnd**(MatchGameResult **matchGameResult**);

## 파라미터

| Value           | Type                                                                | Description |
| :-------------- | :------------------------------------------------------------------ | :---------- |
| matchGameResult | [MatchGameResult](/sdk-docs/backend/match/argument#matchgameresult) | 게임의 결과 |

## 설명

게임 결과를 서버로 보냅니다.  
서버가 결과 처리를 완료하면 [**게임 결과 이벤트**](/sdk-docs/backend/match/ingame-server/result/match-game-result)와 [**인게임 서버 접속 종료 이벤트**](/sdk-docs/backend/match/ingame-server/leave-game-server/leave-server-event)가 함께 호출됩니다.  

- 게임 시작 이벤트([OnMatchInGameStart](/sdk-docs/backend/match/ingame-server/match-in-game-start))가 호출된 뒤에 보내야 합니다.  
- 결과에는 [OnSessionListInServer](/sdk-docs/backend/match/ingame-server/join-session/session-list)로 받은 게임방 유저의 세션 ID를 넣습니다. 게임방에 없는 세션 ID를 넣거나 같은 세션 ID를 두 번 넣으면 결과가 거절됩니다.  
- 결과는 한 번만 보내면 됩니다. 같은 결과를 다시 보내면 무시되고, 다른 결과를 다시 보내면 거절됩니다.  
- 결과가 거절되어도 게임은 끝나지 않으며, 게임 결과 이벤트가 `InvalidOperation`으로 호출됩니다.  

### 결과 처리 방법

**뒤끝 콘솔에서 설정한 결과 처리 방법**에 따라 게임 결과를 처리하는 방법이 다릅니다.  

| 결과 처리 방법 | 설명 |
| :------------- | :--- |
| 기본 | 게임방에 입장한 **모든 유저**(연결이 끊긴 유저 포함)가 게임 결과를 보내야 결과가 처리됩니다. |
| 슈퍼 게이머 | **현재 슈퍼 게이머**가 게임 결과를 보내면 결과가 처리됩니다. |

- 한 유저가 결과를 처음 보내면 서버는 15초 동안 나머지 결과를 기다립니다. 15초 안에 필요한 결과가 모이지 않으면 게임은 결과 없이 종료됩니다. 슈퍼 게이머 방식에서도 다른 유저가 먼저 결과를 보내면 15초 안에 슈퍼 게이머가 결과를 보내야 합니다.  
- 서버에 저장되는 결과는 두 방식 모두 결과 처리 시점의 슈퍼 게이머가 보낸 결과입니다. 기본 방식에서도 유저들이 보낸 결과를 서로 비교하지 않으므로, 모든 유저가 같은 결과를 보내도록 구현해 주세요.  
- 슈퍼 게이머 방식에서 슈퍼 게이머가 아닌 유저가 보낸 결과는 저장되지 않습니다. 결과를 보내기 전에 `Backend.Match.IsSuperGamer()`로 자신이 슈퍼 게이머인지 확인할 수 있습니다.  

> 기본 방식에서는 게임 도중 연결이 끊긴 유저가 돌아오지 않으면 그 유저의 결과를 받을 수 없어 결과가 처리되지 않습니다.  

## Example

아래 예제의 세션 ID는 [OnSessionListInServer](/sdk-docs/backend/match/ingame-server/join-session/session-list)의 GameRecords에서 얻은 값입니다.  

### 1:1

```csharp
MatchGameResult matchGameResult = new MatchGameResult();
matchGameResult.m_winners = new List<SessionId>();
matchGameResult.m_losers = new List<SessionId>();

matchGameResult.m_winners.Add(winnerSessionId);
matchGameResult.m_losers.Add(loserSessionId);

Backend.Match.MatchEnd(matchGameResult);
```

### 팀전

```csharp
MatchGameResult matchGameResult = new MatchGameResult();
matchGameResult.m_winners = new List<SessionId>();
matchGameResult.m_losers = new List<SessionId>();

// winnerTeam, loserTeam은 각 팀 유저의 세션 ID 리스트입니다. 순서는 상관없습니다.
foreach (SessionId session in winnerTeam)
{
    matchGameResult.m_winners.Add(session);
}

foreach (SessionId session in loserTeam)
{
    matchGameResult.m_losers.Add(session);
}

Backend.Match.MatchEnd(matchGameResult);
```

### 개인전

```csharp
MatchGameResult matchGameResult = new MatchGameResult();
matchGameResult.m_winners = new List<SessionId>();

// rank는 1등부터 순서대로 담긴 세션 ID 리스트입니다.
foreach (SessionId session in rank)
{
    matchGameResult.m_winners.Add(session);
}

Backend.Match.MatchEnd(matchGameResult);
```

## Exception case

**인게임 서버 접속이 완료되기 전이나 연결이 끊긴 뒤 호출한 경우**  
예외 타입: Exception  
예외 메시지: Not connected.  

**matchGameResult가 null인 경우**  
예외 타입: ArgumentNullException  
