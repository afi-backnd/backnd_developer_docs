---
sidebar_label: "위치 동기화(데드레커닝)"
description: "뒤끝매치에서 내 캐릭터를 바로 움직이고 상대 캐릭터의 위치를 보간, 외삽, 오차 보정하는 Unity 예제입니다."
---

# 위치 동기화(데드레커닝)

방향키를 누르면 **내 캐릭터는 바로 움직이고, 상대 캐릭터만 수신한 위치를 따라 움직이게** 만들어 보겠습니다. 뒤끝매치의 인게임 서버는 유저가 보낸 데이터를 자신을 포함한 게임방 유저들에게 전달합니다. 캐릭터의 이동과 화면에 표시할 위치는 각 클라이언트에서 계산합니다.

예제는 XZ 평면에서 움직이는 캐릭터를 사용합니다. Unity 프로젝트에 아래의 `RoomMotion.cs`와 [RoomAnimation.cs](./04-animation-sync.md)를 함께 저장하고 캐릭터 프리팹에 `RoomMotion`을 추가해 주세요. `RoomAnimation`은 자동으로 추가됩니다. Animator를 연결하지 않아도 위치와 방향을 확인할 수 있습니다. 매칭부터 결과 전송까지 실행하려면 [1:1 룸 게임 예제](./05-room-game-example.md)를 이어서 진행해 주세요.

## 상대 캐릭터를 부드럽게 움직이기

초당 4만큼 달리는 캐릭터가 0.05초마다 위치를 보내면 한 번에 0.2씩 이동합니다. 수신할 때만 캐릭터를 옮기면 초당 60프레임으로 그려도 약 3프레임마다 위치가 바뀝니다.

1. **송신:** 내 캐릭터의 현재 위치, 방향, 속도, 송신 시각을 0.05초마다 보냅니다. 키를 뗐을 때는 속도가 0인 상태를 보냅니다. 멈춰 있을 때도 계속 전송하므로 상대는 정지와 수신 지연을 구분할 수 있습니다.
2. **버퍼와 보간:** 상대가 보낸 위치를 시간순으로 잠시 모아 두고 약 0.1초 늦춰서 보여 줍니다. 예를 들어 송신 시각이 1.00초와 1.05초인 두 위치가 0과 0.2이면, 1.025초에 표시할 위치는 두 지점의 중간인 0.1입니다.
3. **외삽:** 다음 위치가 아직 도착하지 않았다면 마지막 위치에 `속도 × 지난 시간`을 더합니다. 이처럼 마지막으로 확인한 이동 정보를 이용해 현재 위치를 추정하는 방법을 데드레커닝이라고 합니다. 예제에서는 최대 0.1초까지만 예상하고 이후에는 그 자리에 멈춥니다.
4. **오차 보정:** 상대가 중간에 멈추거나 방향을 바꾸면 예상한 위치와 실제로 받은 위치가 달라집니다. 같은 표시 시각에서 두 위치의 차이를 구한 뒤, 새 이동 경로에 더한 차이만 서서히 줄입니다. 이동 중인 목표 위치를 매 프레임 뒤쫓지 않으므로 보정이 끝난 뒤에는 원래의 경로를 따라갑니다.
5. **순간이동:** 부활이나 포털 이동에는 `Teleport`를 호출합니다. 순간이동 번호가 바뀌면 이전 경로와 보정값을 지우고 도착 지점부터 바로 표시합니다. 번호를 이후 패킷에도 넣으므로 순간이동 직후의 패킷을 놓쳐도 두 지점 사이를 달리지 않습니다.

두 기기에서 앱을 실행한 시각은 서로 다릅니다. 예제에서는 상대의 송신 시각에서 내 수신 시각을 뺀 값으로 두 시계의 차이를 추정합니다. 이 값에는 전송 지연도 포함됩니다. 첫 패킷은 송신 시각에서 보간 지연을 뺀 시점부터 재생하고, 이후에는 지연의 변화에 따라 재생 속도를 최대 5%씩 조절합니다. 보간 비율을 계산할 때는 정해 둔 송신 주기가 아니라 두 패킷에 실제로 기록된 시간 차를 사용합니다.

## 인스펙터에서 조정할 값

