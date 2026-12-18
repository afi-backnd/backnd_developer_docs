---
sidebar_label: "샌드박스 매칭(AI 매칭)"
description: "샌드박스 매칭(AI 매칭)"
---

# 샌드박스 매칭(AI 매칭)

뒤끝 콘솔에서 매칭 카드의 샌드박스 모드를 활성화한 경우 사용할 수 있는 기능입니다.  

샌드박스 매칭은 매칭을 신청한 뒤 **샌드박스 전환 시간이 지날 때까지 인원이 모두 모이지 않으면, 그때까지 모인 유저들만으로 매칭을 성사**시키는 모드입니다.  

- 예를 들어 1:1 매칭 카드에서 매칭을 신청한 유저가 1명뿐이면, 샌드박스 전환 시간이 지난 뒤 이 유저만으로 매칭이 성사되어 인게임 서버에 입장할 수 있습니다.  
- 개발사는 모자란 유저 수만큼 AI를 생성해 AI와 함께 게임을 진행할 수 있습니다.  
- 게임이 끝나면 일반 게임과 동일하게 게임 결과를 서버로 보내 게임을 완료합니다.  

## 샌드박스 전환 시간

- 샌드박스 전환 시간은 뒤끝 콘솔에서 매칭 카드를 생성하거나 수정할 때 10초에서 3000초 사이로 설정합니다.  
- 설정한 값은 [GetMatchList](/sdk-docs/backend/match/get-list)의 `transit_to_sandbox_timeout_ms`에서 밀리초 단위로 확인할 수 있습니다.  
- 전환 시간이 지나기 전에 인원이 모두 모이면 일반 매칭으로 성사됩니다.  

## 샌드박스 게임의 매칭

매칭 진행 중 샌드박스 전환 시간이 지나면 매칭 서버가 샌드박스 매칭을 성사시킵니다.  

- 샌드박스 매칭이 성사된 경우 [OnMatchMakingResponse](/sdk-docs/backend/match/server/request-match/responses) 이벤트로 전달되는 `RoomInfo`의 **`m_enableSandbox`가 true**입니다.  
- 인게임 서버의 `OnSessionListInServer` 이벤트로 전달되는 `RoomInfo`의 `m_enableSandbox`로도 확인할 수 있습니다.  

```csharp
Backend.Match.OnMatchMakingResponse += (args) =>
{
    if (args.ErrInfo != ErrorCode.Success)
    {
        return;
    }

    if (args.RoomInfo.m_enableSandbox)
    {
        // 모자란 유저 수만큼 AI 준비
    }
};
```

## 샌드박스 게임의 진행

샌드박스 매칭으로 성사된 게임에서도 이벤트는 일반 매칭과 동일하게 호출됩니다.  

- 샌드박스 게임방에서는 서버가 매칭된 유저 전원의 입장을 기다리지 않습니다. 매칭된 유저가 아직 입장하지 않았더라도 뒤끝 콘솔에서 설정한 매치 시작 대기 시간이 지나면 게임이 시작됩니다.  
- 모자란 유저 수만큼의 AI 생성과 AI 로직은 모두 클라이언트에서 처리해야 합니다.  

## 샌드박스 게임 결과를 인게임 서버로 전송

샌드박스 게임의 결과도 일반 매칭과 동일한 방법으로 보냅니다.  
클라이언트에서 **직접 생성한 AI를 제외한 모든 유저의 게임 결과**를 인게임 서버로 보내야 게임이 정상적으로 종료됩니다.  

- 결과에는 게임방에 입장한 유저의 세션 ID만 넣습니다. 게임방에 없는 세션 ID를 넣으면 서버가 결과를 받지 않고, `OnMatchResult` 이벤트로 `InvalidOperation` 에러 코드가 전달됩니다.  
- 매치 타입(랜덤, 포인트, MMR)과 관계없이 승패와 포인트, MMR 증감이 일반 매칭과 동일하게 적용됩니다.  
- 1:1, 팀전 게임에서는 AI에게 진 유저를 패배 처리할 수 있습니다.  
- 개인전 게임에서는 AI를 제외한 유저들끼리만 순위를 정합니다.  

### 샌드박스 매칭의 MatchGameResult 생성 예제

```csharp
// 1:1. 유저가 AI에게 패배한 경우
MatchGameResult oneGameResult = new MatchGameResult();
oneGameResult.m_winners = new List<SessionId>();
oneGameResult.m_losers = new List<SessionId>();
oneGameResult.m_losers.Add(Backend.Match.GetMySessionId());

// 2:2 팀전. 각 팀에 유저 한 명, AI 한 명씩 있는 경우
MatchGameResult teamGameResult = new MatchGameResult();
teamGameResult.m_winners = teamOneList; // teamOneList에는 1팀 유저 한 명의 세션 ID가 들어 있음
teamGameResult.m_losers = teamTwoList; // teamTwoList에는 2팀 유저 한 명의 세션 ID가 들어 있음

// 4명 개인전. 유저 3명, AI 1명인 경우
MatchGameResult meleeGameResult = new MatchGameResult();
meleeGameResult.m_winners = new List<SessionId>();
meleeGameResult.m_winners.Add(user02SessionId); // 1등
meleeGameResult.m_winners.Add(user03SessionId); // 2등
meleeGameResult.m_winners.Add(user01SessionId); // 3등

Backend.Match.MatchEnd(oneGameResult);
```
