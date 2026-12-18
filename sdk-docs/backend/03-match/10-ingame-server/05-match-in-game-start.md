---
sidebar_label: "게임 시작 이벤트"
description: "OnMatchInGameStart"
---

# OnMatchInGameStart

public MatchInGameStartEventHandler **OnMatchInGameStart**;

## 설명

게임방에 모든 유저가 접속해도 게임이 바로 시작되지는 않습니다.  
모든 유저가 게임방에 접속하고 [**뒤끝 콘솔에서 설정한 매치 시작 대기 시간**](/guide/console-guide/backnd-match/basic)이 지나면 모든 유저에게 게임 시작 이벤트가 호출됩니다.  
게임 시작 이벤트가 호출된 뒤부터 게임을 진행합니다.  

- 샌드박스 모드로 성사된 게임은 모든 유저의 접속을 기다리지 않고, 게임방이 만들어진 뒤 매치 시작 대기 시간이 지나면 시작됩니다. 게임이 시작된 뒤에 입장한 유저에게는 입장하자마자 게임 시작 이벤트가 호출됩니다.  
- 뒤끝 콘솔에서 설정한 매치 제한 시간은 게임 시작 이벤트가 호출된 때부터 계산됩니다.  

> 이벤트를 받으려면 [메시지 송수신 함수](/sdk-docs/backend/match/pingpong)를 주기적으로 호출해야 합니다.  

### 재접속했을 때

- 이미 시작된 게임에 [수동 재접속](/sdk-docs/backend/match/ingame-server/reconnect-game-server/reconnect)하면(`JoinGameServer(..., true)`) 재접속 직후 게임 시작 이벤트가 한 번 호출됩니다. 앱을 다시 실행하지 않고 같은 앱에서 수동 재접속한 경우에도 다시 호출됩니다.  
- 자동 재접속 뒤에는 다시 호출되지 않습니다. 다만 연결이 끊기기 직전에 보낸 게임 시작 메시지를 받지 못했다면 재접속 뒤 한 번 호출될 수 있습니다.  

게임 시작 처리는 여러 번 호출되어도 문제없도록 만들어 주세요. 이미 게임이 진행 중이면 처음부터 다시 시작하지 말고, 현재 게임 상태를 다시 받는 흐름으로 이어지게 합니다. 자세한 방법은 [재접속할 때의 메시지 처리](/sdk-docs/backend/match/ingame-server/reconnect-game-server/architecture#재접속할-때의-메시지-처리)를 참고해 주세요.  

### 게임 시작

뒤끝매치의 게임 시작 이벤트는 모든 유저의 데이터를 브로드캐스팅할 준비가 되었다는 뜻입니다.  
게임 시작 이벤트가 호출된 뒤 데이터 동기화, 유저 간 로딩 상황 공유 등 게임에 필요한 준비를 진행합니다.  
준비가 끝난 뒤 실제 게임을 시작하는 메시지는 클라이언트에서 따로 만들어 보내는 것을 권장합니다.  

## Example

```csharp
bool isGameStarted = false;

Backend.Match.OnMatchInGameStart = () =>
{
    if (isGameStarted)
    {
        // 이미 진행 중인 게임입니다. 현재 게임 상태를 다시 받습니다.
        return;
    }

    isGameStarted = true;
    // 게임 데이터 동기화를 시작합니다.
};
```
