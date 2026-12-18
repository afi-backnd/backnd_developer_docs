---
sidebar_label: "인게임 서버 접속"
description: "인게임 서버 접속"
---

# 인게임 서버 접속

매칭이 성사되면 `OnMatchMakingResponse` 이벤트가 `ErrorCode.Success`로 호출되고, 성사된 매칭의 **MatchCardIndate**와 **RoomInfo**가 함께 전달됩니다.  
RoomInfo에 있는 인게임 서버 주소와 게임방 토큰으로 인게임 서버에 접속하고 게임방에 입장합니다.  

## MatchCardIndate

어떤 매칭 카드로 매칭이 성사되었는지 확인하는 값입니다.  
[GetMatchList](/sdk-docs/backend/match/get-list)로 조회한 매칭 카드 중 inDate가 같은 카드가 성사된 매칭입니다.  

- 혼자 매칭을 신청한 유저는 어떤 매칭 카드로 신청했는지 이미 알고 있습니다.  
- 다른 유저와 함께 매칭을 신청한 경우, 방장이 아닌 유저는 방장이 어떤 매칭 카드로 신청했는지 모를 수 있습니다. 이때 MatchCardIndate로 참여할 게임의 정보를 확인합니다.  

## RoomInfo

접속할 인게임 서버의 주소와 포트, 게임방 토큰, 샌드박스 매칭 여부가 들어 있습니다.  
자세한 설명은 [인자/리턴 클래스 정보 문서](/sdk-docs/backend/match/argument#matchingameroominfo)를 참고해 주세요.  

- `m_inGameServerEndPoint`의 주소와 포트로 [JoinGameServer](/sdk-docs/backend/match/ingame-server/join-game-server/join-server)를 호출해 인게임 서버에 접속합니다.  
- 인게임 서버 접속에 성공하면 `m_inGameRoomToken`으로 [JoinGameRoom](/sdk-docs/backend/match/ingame-server/join-session/join-room)을 호출해 게임방에 입장합니다.  
- `m_enableSandbox`로 [샌드박스 매칭](/sdk-docs/backend/match/using-sandbox) 여부를 확인해 게임 로직을 처리할 수 있습니다.  

인게임 서버에 재접속했을 때도 OnSessionJoinInServer 이벤트가 성공으로 호출되며, 이때 `ErrInfo.Detail`은 `ErrorCode.NetworkOnline`입니다.  
아래 예제는 이 경우를 구분해 처음 접속했을 때만 JoinGameRoom을 호출합니다.  

## Example

```csharp
MatchInGameRoomInfo roomInfo;

void SetMatchMakingEvents()
{
    Backend.Match.OnMatchMakingResponse = (MatchMakingResponseEventArgs args) =>
    {
        if (args.ErrInfo != ErrorCode.Success)
        {
            return;
        }

        roomInfo = args.RoomInfo;

        ErrorInfo errorInfo;

        if (Backend.Match.JoinGameServer(roomInfo.m_inGameServerEndPoint.m_address, roomInfo.m_inGameServerEndPoint.m_port, false, out errorInfo) == false)
        {
            Debug.Log("인게임 서버 연결 실패 : " + errorInfo);
        }
    };

    Backend.Match.OnSessionJoinInServer = (JoinChannelEventArgs args) =>
    {
        if (args.ErrInfo.Category != ErrorCode.Success)
        {
            Debug.Log("인게임 서버 접속 실패 : " + args.ErrInfo);
            return;
        }

        if (args.ErrInfo.Detail == ErrorCode.NetworkOnline)
        {
            Debug.Log("인게임 서버에 다시 연결되었습니다.");
            return;
        }

        Backend.Match.JoinGameRoom(roomInfo.m_inGameRoomToken);
    };
}
```
