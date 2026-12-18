---
sidebar_label: "스로틀링"
description: "스로틀링(Throttling)"
---

# 스로틀링(Throttling)

인게임 서버로 보내는 데이터는 1초 동안 보낼 수 있는 양이 정해져 있습니다. 이 양을 넘으면 SDK가 데이터를 서버로 보내지 않고, 데이터를 보내는 함수에서 예외가 발생합니다.  

- 송신량 한도는 [SendDataToInGameRoom](/sdk-docs/backend/match/ingame-server/send-data/send-data-to-game-room)으로 보내는 데이터에만 적용됩니다.  
- [ChatToGameRoom](/sdk-docs/backend/match/ingame-server/send-data/chat-to-game-room)과 [ChatToMatchRoom](/03-match/09-server/10-chat-match-room/01-chat-to-match-room.md)으로 보내는 채팅 메시지에는 송신량 한도가 없고, 메시지 하나의 크기만 제한됩니다. 자세한 내용은 [채팅 메시지의 크기 제한](#채팅-메시지의-크기-제한)을 참고해 주세요.  

## 데이터 송신 제한량

| 유저                                                       | 1초 동안 보낼 수 있는 양 | 메시지 하나의 최대 크기 |
| :--------------------------------------------------------- | -----------------------: | ----------------------: |
| 일반 유저                                                  |             10,240바이트 |            10,240바이트 |
| [슈퍼 게이머](/sdk-docs/backend/match/supervisor-and-superuser) |             30,720바이트 |            30,720바이트 |

- 보낸 양은 함수에 넘긴 데이터의 길이로 셉니다. `SendDataToInGameRoom(data)`는 `data.Length`, `SendDataToInGameRoom(data, offset, length)`는 `length`만큼 셉니다. SDK가 메시지에 붙이는 헤더는 세지 않습니다.  
- 메시지 하나가 한도보다 크면 언제 보내도 예외가 발생합니다. 그래서 메시지 하나의 최대 크기는 1초 동안 보낼 수 있는 양과 같습니다. 이보다 큰 데이터는 나누어 여러 구간에 걸쳐 보내 주세요.  

## 1초를 세는 기준

SDK는 시간을 1초 단위의 고정 **구간**으로 나누고, 구간마다 보낸 양을 셉니다. 구간의 경계는 데이터를 보낸 시각과 관계없이 1초마다 돌아오며, 구간이 바뀌면 보낸 양을 0부터 다시 셉니다.  
구간은 SDK 내부 시계로 나누므로 기기 시계의 초(39.0초, 40.0초…)와 경계가 맞지 않을 수 있고, 기기 시각을 바꾸어도 구간 계산에는 영향이 없습니다.  

> 예를 들어 구간 하나가 39초~40초라면, 일반 유저가 이 구간에 보낼 수 있는 데이터의 합은 10,240바이트입니다.  
> 39.3초에 처음 보냈더라도 이 구간은 40초에 끝납니다. 39.3초~39.8초에 9,000바이트를 보냈다면 40초 전까지는 1,240바이트만 더 보낼 수 있습니다.  
> 40초부터는 새 구간이 시작되어 다시 10,240바이트를 보낼 수 있습니다.  

한도는 구간마다 따로 계산하므로, 구간 경계 앞뒤의 짧은 시간 동안 한도보다 많은 양이 나갈 수도 있습니다. 직전 1초 동안 보낸 양의 합으로 계산하지 않습니다.  

## 송신량 설계하기

위치와 애니메이션을 초당 20번 보내는 게임이라면 한 번에 평균 512바이트(10,240 ÷ 20)까지 보낼 수 있습니다. 슈퍼 게이머는 1,536바이트(30,720 ÷ 20)입니다. 스킬·아이템 사용 같은 이벤트와 다른 게임 메시지도 같은 한도에 포함됩니다.  

- 한도에 바짝 맞추지 말고 여유를 두어 설계해 주세요. 프레임이 늦어져 한 구간에 평소보다 여러 번 보내거나, 이벤트가 몰리거나, 재접속한 유저에게 게임 상태를 다시 보낼 때는 평소보다 많은 양을 보내게 됩니다.  
- 한 틱에 보낼 위치·애니메이션·이벤트는 메시지 하나로 묶어 보내 주세요. 메시지 형식을 정하는 방법은 [패킷 디자인](/sdk-docs/backend/match/note/packet-design) 문서를 참고해 주세요.  
- [위치 동기화 예제](./03-dead-reckoning.md#패킷-크기와-송신-주기)의 패킷 크기와 송신 주기도 참고할 수 있습니다.  

## 한도를 넘었을 때

한도를 넘는 데이터를 보내면 `SendDataToInGameRoom`을 호출한 자리에서 `Exception`이 발생합니다. 슈퍼 게이머는 메시지의 숫자가 30720으로 표시됩니다.  

```text
The Size of user data can't exceed 10240 Bytes In 1 sec
```

- 예외가 발생한 데이터는 서버로 전송되지 않고, SDK가 다시 보내지도 않습니다.  
- 예외가 발생한 호출은 보낸 양에 더해지지 않습니다. 같은 구간에서도 남은 양보다 작은 데이터는 보낼 수 있습니다.  
- 인게임 서버와 연결되어 있지 않을 때 호출해도 같은 `Exception` 타입이 `Not connected.` 메시지로 발생합니다.  
- 예외를 처리하지 않으면 `SendDataToInGameRoom`을 호출한 게임 코드로 예외가 그대로 전달됩니다.  

예외 타입만으로는 한도 초과와 연결 끊김을 구분할 수 없습니다. `SendDataToInGameRoom`을 `try`/`catch`로 감싸고, 예외가 발생하면 어느 경우든 그 데이터는 전송되지 않은 것으로 처리해 주세요.  

```csharp
bool TrySendToGameRoom(byte[] data)
{
    try
    {
        Backend.Match.SendDataToInGameRoom(data);
        return true;
    }
    catch (Exception e)
    {
        // 한도를 넘었거나 인게임 서버에 연결되어 있지 않아 전송되지 않았습니다.
        Debug.LogWarning("데이터 송신 실패 : " + e.Message);
        return false;
    }
}
```

## 보내지 못한 데이터 처리하기

SDK는 보내지 못한 데이터를 다시 보내지 않습니다. 다시 보낼지는 데이터의 종류에 따라 게임에서 정합니다.  

### 상태 데이터(위치·애니메이션)

- 보내지 못한 값은 다시 보내지 않고, 다음 틱에 보내는 최신 값으로 대신합니다.  
- 받는 쪽은 메시지에 넣은 틱이나 상태 버전 번호를 비교해 늦게 도착한 값은 버리고 가장 최신 값만 적용합니다.  

### 이벤트(스킬·아이템 사용)

- 같은 틱에 서로 다른 이벤트가 여러 개 생길 수 있습니다. 틱이나 상태 버전으로 거르면 정상 이벤트까지 버려집니다.  
- 이벤트마다 고유 ID를 붙입니다. 예를 들어 보낸 유저와, 그 유저가 이벤트마다 1씩 올리는 번호를 함께 ID로 씁니다. 받는 쪽은 이 ID로만 중복을 거릅니다.  
- 예외로 보내지 못한 이벤트는 게임에서 보관했다가 다음 틱에 처음 붙인 ID 그대로 다시 보냅니다.  
- 상대가 받았는지 확인해야 하는 이벤트에만 확인 응답을 설계합니다. 받은 쪽이 이벤트 ID를 담은 확인 응답을 보내고, 보낸 쪽은 확인 응답이 오지 않으면 정해 둔 횟수와 시간 안에서만 다시 보냅니다. 그 밖의 이벤트에는 확인 응답을 요구하지 않습니다.  

### 예제

아래 예제는 0.05초마다 위치와 아직 보내지 못한 이벤트를 메시지 하나로 묶어 보냅니다. 메시지에는 보낸 유저의 세션 ID, 앱 실행마다 다른 번호, 틱, 위치, 이벤트 목록을 넣습니다. 앱을 다시 실행하면 틱과 이벤트 번호가 처음부터 다시 시작되므로, 받는 쪽은 세션 ID와 앱 실행 번호를 함께 보고 보낸 유저를 구분합니다.  

`RelayTickSync.cs`를 내 캐릭터에 추가하고, 스킬을 사용할 때 `UseSkill`을 호출합니다. 매 프레임 `Backend.Match.Poll()`을 호출하는 오브젝트는 씬에 따로 하나만 둡니다. 다른 종류의 메시지와 함께 쓸 때는 [패킷 디자인](/sdk-docs/backend/match/note/packet-design) 문서처럼 첫 1바이트에 메시지 종류를 넣어 구분해 주세요.  

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using BackEnd;
using BackEnd.Tcp;
using UnityEngine;

public sealed class RelayTickSync : MonoBehaviour
{
    private const float SEND_INTERVAL = 0.05f;
    private const int MAX_EVENTS_PER_MESSAGE = 20;

    private struct GameEvent
    {
        public uint Id;
        public byte Type;
    }

    private sealed class SenderState
    {
        public int LatestTick = -1;
        public readonly HashSet<uint> HandledEvents = new HashSet<uint>();
    }

    private static readonly uint sLaunchId = (uint)new System.Random().Next();

    private readonly List<GameEvent> mPendingEvents = new List<GameEvent>();
    private readonly Dictionary<ulong, SenderState> mSenders = new Dictionary<ulong, SenderState>();
    private int mTick;
    private uint mLastEventId;
    private float mNextSendTime;

    private void OnEnable()
    {
        Backend.Match.OnMatchRelay += Receive;
    }

    private void OnDisable()
    {
        Backend.Match.OnMatchRelay -= Receive;
    }

    public void UseSkill(byte skillType)
    {
        mLastEventId++;
        mPendingEvents.Add(new GameEvent { Id = mLastEventId, Type = skillType });
    }

    private void Update()
    {
        if (Time.time < mNextSendTime || Backend.Match.IsInGameServerConnect() == false)
        {
            return;
        }

        mNextSendTime = Time.time + SEND_INTERVAL;
        mTick++;

        int eventCount = Math.Min(mPendingEvents.Count, MAX_EVENTS_PER_MESSAGE);
        byte[] data = Build(eventCount);

        try
        {
            Backend.Match.SendDataToInGameRoom(data);
            mPendingEvents.RemoveRange(0, eventCount);
        }
        catch (Exception e)
        {
            // 전송되지 않았습니다. 위치는 다음 틱의 최신 값으로 대신하고, 이벤트는 남겨 두었다가 다음 틱에 다시 보냅니다.
            Debug.LogWarning("데이터 송신 실패 : " + e.Message);
        }
    }

    private byte[] Build(int eventCount)
    {
        using (var stream = new MemoryStream())
        using (var writer = new BinaryWriter(stream))
        {
            writer.Write((uint)Backend.Match.GetMySessionId());
            writer.Write(sLaunchId);
            writer.Write(mTick);
            writer.Write(transform.position.x);
            writer.Write(transform.position.y);
            writer.Write((byte)eventCount);

            for (int i = 0; i < eventCount; i++)
            {
                writer.Write(mPendingEvents[i].Id);
                writer.Write(mPendingEvents[i].Type);
            }

            writer.Flush();
            return stream.ToArray();
        }
    }

    private void Receive(MatchRelayEventArgs args)
    {
        if (args.ErrInfo != ErrorCode.Success)
        {
            return;
        }

        using (var reader = new BinaryReader(new MemoryStream(args.BinaryUserData)))
        {
            uint sessionId = reader.ReadUInt32();
            uint launchId = reader.ReadUInt32();

            if (sessionId == (uint)Backend.Match.GetMySessionId())
            {
                return;
            }

            ulong senderKey = ((ulong)sessionId << 32) | launchId;

            if (mSenders.TryGetValue(senderKey, out SenderState sender) == false)
            {
                sender = new SenderState();
                mSenders.Add(senderKey, sender);
            }

            int tick = reader.ReadInt32();
            float x = reader.ReadSingle();
            float y = reader.ReadSingle();
            int eventCount = reader.ReadByte();

            if (tick > sender.LatestTick)
            {
                // 가장 최신 위치만 적용합니다.
                sender.LatestTick = tick;
                ApplyPosition(sessionId, x, y);
            }

            for (int i = 0; i < eventCount; i++)
            {
                uint eventId = reader.ReadUInt32();
                byte eventType = reader.ReadByte();

                // 이미 처리한 이벤트 ID이면 다시 처리하지 않습니다.
                if (sender.HandledEvents.Add(eventId))
                {
                    ApplyEvent(sessionId, eventType);
                }
            }
        }
    }

    private void ApplyPosition(uint sessionId, float x, float y)
    {
        Debug.Log($"{sessionId} 위치: ({x}, {y})");
    }

    private void ApplyEvent(uint sessionId, byte eventType)
    {
        Debug.Log($"{sessionId} 이벤트: {eventType}");
    }
}
```

재접속한 유저에게 현재 게임 상태를 다시 보내는 방법은 [재접속 구조](/sdk-docs/backend/match/ingame-server/reconnect-game-server/architecture#게임에서-할-일) 문서를 참고해 주세요.  

## 슈퍼 게이머가 바뀔 때

적용되는 한도는 `Backend.Match.IsSuperGamer()`가 리턴하는 값을 따릅니다. `true`이면 30,720바이트, `false`이면 10,240바이트입니다.  

- 한도는 SDK가 서버에서 받은 슈퍼 게이머 변경 메시지를 처리한 때 바뀝니다. 이 시점은 [OnChangeSuperGamer](/sdk-docs/backend/match/ingame-server/change-super-gamer) 이벤트가 호출되기 전일 수 있습니다.  
- 일반 유저가 슈퍼 게이머가 되면 그 구간에서 이미 보낸 양에 이어서 30,720바이트까지 보낼 수 있습니다.  
- 슈퍼 게이머가 일반 유저로 바뀐 직후에는 그 구간에서 이미 보낸 양이 10,240바이트를 넘었을 수 있습니다. 이 경우 다음 구간이 시작될 때까지 보내는 데이터는 모두 예외가 발생합니다.  

## 채팅 메시지의 크기 제한

게임방 채팅([ChatToGameRoom](/sdk-docs/backend/match/ingame-server/send-data/chat-to-game-room))과 대기방 채팅([ChatToMatchRoom](/03-match/09-server/10-chat-match-room/01-chat-to-match-room.md))으로 보내는 채팅 메시지에는 1초 동안 보낼 수 있는 양의 제한이 없습니다.  
메시지 하나는 UTF-8로 1,024바이트까지 보낼 수 있습니다. 한글은 한 글자가 UTF-8로 3바이트이므로, 한글만 쓰면 341자까지 보낼 수 있습니다. 1,024바이트를 넘으면 두 함수 모두 `ArgumentException`이 발생하고 메시지는 전송되지 않습니다.  

```text
The message can't exceed 1024 bytes in UTF-8.
```

```csharp
if (System.Text.Encoding.UTF8.GetByteCount(message) > 1024)
{
    // 메시지가 너무 깁니다. 줄여서 다시 입력하게 합니다.
    return;
}

try
{
    Backend.Match.ChatToGameRoom(MatchChatModeType.All, message);
}
catch (Exception e)
{
    Debug.LogWarning("채팅 송신 실패 : " + e.Message);
}
```
