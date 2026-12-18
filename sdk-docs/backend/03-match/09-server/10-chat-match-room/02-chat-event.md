---
sidebar_label: "대기방 채팅 메시지 수신 이벤트"
description: "OnMatchMakingRoomChat"
---

# OnMatchMakingRoomChat

public MatchChatEventHandler **OnMatchMakingRoomChat**;

## 전달인자

| Value | Type               | Description                    |
| :---- | :----------------- | :----------------------------- |
| args  | MatchChatEventArgs | 서버가 전달한 채팅 메시지 정보 |

## MatchChatEventArgs

| Value        | Type                                                  | Description                                                  |
| :----------- | :---------------------------------------------------- | :----------------------------------------------------------- |
| ErrInfo      | ErrorCode                                             | 에러 코드                                                    |
| Reason       | string                                                | 에러 이유                                                    |
| From         | [SessionInfo](/03-match/05-argument.md#sessioninfo) | 채팅 메시지를 보낸 세션 정보                                 |
| ChatModeType | MatchChatModeType                                     | 메시지 종류. 대기방 채팅은 항상 `MatchChatModeType.All`입니다. |
| Message      | string                                                | 채팅 메시지                                                  |

## 설명

대기방의 유저가 [ChatToMatchRoom](/03-match/09-server/10-chat-match-room/01-chat-to-match-room.md)으로 보낸 채팅 메시지를 받았을 때 호출되는 이벤트입니다.  
자기 자신이 보낸 메시지를 받을 때도 호출됩니다. 내가 보낸 메시지인지는 `args.From.IsRemote`로 확인합니다. 내가 보낸 메시지이면 `false`입니다.  

- `Backend.Match.GetMySessionId()`는 인게임 서버의 세션 ID를 반환하므로 대기방 채팅에서 나를 구분하는 데 쓸 수 없습니다.  
- 대기방에 들어가기 전이나 대기방에서 퇴장한 뒤에 채팅 메시지를 보내면, 보낸 유저에게만 에러 정보와 함께 호출됩니다.  

> 이벤트를 받으려면 [메시지 송수신 함수](/03-match/08-pingpong.md)를 주기적으로 호출해야 합니다.  

## Example

아래 예제는 받은 대기방 채팅 메시지를 보낸 유저 이름을 붙여 출력합니다. `MatchRoomChat.cs`를 씬의 오브젝트에 추가해 사용합니다.  
대기방 채팅과 게임방 채팅을 함께 화면에 표시하는 예제는 [채팅 예제](/03-match/03-note/06-room-chat.md)를 참고해 주세요.  

```csharp
using BackEnd;
using BackEnd.Tcp;
using UnityEngine;

public sealed class MatchRoomChat : MonoBehaviour
{
    private void OnEnable()
    {
        Backend.Match.OnMatchMakingRoomChat += ReceiveChat;
    }

    private void OnDisable()
    {
        Backend.Match.OnMatchMakingRoomChat -= ReceiveChat;
    }

    private void ReceiveChat(MatchChatEventArgs args)
    {
        if (args.ErrInfo != ErrorCode.Success)
        {
            Debug.LogWarning("대기방 채팅 송신 거절 : " + args.Reason);
            return;
        }

        string sender = args.From.IsRemote ? args.From.NickName : "나";

        Debug.Log($"[대기방] {sender} : {args.Message}");
    }
}
```

## ArgumentCase

**대기방 유저의 메시지를 받은 경우**  
ErrInfo : ErrorCode.Success  
From : 메시지를 보낸 유저의 세션 정보(내가 보낸 메시지이면 IsRemote가 false)  
ChatModeType : MatchChatModeType.All  
Message : 보낸 메시지  

**대기방에 들어가지 않은 상태에서 채팅 메시지를 보낸 경우(보낸 유저에게만 호출됨)**  
ErrInfo : ErrorCode.InvalidOperation  
Reason : Does not joined room.  
Message : 빈 문자열  
