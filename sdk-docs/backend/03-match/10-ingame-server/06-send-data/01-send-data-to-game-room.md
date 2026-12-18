---
sidebar_label: "바이너리 데이터 송신"
description: "SendDataToInGameRoom"
---

# SendDataToInGameRoom

public void **SendDataToInGameRoom**(byte[] **data**);  
public void **SendDataToInGameRoom**(byte[] **data**, int **offset**, int **length**);

## 파라미터

| Value  | Type   | Description                                   |
| :----- | :----- | :-------------------------------------------- |
| data   | byte[] | 보낼 데이터가 담긴 바이트 배열                |
| offset | int    | 바이트 배열에서 데이터를 읽기 시작할 위치     |
| length | int    | 바이트 배열에서 offset부터 읽을 데이터의 길이 |

## 설명

키 입력이나 게임 로직의 결과를 인게임 서버로 보냅니다.  
서버는 받은 데이터를 **현재 게임방에 연결되어 있는 모든 클라이언트에 브로드캐스팅**합니다.  

- 데이터를 보낸 클라이언트도 받습니다.  
- 연결이 끊겨 있는 유저에게는 전달되지 않습니다. 그 유저는 끊긴 동안의 데이터를 재접속한 뒤에도 받을 수 없다고 보고 처리해야 합니다.  
- 게임방에 입장하기 전에 보낸 데이터는 전달되지 않고, [OnMatchRelay](/sdk-docs/backend/match/ingame-server/send-data/recieve-data-from-game-room)가 에러 정보와 함께 호출됩니다.  

> 보낼 데이터를 바이트 배열로 바꾸는 방법은 [패킷 디자인 문서](/sdk-docs/backend/match/note/packet-design)를 참고해 주세요.  

### 송신 제한

한 유저가 1초 동안 보낼 수 있는 데이터의 합은 **10,240바이트**이고, [슈퍼 게이머](/sdk-docs/backend/match/supervisor-and-superuser)는 **30,720바이트**입니다.  
1초 구간 안에서 이 한도를 넘는 데이터를 보내면 그 데이터는 전송되지 않고 예외가 발생합니다. SDK는 이 데이터를 다시 보내지 않습니다. 한 번에 보낼 수 있는 데이터의 크기도 이 한도를 넘을 수 없습니다.  
1초 구간을 세는 기준과 보내지 못한 데이터를 처리하는 방법은 [스로틀링 문서](../../03-note/02-throttling.md)를 참고해 주세요.  

### 연결이 끊겼을 때

- 인게임 서버와 연결되어 있지 않을 때(자동 재접속 중 포함) 호출하면 `Exception("Not connected.")`이 발생합니다. 보내기 전에 `Backend.Match.IsInGameServerConnect()`로 접속 상태를 확인하거나 `try`/`catch`로 예외를 처리해 주세요.  
- SDK는 보내지 못한 데이터를 보관하거나 재접속 뒤 다시 보내지 않습니다. 연결이 끊기기 직전에 보낸 데이터도 서버에 전달되지 않았을 수 있습니다.  
- 잃으면 안 되는 데이터는 재접속 뒤 게임에서 다시 보내 주세요. 처음 보낸 데이터가 이미 서버에 전달되었을 수도 있으므로, 게임에서 정한 고유 번호를 데이터에 넣어 받는 쪽이 같은 데이터를 두 번 처리하지 않게 합니다.  

재접속할 때 데이터가 어떻게 전달되는지는 [재접속할 때의 메시지 처리](/sdk-docs/backend/match/ingame-server/reconnect-game-server/architecture#재접속할-때의-메시지-처리)를 참고해 주세요.  

## Example

```csharp
if (Backend.Match.IsInGameServerConnect() == false)
{
    // 재접속 중이거나 연결이 끊긴 상태입니다.
    return;
}

try
{
    Backend.Match.SendDataToInGameRoom(data);
}
catch (Exception e)
{
    Debug.LogWarning("데이터 송신 실패 : " + e.Message);
}
```

## Exception case

**data가 null인 경우**  
예외 타입: ArgumentNullException  

**offset과 length가 data의 범위를 벗어난 경우**  
예외 타입: ArgumentOutOfRangeException  

**인게임 서버 접속이 완료되기 전이나 연결이 끊긴 뒤(자동 재접속 중 포함) 호출한 경우**  
예외 타입: Exception  
예외 메시지: Not connected.  

**1초 송신 한도를 넘은 경우**  
예외 타입: Exception  
예외 메시지: The Size of user data can't exceed 10240 Bytes In 1 sec (슈퍼 게이머는 30720)  
