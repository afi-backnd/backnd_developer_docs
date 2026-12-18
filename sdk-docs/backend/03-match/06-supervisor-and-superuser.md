---
sidebar_label: "방장 & 슈퍼 게이머"
description: "방장"
---

# 방장

방장은 매칭 서버에서 [대기방을 생성](/sdk-docs/backend/match/server/create-match-room/create-room)한 유저입니다.  
방장 권한은 다른 유저에게 넘겨줄 수 없습니다.  
아래 기능은 방장만 사용할 수 있습니다. 방장이 아닌 유저가 호출하면 각 기능의 이벤트로 `InvalidOperation` 에러 코드가 전달됩니다.  

- [매칭 신청](/sdk-docs/backend/match/server/request-match/request-match)
- [매칭 신청 취소](/sdk-docs/backend/match/server/request-match/cancel-match)
- [유저 강퇴](/sdk-docs/backend/match/server/kick-match-room/kick-user)

방장이 대기방에서 나가면 대기방이 삭제되고, 대기방에 있던 다른 유저에게는 [대기방 삭제 이벤트](/sdk-docs/backend/match/server/leave-match-room/delete-room-event)가 호출됩니다.  

# 슈퍼 게이머

매칭이 성사되면 서버는 매칭된 유저 중 1명을 게임방의 슈퍼 게이머로 지정합니다. 슈퍼 게이머는 서버가 지정한 게임방의 방장 역할입니다.  

- 슈퍼 게이머는 대기방에서의 방장 여부와 관계없이 지정됩니다.  
- 결과 처리 방법이 '슈퍼 게이머'인 매칭 카드에서는 슈퍼 게이머가 보낸 결과로 게임 결과가 처리됩니다. 자세한 내용은 [게임 결과](/sdk-docs/backend/match/ingame-server/result/match-result) 문서를 참고해 주세요.  
- 슈퍼 게이머는 1초에 30,720바이트까지 데이터를 보낼 수 있습니다. 일반 유저는 10,240바이트입니다. 슈퍼 게이머가 바뀌면 SDK가 슈퍼 게이머 변경 메시지를 처리한 때 한도도 바뀌며, 이 시점은 `OnChangeSuperGamer` 이벤트가 호출되기 전일 수 있습니다. 자세한 내용은 [스로틀링](./03-note/02-throttling.md#슈퍼-게이머가-바뀔-때) 문서를 참고해 주세요.  

## 슈퍼 게이머 확인

- `Backend.Match.IsSuperGamer()`로 내가 현재 슈퍼 게이머인지 확인할 수 있습니다. 인게임 서버에 재접속한 뒤에도 현재 상태를 리턴합니다.  
- `OnSessionListInServer`, `OnMatchInGameAccess` 이벤트로 전달되는 [MatchUserGameRecord](/sdk-docs/backend/match/argument#matchusergamerecord)의 `m_isSuperGamer`로 각 유저의 슈퍼 게이머 여부를 확인할 수 있습니다.  

```csharp
if (Backend.Match.IsSuperGamer())
{
    // 슈퍼 게이머만 처리할 게임 로직
}
```

## 슈퍼 게이머 변경

- 슈퍼 게이머의 연결이 끊기면 서버는 게임방에 연결되어 있는 유저 중 가장 먼저 게임방에 입장한 유저를 새 슈퍼 게이머로 지정합니다. 연결되어 있는 모든 유저에게 [슈퍼 게이머 변경 이벤트](/sdk-docs/backend/match/ingame-server/change-super-gamer)(`OnChangeSuperGamer`)가 호출됩니다.  
- 이전 슈퍼 게이머가 재접속해도 슈퍼 게이머는 이전 유저로 돌아가지 않습니다.  
- 게임방의 모든 유저의 연결이 끊긴 동안에는 슈퍼 게이머가 바뀌지 않습니다. 이후 다른 유저가 슈퍼 게이머보다 먼저 재접속하면 그 유저가 새 슈퍼 게이머가 됩니다.  
- 재접속한 유저가 여전히 슈퍼 게이머인 경우, 그 유저에게 `OnChangeSuperGamer` 이벤트가 한 번 더 호출됩니다. 이때 이전 슈퍼 게이머와 새 슈퍼 게이머는 같은 유저입니다.  
