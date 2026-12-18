---
sidebar_label: "채팅 메시지 송신"
description: "ChatToGameRoom"
---

# ChatToGameRoom

public void **ChatToGameRoom**(MatchChatModeType **matchChatModeType**, string **message**);

## 파라미터

| Value             | Type              | Description                                                                                   |
| :---------------- | :---------------- | :-------------------------------------------------------------------------------------------- |
| matchChatModeType | MatchChatModeType | 메시지 종류. `MatchChatModeType.All`(전체 메시지) 또는 `MatchChatModeType.Team`(팀 메시지) |
| message           | string            | 보낼 채팅 메시지. UTF-8로 1,024바이트까지 보낼 수 있습니다.                                  |

## 설명

게임방의 유저에게 채팅 메시지를 보냅니다.  
메시지를 받은 클라이언트에서는 [OnMatchChat](/sdk-docs/backend/match/ingame-server/send-data/recieve-from-game-room) 이벤트가 호출됩니다.  

- `MatchChatModeType.All`로 보낸 메시지는 게임방에 연결되어 있는 모든 유저가 받습니다.  
- `MatchChatModeType.Team`으로 보낸 메시지는 보낸 유저와 같은 팀이면서 게임방에 연결되어 있는 유저만 받습니다. 같은 팀은 [MatchUserGameRecord](/sdk-docs/backend/match/argument#matchusergamerecord)의 `m_teamNumber`가 같은 유저입니다.  
- 두 경우 모두 메시지를 보낸 유저도 자신이 보낸 메시지를 받습니다.  
- 연결이 끊겨 있는 유저에게는 전달되지 않습니다. 그 유저는 끊긴 동안 보낸 채팅 메시지를 재접속한 뒤에도 받을 수 없습니다. 자세한 내용은 [재접속할 때의 메시지 처리](/sdk-docs/backend/match/ingame-server/reconnect-game-server/architecture#재접속할-때의-메시지-처리)를 참고해 주세요.  
- 게임방에 입장하기 전에 보낸 메시지는 전달되지 않고, 보낸 유저에게 [OnMatchChat](/sdk-docs/backend/match/ingame-server/send-data/recieve-from-game-room)이 에러 정보와 함께 호출됩니다.  
- 채팅 메시지에는 1초 동안 보낼 수 있는 양의 제한이 없고, 메시지 하나의 크기만 제한됩니다. 자세한 내용은 [스로틀링 문서](../../03-note/02-throttling.md#채팅-메시지의-크기-제한)를 참고해 주세요.  

1:1 룸 게임에 채팅을 붙이는 전체 예제는 [채팅 예제](/03-match/03-note/06-room-chat.md)를 참고해 주세요.  

## Example

```csharp
public void SendChat(string message, bool teamOnly)
{
    if (string.IsNullOrEmpty(message))
    {
        return;
    }

    if (System.Text.Encoding.UTF8.GetByteCount(message) > 1024)
    {
        Debug.LogWarning("채팅 메시지는 UTF-8로 1,024바이트까지 보낼 수 있습니다.");
        return;
    }

    MatchChatModeType mode = teamOnly ? MatchChatModeType.Team : MatchChatModeType.All;

    try
    {
        Backend.Match.ChatToGameRoom(mode, message);
    }
    catch (Exception e)
    {
        // 인게임 서버에 연결되어 있지 않아 전송되지 않았습니다.
        Debug.LogWarning("채팅 송신 실패 : " + e.Message);
    }
}
```

## Exception case

**message가 null인 경우**  
예외 타입: ArgumentNullException  

**message가 UTF-8로 1,024바이트를 넘는 경우**  
예외 타입: ArgumentException  
예외 메시지: The message can't exceed 1024 bytes in UTF-8.  

**인게임 서버 접속이 완료되기 전이나 연결이 끊긴 뒤(자동 재접속 중 포함) 호출한 경우**  
예외 타입: Exception  
예외 메시지: Not connected.  
