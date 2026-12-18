---
sidebar_label: "매칭 신청"
description: "RequestMatchMaking"
---

# RequestMatchMaking

public void **RequestMatchMaking**(MatchType **matchType**, MatchModeType **matchModeType**, string **matchCardIndate**);

## 파라미터

| Value           | Type          | Description                                                                                                                     |
| :-------------- | :------------ | :------------------------------------------------------------------------------------------------------------------------------ |
| matchType       | MatchType     | 신청할 매칭 카드의 매치 타입(Random, Point, MMR)                                                                                                                |
| matchModeType   | MatchModeType | 신청할 매칭 카드의 매치 모드 타입(OneOnOne, Melee, TeamOnTeam)                                                                                                           |
| matchCardIndate | string        | [GetMatchList](/sdk-docs/backend/match/get-list)로 조회한 매칭 카드의 inDate 또는 뒤끝 콘솔에서 확인한 매칭 카드의 inDate |

## 설명

뒤끝 콘솔에서 생성한 매칭을 신청합니다.  

- 대기방에 들어가 있을 때만 신청할 수 있습니다.  
- **매칭 신청은 방장(대기방을 만든 유저)만** 할 수 있습니다.  
- 대기방에 **나만 있으면 1:1, 개인전, 팀전**을 모두 신청할 수 있습니다.  
- 대기방에 **다른 유저와 함께 있으면 팀전**만 신청할 수 있습니다. 이때 대기방 인원은 한 팀 인원(뒤끝 콘솔에서 설정한 매칭 인원의 절반) 이하여야 합니다.  
- 결과는 [OnMatchMakingResponse](/sdk-docs/backend/match/server/request-match/responses) 이벤트로 전달됩니다. 신청이 접수되었다는 결과(`Match_InProgress`)와 매칭 성사 결과(`Success`)는 대기방의 모든 유저에게, 신청이 거절된 결과는 신청한 유저에게 전달됩니다.  
- 매칭을 진행하는 동안에는 대기방에서 퇴장할 수 없고, 초대받은 유저가 수락해 입장할 수도 없습니다.  

## Example

```csharp
// matchCardInDate : GetMatchList로 조회한 매칭 카드의 inDate
Backend.Match.RequestMatchMaking(MatchType.Random, MatchModeType.OneOnOne, matchCardInDate);
```

## Exception case

**matchType이 None이거나 정의되지 않은 값인 경우**  
예외 타입: Exception  
예외 메시지: Invalid MatchType. MatchType: {matchType}

**matchModeType이 None이거나 정의되지 않은 값인 경우**  
예외 타입: Exception  
예외 메시지: Invalid MatchModeType. MatchModeType: {matchModeType}

**matchCardIndate가 null인 경우**  
예외 타입: ArgumentNullException

**matchCardIndate가 UTF-8로 1024바이트를 넘는 경우**  
예외 타입: ArgumentException  
예외 메시지: The matchCardIndate can't exceed 1024 bytes in UTF-8.  

**매칭 서버 접속에 성공하기 전이나 연결이 끊긴 뒤 호출한 경우**  
예외 타입: Exception  
예외 메시지: Not connected.  
