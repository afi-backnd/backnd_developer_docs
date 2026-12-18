---
sidebar_label: "재접속 구조"
description: "재접속 정의"
---

# 재접속 구조

뒤끝매치에서 재접속은 게임방에 참여하던 중 비정상적인 이유로 인게임 서버와 연결이 끊겼을 때 같은 게임방에 다시 접속하는 것을 말합니다.  

![image](https://developer.thebackend.io/static/img/unity/matchMake/3-3.png)

아래와 같은 상황에서 인게임 서버와 연결이 끊길 수 있습니다.  

- 통신 상태 불량, 네트워크 전환 등으로 연결이 끊긴 경우
- 서버가 20초 동안 클라이언트의 핑을 받지 못한 경우. SDK는 [Poll](/sdk-docs/backend/match/pingpong)이 호출될 때 3초마다 서버로 핑을 보냅니다. 앱이 백그라운드로 전환되는 등의 이유로 Poll 호출이 20초 넘게 멈추면 서버가 연결을 끊습니다.  
- 클라이언트가 95초 동안 서버의 응답을 받지 못한 경우. 네트워크가 오류 없이 응답만 멈추면 SDK가 연결이 끊긴 것을 알아채기까지 최대 95초가 걸립니다.  
- 게임 도중 클라이언트가 비정상적으로 종료되거나 유저가 클라이언트를 강제로 종료한 경우

연결이 끊기면 같은 게임방의 다른 유저에게 [OnSessionOffline](/sdk-docs/backend/match/ingame-server/session-offline)이 호출됩니다.  
서버는 게임이 끝나기 전까지 연결이 끊긴 유저를 게임방에 남겨 둡니다. 상황에 따라 SDK가 자동으로 재접속하거나, 게임에서 수동으로 재접속할 수 있습니다.  

## SDK에서 자동으로 재접속을 시도하는 경우

인게임 서버 접속이 완료된 뒤 네트워크 오류로 연결이 끊기면 **SDK가 같은 서버에 자동으로 재접속을 시도**합니다.  
서버가 연결을 끊은 경우, 연결이 강제로 끊긴(RST) 경우, 암호화 연결(TLS) 오류가 발생한 경우, 95초 동안 응답이 없는 경우가 모두 해당합니다.  

- 연결이 끊긴 것을 감지하면 자기 자신에게 [OnSessionOffline](/sdk-docs/backend/match/ingame-server/session-offline)이 한 번 호출됩니다.  
- 재접속은 1초, 2초, 4초, 8초…로 간격을 늘리며, 연결이 끊긴 것을 감지한 때부터 **175초 동안** 시도합니다. 재접속은 Poll에서 처리되므로 재접속 중에도 Poll을 계속 호출해야 합니다.  
- 재접속에 성공하면 [OnSessionJoinInServer](/sdk-docs/backend/match/ingame-server/join-game-server/join-server-event)가 `ErrInfo.Detail : ErrorCode.NetworkOnline`으로 호출됩니다. 성공한 뒤 다시 연결이 끊기면 1초 간격부터 다시 시도합니다.  
- 2026년 12월 라이브 인게임 서버 시험에서는 클라이언트의 연결을 끊은 뒤 재접속 성공 이벤트가 호출되기까지 약 1.1~1.3초가 걸렸습니다. 서울의 Wi-Fi 환경에서 12번 시험했고, 모두 첫 시도에 재접속했습니다.  
- 175초 안에 재접속하지 못하면 [OnLeaveInGameServer](/sdk-docs/backend/match/ingame-server/leave-game-server/leave-server-event)가 `Fail To Reconnect`로 호출됩니다. 게임이 아직 진행 중이면 아래의 수동 재접속으로 다시 들어갈 수 있습니다.  
- 재접속 중에는 `Backend.Match.IsInGameServerConnect()`가 false이고, [SendDataToInGameRoom](/sdk-docs/backend/match/ingame-server/send-data/send-data-to-game-room) 같은 송신 함수를 호출하면 `Exception("Not connected.")`이 발생합니다.  

아래 경우에는 SDK가 자동 재접속을 시도하지 않고 바로 [OnLeaveInGameServer](/sdk-docs/backend/match/ingame-server/leave-game-server/leave-server-event)를 호출합니다.  

- 서버가 접속 종료 메시지를 보내고 연결을 끊은 경우(게임 종료, 같은 계정의 다른 연결이 게임방에 접속한 경우 등)
- [LeaveGameServer](/sdk-docs/backend/match/ingame-server/leave-game-server/leave-server)로 직접 접속을 종료한 경우
- 서버에서 받은 데이터를 처리하지 못한 경우

## 수동으로 재접속을 시도하는 경우

클라이언트를 종료한 뒤 다시 게임을 시작한 경우나 자동 재접속에 실패한 경우에는 수동으로 재접속할 수 있습니다.  

1. [IsGameRoomActivate](/sdk-docs/backend/match/ingame-server/reconnect-game-server/is-game-active)로 진행 중인 게임이 있는지 확인합니다.  
2. 진행 중인 게임이 있으면 리턴된 서버 주소와 포트로 [JoinGameServer](/sdk-docs/backend/match/ingame-server/reconnect-game-server/reconnect)를 호출합니다. 이때 isReconnect에 true를 넣습니다.  

서버는 게임이 진행되는 동안 연결이 끊긴 유저를 최대 1시간까지 게임방에 남겨 둡니다. 수동 재접속은 SDK의 자동 재접속 한도(175초)와 관계없이 이 시간 안에 할 수 있습니다.  

## 재접속할 때의 메시지 처리

### 전달되지 않거나 늦게 도착하는 메시지

- 연결이 끊긴 동안 다른 유저가 보낸 데이터와 채팅 메시지는 재접속해도 받지 못합니다. 자동 재접속과 수동 재접속 모두 같습니다.  
- 연결이 끊기기 직전에 보낸 메시지는 서버에 전달되지 않았을 수 있습니다. SDK는 보내지 못한 메시지를 다시 보내지 않습니다.  
- 자동 재접속에서는 연결이 끊기기 직전에 오가던 메시지 일부가 재접속 직후에 늦게 [OnMatchRelay](/sdk-docs/backend/match/ingame-server/send-data/recieve-data-from-game-room)나 [OnMatchChat](/sdk-docs/backend/match/ingame-server/send-data/recieve-from-game-room)으로 도착할 수 있습니다. 자기가 보낸 메시지가 되돌아온 것도 포함됩니다.  
  - 이 메시지는 재접속에 걸린 시간만큼 늦게 도착합니다.  
  - 자기 재접속 성공 이벤트(OnSessionJoinInServer, `Reason : Reconnect Success`)보다 먼저 올 수도 있고 나중에 올 수도 있습니다.  
  - 같은 메시지가 두 번 전달되지는 않습니다.  
  - 연결이 끊긴 시간이 길거나 그동안 오간 메시지가 많으면 이런 메시지도 오지 않을 수 있습니다.  
- 서버가 연결이 끊긴 것을 확인하기 전에 재접속이 완료된 경우(모바일 네트워크 전환 등)에는 끊긴 동안의 메시지 일부도 이렇게 늦게 도착할 수 있습니다. 모든 메시지를 다시 받는 것은 아닙니다. 이때 다른 유저에게는 OnSessionOffline 없이 [OnSessionOnline](/sdk-docs/backend/match/ingame-server/reconnect-game-server/reconnect-success)만 호출됩니다.  
- 수동 재접속은 새 연결로 게임방에 들어가므로 늦게 도착하는 메시지도 없습니다.  

### 게임에서 할 일

- 재접속은 그사이 게임 상태를 잃었다는 신호로 다룹니다.  
- 다른 유저의 OnSessionOnline을 받으면 슈퍼 게이머(또는 게임에서 정한 기준 클라이언트)가 현재 게임 상태를 틱이나 버전을 붙인 스냅샷으로 게임방에 다시 보냅니다. 데이터는 게임방의 모든 유저에게 전달되므로, 메시지 종류를 구분해 이미 최신 상태인 유저는 스냅샷을 무시하게 합니다.  
- 모든 게임 메시지에 게임에서 정한 틱이나 버전을 넣습니다. 재접속한 쪽은 이벤트가 호출된 순서로 판단하지 않고, 받은 스냅샷보다 오래된 메시지를 버립니다. 스냅샷보다 먼저 도착한 메시지도 스냅샷을 받은 뒤 틱이나 버전을 비교해 버립니다.  
- 수동 재접속 뒤에도 같은 방식으로 스냅샷을 다시 받습니다.  
- 잃으면 안 되는 메시지는 재접속 뒤 게임에서 다시 보내고, 고유 번호를 넣어 받는 쪽이 같은 메시지를 두 번 처리하지 않게 합니다. 자세한 내용은 [바이너리 데이터 송신](/sdk-docs/backend/match/ingame-server/send-data/send-data-to-game-room) 문서를 참고해 주세요.  

아래 예제는 메시지 앞부분에 1바이트 메시지 종류와 4바이트 틱을 넣는 방식입니다. `MakeSnapshot`, `ApplySnapshot`, `ApplyInput`은 게임에서 구현하는 함수입니다.  
늦게 도착하는 메시지는 재접속 성공 이벤트보다 먼저 올 수 있으므로, 자기 연결이 끊긴 것을 알리는 `OnSessionOffline`을 받은 때부터 메시지를 보관합니다. 앱을 다시 실행해 수동 재접속할 때는 `JoinGameServer(..., true)`를 호출하기 전에 `waitingSnapshot`을 `true`로 설정합니다.  

```csharp
const byte MESSAGE_SNAPSHOT = 1;

int currentTick = 0;          // 게임이 진행되면서 올리는 틱
int snapshotTick = -1;        // 마지막으로 적용한 스냅샷의 틱
bool waitingSnapshot = false; // 재접속 뒤 스냅샷을 기다리는 중인지 여부
List<byte[]> pendingMessages = new List<byte[]>();

void RegisterReconnectHandlers()
{
    Backend.Match.OnSessionOffline = (MatchInGameSessionEventArgs args) =>
    {
        if (args.GameRecord.m_sessionId != Backend.Match.GetMySessionId())
        {
            return;
        }

        // 내 연결이 끊겼습니다. 지금부터 받는 메시지는 스냅샷을 받을 때까지 보관합니다.
        waitingSnapshot = true;
    };

    Backend.Match.OnSessionJoinInServer += (args) =>
    {
        if (args.ErrInfo.Category != ErrorCode.Success || args.ErrInfo.Detail != ErrorCode.NetworkOnline)
        {
            return;
        }

        // 재접속에 성공했습니다. 슈퍼 게이머는 스냅샷을 보내는 쪽이므로 더 기다리지 않습니다.
        if (waitingSnapshot && Backend.Match.IsSuperGamer())
        {
            FinishWaitingSnapshot();
        }
    };

    Backend.Match.OnChangeSuperGamer = (MatchInGameChangeSuperGamerEventArgs args) =>
    {
        // 스냅샷을 기다리던 중에 자신이 슈퍼 게이머가 되면 더 기다리지 않습니다.
        if (waitingSnapshot && Backend.Match.IsSuperGamer())
        {
            FinishWaitingSnapshot();
        }
    };

    Backend.Match.OnSessionOnline = (MatchInGameSessionEventArgs args) =>
    {
        // 다른 유저가 재접속하면 슈퍼 게이머가 현재 게임 상태를 다시 보냅니다.
        if (Backend.Match.IsSuperGamer())
        {
            Backend.Match.SendDataToInGameRoom(MakeSnapshot(currentTick));
        }
    };

    Backend.Match.OnMatchRelay = (MatchRelayEventArgs args) =>
    {
        if (args.ErrInfo != ErrorCode.Success)
        {
            return;
        }

        byte[] data = args.BinaryUserData;

        if (data[0] == MESSAGE_SNAPSHOT)
        {
            if (waitingSnapshot == false)
            {
                // 이미 최신 상태이면 스냅샷을 무시합니다.
                return;
            }

            snapshotTick = BitConverter.ToInt32(data, 1);
            ApplySnapshot(data);
            FinishWaitingSnapshot();
            return;
        }

        if (waitingSnapshot)
        {
            // 스냅샷을 받기 전에 도착한 메시지는 보관했다가 스냅샷을 받은 뒤 처리합니다.
            pendingMessages.Add(data);
            return;
        }

        HandleMessage(data);
    };
}

void FinishWaitingSnapshot()
{
    waitingSnapshot = false;

    foreach (byte[] pending in pendingMessages)
    {
        HandleMessage(pending);
    }

    pendingMessages.Clear();
}

void HandleMessage(byte[] data)
{
    int tick = BitConverter.ToInt32(data, 1);

    if (tick <= snapshotTick)
    {
        // 스냅샷보다 오래된 메시지는 버립니다.
        return;
    }

    ApplyInput(data);
}
```

이 예제는 스냅샷을 보내 줄 상대가 접속해 있다고 가정합니다. 상대도 연결이 끊겨 스냅샷이 오지 않는 경우까지 처리하는 전체 코드는 [1:1 룸 게임 예제의 재접속 후 위치 다시 맞추기](../../03-note/05-room-game-example.md#재접속-후-위치-다시-맞추기)를 참고해 주세요.  

## 재접속할 수 없는 경우

- 게임이 종료된 뒤에는 그 게임에 재접속할 수 없습니다. 결과 처리가 끝났거나, 매치 제한 시간이 지났거나, 게임방이 폐기된 경우가 해당합니다.  
  다른 유저가 게임 결과 메시지를 보냈더라도 결과 처리가 끝나 게임이 종료되기 전이면 재접속할 수 있습니다.  
- 연결이 끊긴 지 1시간이 지나면 게임방에서 나간 것으로 처리되어 재접속할 수 없습니다.  
- 연결이 끊긴 상태에서 새 매칭을 신청해도 이전 게임이 패배로 처리되지는 않으며, 이전 게임은 남은 유저들끼리 계속 진행됩니다. 새로 성사된 게임에 입장한 뒤에는 재접속하면 새 게임으로 연결됩니다.  
