---
sidebar_label: "대기방 채팅 메시지 송신"
description: "ChatToMatchRoom"
---

# ChatToMatchRoom

public void **ChatToMatchRoom**(string **msg**);

## 파라미터

| Value | Type   | Description                                                  |
| :---- | :----- | :----------------------------------------------------------- |
| msg   | string | 보낼 채팅 메시지. UTF-8로 1,024바이트까지 보낼 수 있습니다. |

## 설명

대기방의 유저에게 채팅 메시지를 보냅니다.  
메시지를 받은 클라이언트에서는 [OnMatchMakingRoomChat](/03-match/09-server/10-chat-match-room/02-chat-event.md) 이벤트가 호출됩니다.  

- 대기방에 있는 모든 유저가 메시지를 받습니다. 메시지를 보낸 유저도 자신이 보낸 메시지를 받습니다.  
- 팀을 나누지 않고 대기방 전체에 보냅니다. 게임방 채팅처럼 메시지 종류를 고르는 파라미터는 없습니다.  
- 매칭을 신청해 매칭이 진행되는 중에도 보낼 수 있습니다.  
- 대기방에서 퇴장한 유저에게는 전달되지 않습니다.  
- 대기방에 들어가기 전이나 대기방에서 퇴장한 뒤에 보낸 메시지는 전달되지 않고, 보낸 유저에게 [OnMatchMakingRoomChat](/03-match/09-server/10-chat-match-room/02-chat-event.md)이 에러 정보와 함께 호출됩니다.  
- 채팅 메시지에는 1초 동안 보낼 수 있는 양의 제한이 없고, 메시지 하나의 크기만 제한됩니다. 자세한 내용은 [스로틀링 문서](/03-match/03-note/02-throttling.md#채팅-메시지의-크기-제한)를 참고해 주세요.  
- 매칭이 성사되어 게임방에 입장한 뒤에는 [ChatToGameRoom](/03-match/10-ingame-server/06-send-data/03-chat-to-game-room.md)으로 게임방의 유저에게 채팅 메시지를 보냅니다.  

친구를 대기방에 초대해 채팅하는 전체 예제는 [채팅 예제](/03-match/03-note/06-room-chat.md)를 참고해 주세요.  

## Example

```csharp
public void SendRoomChat(string message)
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

    try
    {
        Backend.Match.ChatToMatchRoom(message);
    }
    catch (Exception e)
    {
        // 매칭 서버에 연결되어 있지 않아 전송되지 않았습니다.
        Debug.LogWarning("대기방 채팅 송신 실패 : " + e.Message);
    }
}
```

## Exception case

**msg가 null인 경우**  
예외 타입: ArgumentNullException  

**msg가 UTF-8로 1,024바이트를 넘는 경우**  
예외 타입: ArgumentException  
예외 메시지: The message can't exceed 1024 bytes in UTF-8.  

**매칭 서버 접속에 성공하기 전이나 연결이 끊긴 뒤 호출한 경우**  
예외 타입: Exception  
예외 메시지: Not connected.  