| 항목 | 기본값 | 조정 기준 |
| :--- | :--- | :--- |
| Send Interval | 0.05초 | 초당 20번을 목표로 합니다. 이동이 빠르고 방향이 자주 바뀌면 간격을 줄여 보세요. |
| Buffer Time | 0.1초 | 송신 두 번 분량입니다. 상대가 자주 멈췄다가 튀면 수신 간격을 측정해 늘리고, 반응이 늦으면 줄입니다. |
| Max Extrapolation | 0.1초 | 초당 4만큼 움직이면 최대 0.4만큼 앞서갑니다. 좁은 맵에서는 줄이거나 0으로 둡니다. |
| Teleport Distance | 3 | 평소 한 번에 움직이는 거리인 0.2보다 크게 둡니다. 연속으로 받은 위치가 이 거리 이상 떨어지면 즉시 옮깁니다. 표시 중인 위치와 비교하지 않습니다. |

서울의 Wi-Fi 환경에서 같은 PC에 클라이언트 두 개를 실행하고 37바이트씩 초당 20번 전송했을 때, 상대 패킷의 최대 도착 간격은 경기별로 약 98~132ms였습니다. [왕복 지연 시간](../11-check-latency.md#측정-예시)과 패킷 도착 간격은 다릅니다. 실제 게임에서는 `OnMatchRelay`에서 같은 상대의 패킷을 연달아 받은 시간 차를 확인해 주세요.

## RoomMotion.cs

`TryBuild`는 보낼 시각에만 패킷을 만듭니다. `Receive`는 상대 패킷을 버퍼에 넣고 `Render`는 매 프레임 상대 캐릭터를 표시합니다. 세 함수에 넘기는 `now`는 모두 `Time.unscaledTimeAsDouble`입니다.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using UnityEngine;

[RequireComponent(typeof(RoomAnimation))]
public sealed class RoomMotion : MonoBehaviour
{
    private const byte MOVE = 1;
    private const byte SNAPSHOT = 2;

    [SerializeField, Range(0.01f, 0.2f)] private float sendInterval = 0.05f;
    [SerializeField, Min(0)] private float bufferTime = 0.1f;
    [SerializeField, Min(0)] private float maxExtrapolation = 0.1f;
    [SerializeField, Min(0.01f)] private float teleportDistance = 3f;

    private struct Frame
    {
        public uint mSequence;
        public uint mWarp;
        public double mTime;
        public Vector2 mPosition;
        public Vector2 mVelocity;
        public float mYaw;
        public RoomAnimation.State mAnimation;
    }

    private Frame mLatest;
    private BinaryWriter mWriter;
    private double mNextSend;
    private double mNextSnapshot;

    private readonly Queue<Frame> mFuture = new Queue<Frame>();
    private Frame mAnchor;
    private double mOffset;
    private double mPlayTime;
    private double mLastRender;
    private Vector2 mError;

    public RoomAnimation Animation { get; private set; }
    public uint Sequence => mLatest.mSequence;
    public float LatestZ => mLatest.mPosition.y;

    private void Awake()
    {
        Animation = GetComponent<RoomAnimation>();
        mLatest.mPosition = new Vector2(transform.position.x, transform.position.z);
        mLatest.mYaw = transform.eulerAngles.y;
    }

    public void Teleport(Vector3 destination)
    {
        transform.position = destination;
        mLatest.mWarp++;
        RequestSnapshot();
    }

    public void RequestSnapshot()
    {
        mNextSnapshot = 0;
    }

    public bool TryBuild(double now, Vector3 velocity, RoomMotion peer, out ArraySegment<byte> packet)
    {
        packet = default;

        if (now < mNextSend)
        {
            return false;
        }

        mNextSend = now >= mNextSend + sendInterval ? now + sendInterval : mNextSend + sendInterval;
        bool full = now >= mNextSnapshot;
        RoomAnimation.State previous = mLatest.mAnimation;
        mLatest.mSequence++;
        mLatest.mTime = now;
        mLatest.mPosition = new Vector2(transform.position.x, transform.position.z);
        mLatest.mVelocity = new Vector2(velocity.x, velocity.z);
        mLatest.mYaw = transform.eulerAngles.y;
        mLatest.mAnimation = Animation.Current;

        if (mWriter == null)
        {
            mWriter = new BinaryWriter(new MemoryStream(97));
        }

        mWriter.BaseStream.Position = 0;
        mWriter.Write(full ? SNAPSHOT : MOVE);
        WriteFrame(mWriter, mLatest, previous, full);

        if (full)
        {
            WriteFrame(mWriter, peer.mLatest, default, true);
            mNextSnapshot = now + 1;
        }

        var stream = (MemoryStream)mWriter.BaseStream;
        packet = new ArraySegment<byte>(stream.GetBuffer(), 0, (int)stream.Position);
        return true;
    }

    private static void WriteFrame(BinaryWriter writer, Frame frame, RoomAnimation.State previous, bool full)
    {
        writer.Write(frame.mSequence);
        writer.Write(frame.mWarp);
        writer.Write(frame.mTime);
        writer.Write(frame.mPosition.x);
        writer.Write(frame.mPosition.y);
        writer.Write(frame.mVelocity.x);
        writer.Write(frame.mVelocity.y);
        writer.Write(frame.mYaw);
        RoomAnimation.Write(writer, frame.mAnimation, previous, full);
    }

    private static bool IsFinite(double value)
    {
        return !double.IsNaN(value) && !double.IsInfinity(value);
    }

    private static bool ReadFrame(byte[] data, ref int index, ref Frame frame, bool full)
    {
        if (data.Length - index < 36)
        {
            return false;
        }

        frame.mSequence = BitConverter.ToUInt32(data, index);
        frame.mWarp = BitConverter.ToUInt32(data, index + 4);
        frame.mTime = BitConverter.ToDouble(data, index + 8);
        frame.mPosition = new Vector2(BitConverter.ToSingle(data, index + 16), BitConverter.ToSingle(data, index + 20));
        frame.mVelocity = new Vector2(BitConverter.ToSingle(data, index + 24), BitConverter.ToSingle(data, index + 28));
        frame.mYaw = BitConverter.ToSingle(data, index + 32);
        index += 36;

        if (!IsFinite(frame.mTime) || !IsFinite(frame.mPosition.sqrMagnitude) || !IsFinite(frame.mVelocity.sqrMagnitude) || !IsFinite(frame.mYaw))
        {
            return false;
        }

        return RoomAnimation.TryRead(data, ref index, ref frame.mAnimation, full);
    }

    public bool Receive(byte[] data, double now, RoomMotion mine, uint waitForSequence, bool restoreMine)
    {
        if (data == null || data.Length == 0 || (data[0] != MOVE && data[0] != SNAPSHOT))
        {
            return false;
        }

        bool full = data[0] == SNAPSHOT;
        int index = 1;
        Frame next = mLatest;
        Frame saved = default;

        if (!ReadFrame(data, ref index, ref next, full) || next.mSequence <= Sequence)
        {
            return false;
        }

        if ((full && !ReadFrame(data, ref index, ref saved, true)) || index != data.Length)
        {
            return false;
        }

        bool warp = next.mWarp != mLatest.mWarp;
        double gap = next.mTime - mLatest.mTime;

        if (Sequence != 0 && !warp && gap <= 0)
        {
            return false;
        }

        bool reset = Sequence == 0 || warp || gap > 0.5 || Vector2.Distance(next.mPosition, mLatest.mPosition) >= teleportDistance;
        mLatest = next;

        if (restoreMine || waitForSequence != 0)
        {
            if (!full || saved.mSequence < waitForSequence)
            {
                return false;
            }

            if (restoreMine)
            {
                mine.mLatest = saved;
                mine.Place(saved.mPosition, saved.mYaw);
                mine.Animation.Apply(saved.mAnimation, true);
                mine.mLatest.mWarp++;
                mine.RequestSnapshot();
            }

            reset = true;
        }

        double offset = next.mTime - now;

        if (reset)
        {
            mFuture.Clear();
            mAnchor = next;
            mOffset = offset;
            mPlayTime = next.mTime - bufferTime;
            mLastRender = now;
            mError = Vector2.zero;
            Place(next.mPosition, next.mYaw);
            Animation.Apply(next.mAnimation, true);
            return true;
        }

        mOffset += (offset - mOffset) * 0.1;
        bool predicted = mFuture.Count == 0 && mPlayTime > mAnchor.mTime;
        Vector2 before = predicted ? Sample(out _) : default;
        mFuture.Enqueue(next);
        Advance();

        if (predicted)
        {
            mError += before - Sample(out _);
        }

        return true;
    }

    private void Advance()
    {
        while (mFuture.Count > 0 && mFuture.Peek().mTime <= mPlayTime)
        {
            mAnchor = mFuture.Dequeue();
        }
    }

    private Vector2 Sample(out float yaw)
    {
        double elapsed = mPlayTime - mAnchor.mTime;

        if (mFuture.Count == 0)
        {
            yaw = mAnchor.mYaw;
            return mAnchor.mPosition + mAnchor.mVelocity * Mathf.Clamp((float)elapsed, 0, maxExtrapolation);
        }

        Frame next = mFuture.Peek();
        float t = (float)(elapsed / (next.mTime - mAnchor.mTime));
        yaw = Mathf.LerpAngle(mAnchor.mYaw, next.mYaw, t);
        return Vector2.Lerp(mAnchor.mPosition, next.mPosition, t);
    }

    public void Render(double now)
    {
        if (mAnchor.mSequence == 0)
        {
            return;
        }

        double step = now - mLastRender;
        mLastRender = now;
        double drift = now + mOffset - bufferTime - (mPlayTime + step);
        float limit = (float)step * 0.05f;
        mPlayTime += step + Mathf.Clamp((float)drift, -limit, limit);
        Advance();
        mError *= Mathf.Exp(-20f * (float)step);
        Vector2 position = Sample(out float yaw);
        Place(position + mError, yaw);

        RoomAnimation.State state = mAnchor.mAnimation;

        if (mPlayTime - mLatest.mTime > maxExtrapolation)
        {
            state.mSpeed = 0;
        }

        Animation.Apply(state, false);
    }

    private void Place(Vector2 position, float yaw)
    {
        transform.SetPositionAndRotation(new Vector3(position.x, transform.position.y, position.y), Quaternion.Euler(0, yaw, 0));
    }
}
```

## 패킷 크기와 송신 주기

[바이너리 데이터](/sdk-docs/backend/match/note/packet-design)의 첫 1바이트에 메시지 종류를 넣습니다. 송신자마다 순번을 1부터 올리고, 받는 쪽에서는 이미 받은 순번 이하의 패킷을 무시합니다. 두 클라이언트 모두 리틀 엔디언을 사용합니다.

| 종류 | 내용 | 크기 |
| :--- | :--- | ---: |
| `MOVE`(1) | 종류 1바이트, 순번과 순간이동 번호 8바이트, 송신 시각 8바이트, 위치와 속도 및 Y축 회전 20바이트, 애니메이션 3~12바이트 | 40~49바이트 |
| `SNAPSHOT`(2) | 종류 1바이트, 내 전체 상태 48바이트, 마지막으로 받은 상대의 전체 상태 48바이트 | 97바이트 |

일반 유저는 [1초 구간에 10,240바이트](./02-throttling.md)까지 보낼 수 있습니다. 매번 97바이트를 보내도 한 구간에 최대 105번까지 보낼 수 있습니다. 20Hz에서는 20회에 최대 1,940바이트, 60Hz에서는 60회에 최대 5,820바이트입니다. 다른 게임 메시지도 같은 한도에 포함되므로 한도에 맞춰 보내기보다 여유를 두세요. `TryBuild`는 한 프레임에 한 번만 호출하며, 프레임이 늦어져도 밀린 패킷을 한꺼번에 보내지 않습니다.

`TryBuild`는 같은 버퍼를 다시 사용하므로 다음 호출 전에 [SendDataToInGameRoom](/sdk-docs/backend/match/ingame-server/send-data/send-data-to-game-room)에 `packet.Array`, `packet.Offset`, `packet.Count`를 함께 넘깁니다. 배열 전체를 보내면 뒤에 이전 패킷의 데이터가 남을 수 있습니다.

## 게임에 연결하기

- 내 캐릭터만 입력으로 이동시킵니다. 충돌로 막히면 입력 방향이 아니라 실제 이동한 속도를 보냅니다.
- [OnMatchRelay](/sdk-docs/backend/match/ingame-server/send-data/recieve-data-from-game-room)에서 `args.From.SessionId`를 확인합니다. 자신이 보낸 메시지는 다시 적용하지 않고 상대가 보낸 메시지만 상대 캐릭터의 `Receive`로 전달합니다.
- `LatestZ`는 가장 최근에 **받은 위치**이고, `transform.position.z`는 보간이나 외삽을 거쳐 **화면에 표시한 위치**입니다. 결승선 통과처럼 게임 결과에 영향을 주는 판정에는 예상 위치를 쓰지 않습니다.
- 자동 재접속하면 내 캐릭터는 그대로 두고 상대의 위치와 애니메이션을 다시 맞춥니다. 앱을 다시 실행해 내 캐릭터의 상태도 사라졌다면 두 캐릭터 모두 복원합니다. `waitForSequence`와 `restoreMine`을 설정하는 방법은 [1:1 룸 게임 예제](./05-room-game-example.md)를 참고해 주세요.
