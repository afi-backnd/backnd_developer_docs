---
sidebar_label: "패킷 디자인"
description: "패킷 디자인"
---

# 패킷 디자인

## 바이너리 데이터

뒤끝매치의 인게임 서버에서는 바이트 배열(`byte[]`) 형태의 데이터를 주고받습니다.  
보낼 데이터를 바이트 배열로 바꾸는(직렬화) 기능과 받은 바이트 배열을 다시 데이터로 바꾸는(역직렬화) 기능은 뒤끝에서 제공하지 않으므로, 개발사가 원하는 방식을 선택해 사용합니다.  

- 데이터는 [SendDataToInGameRoom](/sdk-docs/backend/match/ingame-server/send-data/send-data-to-game-room) 함수로 보내고, `OnMatchRelay` 이벤트의 `BinaryUserData`로 받습니다.  
- 1초에 보낼 수 있는 데이터 양이 제한되어 있습니다. 자주 보내는 데이터일수록 크기를 줄여 주세요. 제한량은 [스로틀링](./02-throttling.md) 문서를 참고해 주세요.  
- 한 틱에 보낼 위치·애니메이션·이벤트는 메시지 하나로 묶어 보냅니다. 메시지마다 헤더가 붙고 받는 쪽의 `OnMatchRelay`도 메시지마다 호출되므로, 작은 메시지를 여러 번 보내기보다 하나로 묶는 편이 네트워크 사용량과 처리 부담이 적습니다.  

서로 다른 종류의 메시지를 주고받을 때는 첫 1바이트에 메시지 종류를 넣고, 수신한 쪽에서 종류에 맞게 나머지 데이터를 읽습니다. [위치 동기화 예제](/sdk-docs/backend/match/note/dead-reckoning)에서는 1은 이동, 2는 게임방 전체 상태로 구분합니다. 메시지마다 보낸 유저의 순번도 넣어 이미 적용한 상태보다 오래된 메시지는 무시합니다.

## JSON 활용하기

JSON을 활용하면 데이터를 쉽게 직렬화/역직렬화할 수 있습니다.  

- 사용 방법이 간단합니다.  
- 원본 데이터보다 직렬화한 데이터의 크기가 커집니다.  

아래 예제는 이동 메시지만 JSON으로 주고받습니다. `JsonMoveExample.cs`를 캐릭터에 추가하고 게임 시작 후 `SendPosition`을 호출합니다. 매 프레임 `Backend.Match.Poll()`을 호출하는 오브젝트는 씬에 하나만 둡니다. [바이너리 방식의 룸 게임 예제](./05-room-game-example.md)와는 메시지 형식이 다르므로 따로 실행합니다.

```csharp
using System;
using System.Collections.Generic;
using System.Text;
using BackEnd;
using BackEnd.Tcp;
using UnityEngine;

public sealed class JsonMoveExample : MonoBehaviour
{
    [Serializable]
    private class MoveMessage
    {
        public uint sequence;
        public float x;
        public float y;
    }

    private readonly MoveMessage mMove = new MoveMessage();
    private readonly Dictionary<SessionId, uint> mReceived = new Dictionary<SessionId, uint>();

    private void OnEnable()
    {
        Backend.Match.OnMatchRelay += Receive;
    }

    private void OnDisable()
    {
        Backend.Match.OnMatchRelay -= Receive;
    }

    public void SendPosition()
    {
        if (!Backend.Match.IsInGameServerConnect())
        {
            return;
        }

        mMove.sequence++;
        mMove.x = transform.position.x;
        mMove.y = transform.position.y;
        byte[] data = Encoding.UTF8.GetBytes(JsonUtility.ToJson(mMove));

        try
        {
            Backend.Match.SendDataToInGameRoom(data);
        }
        catch (Exception error)
        {
            Debug.LogWarning("위치 송신 실패: " + error.Message);
        }
    }

    private void Receive(MatchRelayEventArgs args)
    {
        if (args.ErrInfo != ErrorCode.Success || args.From.SessionId == Backend.Match.GetMySessionId())
        {
            return;
        }

        string json = Encoding.UTF8.GetString(args.BinaryUserData);
        MoveMessage move = JsonUtility.FromJson<MoveMessage>(json);

        if (mReceived.TryGetValue(args.From.SessionId, out uint last) && move.sequence <= last)
        {
            return;
        }

        mReceived[args.From.SessionId] = move.sequence;
        Debug.Log($"상대 위치: ({move.x}, {move.y})");
    }
}
```

## [구글 플랫 버퍼](https://flatbuffers.dev/) 활용하기

플랫 버퍼는 구글에서 개발한 직렬화 라이브러리입니다. 받은 데이터를 별도의 파싱 과정 없이 바로 읽을 수 있습니다.  

- 메시지 구조를 스키마 파일로 정의하고 코드를 생성해야 하므로, JSON보다 사용 방법이 어렵습니다.  
- 자세한 사용 방법은 플랫 버퍼 페이지를 참고해 주세요.  

이 밖에도 개발사가 원하는 방식으로 직렬화/역직렬화를 수행하면 됩니다.  
