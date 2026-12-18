---
sidebar_label: "매칭 취소 요청"
description: "CancelMatchMaking"
---

# CancelMatchMaking

public void **CancelMatchMaking**();

## 설명

매칭 신청을 취소합니다.  

- **매칭 신청 취소는 방장(대기방을 만든 유저)만** 할 수 있습니다.  
- 취소하면 대기방의 모든 유저에게 [OnMatchMakingResponse](/sdk-docs/backend/match/server/request-match/responses) 이벤트가 `Match_MatchMakingCanceled`로 호출됩니다.  

## Example

```csharp
Backend.Match.CancelMatchMaking();
```

## Exception case

**매칭 서버 접속에 성공하기 전이나 연결이 끊긴 뒤 호출한 경우**  
예외 타입: Exception  
예외 메시지: Not connected.  
