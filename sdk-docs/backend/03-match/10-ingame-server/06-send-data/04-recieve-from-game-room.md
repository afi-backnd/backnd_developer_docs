---
sidebar_label: "채팅 메시지 수신 이벤트"
description: "OnMatchChat"
---

# OnMatchChat

public MatchChatEventHandler **OnMatchChat**;

## 전달인자

| Value | Type               | Description                        |
| :---- | :----------------- | :--------------------------------- |
| args  | MatchChatEventArgs | 서버가 전달한 채팅 메시지 정보     |

## MatchChatEventArgs

| Value        | Type                                                        | Description                                                                                       |
| :----------- | :---------------------------------------------------------- | :------------------------------------------------------------------------------------------------ |
| ErrInfo      | ErrorCode                                                   | 에러 코드                                                                                         |
| Reason       | string                                                      | 에러 이유                                                                                         |
| From         | [SessionInfo](/sdk-docs/backend/match/argument#sessioninfo) | 채팅 메시지를 보낸 세션 정보                                                                      |
| ChatModeType | MatchChatModeType                                           | 보낸 유저가 지정한 메시지 종류. `MatchChatModeType.All`(전체) 또는 `MatchChatModeType.Team`(팀) |
| Message      | string                                                      | 채팅 메시지                                                                                       |

## 설명

게임방의 유저가 [ChatToGameRoom](/sdk-docs/backend/match/ingame-server/send-data/chat-to-game-room)으로 보낸 채팅 메시지를 받았을 때 호출되는 이벤트입니다.  
자기 자신이 보낸 메시지를 받을 때도 호출됩니다. 내가 보낸 메시지인지는 `args.From.SessionId`와 `Backend.Match.GetMySessionId()`를 비교해 확인합니다.  

팀 메시지(`ChatModeType`이 `MatchChatModeType.Team`)는 보낸 유저와 같은 팀이면서 게임방에 연결되어 있는 유저에게만 전달됩니다. 받은 팀 메시지는 같은 팀이 보낸 메시지이므로 따로 거르지 않아도 됩니다.  

연결이 끊겨 있던 동안 다른 유저가 보낸 채팅 메시지는 재접속한 뒤에도 받을 수 없습니다. 자세한 내용은 [재접속할 때의 메시지 처리](/sdk-docs/backend/match/ingame-server/reconnect-game-server/architecture#재접속할-때의-메시지-처리)를 참고해 주세요.  

> 이벤트를 받으려면 [메시지 송수신 함수](/sdk-docs/backend/match/pingpong)를 주기적으로 호출해야 합니다.  

## Example

아래 예제는 받은 채팅 메시지를 종류와 보낸 유저 이름을 붙여 출력합니다. `GameRoomChat.cs`를 씬의 오브젝트에 추가해 사용합니다.  
대기방 채팅과 게임방 채팅을 함께 화면에 표시하는 예제는 [채팅 예제](/03-match/03-note/06-room-chat.md)를 참고해 주세요.  

```csharp
using BackEnd;
using BackEnd.Tcp;
using UnityEngine;

public sealed class GameRoomChat : MonoBehaviour
{
    private void OnEnable()
    {
        Backend.Match.OnMatchChat += ReceiveChat;
    }

    private void OnDisable()
    {
        Backend.Match.OnMatchChat -= ReceiveChat;
    }

    private void ReceiveChat(MatchChatEventArgs args)
    {
        if (args.ErrInfo != ErrorCode.Success)
        {
            Debug.LogWarning("채팅 송신 거절 : " + args.Reason);
            return;
        }

        bool isMine = args.From.SessionId == Backend.Match.GetMySessionId();
        string channel = args.ChatModeType == MatchChatModeType.Team ? "[팀]" : "[전체]";
        string sender = isMine ? "나" : args.From.NickName;

        Debug.Log($"{channel} {sender} : {args.Message}");
    }
}
```

## ArgumentCase

**전체 메시지를 받은 경우**  
ErrInfo : ErrorCode.Success  
From : 메시지를 보낸 유저의 세션 정보  
ChatModeType : MatchChatModeType.All  
Message : 보낸 메시지  

**팀 메시지를 받은 경우(같은 팀 유저에게만 호출됨)**  
ErrInfo : ErrorCode.Success  
From : 메시지를 보낸 유저의 세션 정보  
ChatModeType : MatchChatModeType.Team  
Message : 보낸 메시지  

**게임방에 입장하기 전에 채팅 메시지를 보낸 경우(보낸 유저에게만 호출됨)**  
ErrInfo : ErrorCode.InvalidOperation  
Reason : Does not joined room.  
Message : 빈 문자열  
