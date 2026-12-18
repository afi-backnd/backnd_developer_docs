---
sidebar_label: "애니메이션 동기화"
description: "Unity Animator의 이동 속도, 방어 자세, 무기, 공격 동작을 뒤끝매치에서 위치와 함께 동기화합니다."
---

# 애니메이션 동기화

상대 캐릭터가 달리다가 멈출 때 발이 미끄러진다면, 위치와 애니메이션을 적용하는 시점을 확인해 주세요. 위치는 0.1초 전의 모습을 보여 주는데 정지 동작을 패킷이 도착한 즉시 재생하면, 캐릭터가 선 채로 0.1초 더 움직입니다.

**같은 시점의 위치와 Animator 파라미터를 한 패킷에 담고, 상대 화면에서도 함께 적용합니다.** 애니메이션 클립이나 프레임을 전송하지 않고 각 기기의 Animator가 같은 조건으로 동작을 재생합니다.

## Animator 설정하기

1. 두 유저가 같은 Animator Controller를 사용하도록 캐릭터 프리팹에 Animator를 추가합니다. 위치는 스크립트에서 바꾸므로 **Apply Root Motion**을 끕니다.
2. Animator 창의 **Parameters** 탭에서 다음 네 가지 파라미터를 만듭니다. 대소문자를 구분합니다.

| 이름 | Unity 타입 | [1:1 룸 게임 예제](./05-room-game-example.md)의 입력 | 사용 예 |
| :--- | :--- | :--- | :--- |
| `Speed` | Float | 방향키를 누르면 4, 떼면 0 | Idle과 Run을 연결한 Blend Tree의 기준값으로 사용합니다. |
| `Guard` | Bool | 왼쪽 Shift를 누르는 동안 `true` | 방어 자세로 전환하고 키를 떼면 원래 자세로 돌아옵니다. |
| `Weapon` | Int | Q를 누를 때마다 0과 1을 전환 | 무기에 따라 다른 대기 동작을 선택합니다. |
| `Attack` | Trigger | 스페이스바를 누르는 순간 | Any State에서 Attack으로 전환하고 재생이 끝나면 이동 상태로 돌아옵니다. |

3. 아래 코드를 `RoomAnimation.cs`로 저장하고 프리팹에 추가합니다. 인스펙터의 **Animator**에 캐릭터의 Animator를 연결합니다. 캐릭터 모델이 자식 오브젝트에 있으면 자식의 Animator를 연결해 주세요.

처음에는 Idle과 Run 클립을 Blend Tree에 넣고 `Speed`의 Threshold를 각각 0과 4로 지정해 보세요. 공격은 Any State에서 Attack으로 가는 전환의 **Has Exit Time**을 끄고 `Attack`을 조건으로 넣습니다. Attack에서 Blend Tree로 돌아오는 전환은 **Has Exit Time**을 켭니다. 아직 클립이 없다면 Animator를 연결하지 않고 [위치 동기화](/sdk-docs/backend/match/note/dead-reckoning)부터 실행할 수 있습니다.

## RoomAnimation.cs

```csharp
using System;
using System.IO;
using UnityEngine;

public sealed class RoomAnimation : MonoBehaviour
{
    public struct State
    {
        public float mSpeed;
        public bool mGuard;
        public int mWeapon;
        public ushort mAttack;
    }

    private const int SPEED = 1;
    private const int GUARD = 2;
    private const int WEAPON = 4;
    private const int ALL = SPEED | GUARD | WEAPON;

    [SerializeField] private Animator animator;

    public State Current { get; private set; }

    public void SetInput(float speed, bool guard, bool switchWeapon, bool attack)
    {
        State state = Current;
        state.mSpeed = speed;
        state.mGuard = guard;

        if (switchWeapon)
        {
            state.mWeapon = 1 - state.mWeapon;
        }

        if (attack)
        {
            state.mAttack++;
        }

        Apply(state, false);
    }

    public void Apply(State state, bool reset)
    {
        bool attack = state.mAttack != Current.mAttack;
        Current = state;

        if (animator == null)
        {
            return;
        }

        animator.SetFloat("Speed", state.mSpeed);
        animator.SetBool("Guard", state.mGuard);
        animator.SetInteger("Weapon", state.mWeapon);

        if (reset)
        {
            animator.ResetTrigger("Attack");
        }
        else if (attack)
        {
            animator.SetTrigger("Attack");
        }
    }

    public static void Write(BinaryWriter writer, State state, State previous, bool full)
    {
        int mask = full ? ALL : 0;

        if (state.mSpeed != previous.mSpeed)
        {
            mask |= SPEED;
        }

        if (state.mGuard != previous.mGuard)
        {
            mask |= GUARD;
        }

        if (state.mWeapon != previous.mWeapon)
        {
            mask |= WEAPON;
        }

        writer.Write((byte)mask);
        writer.Write(state.mAttack);

        if ((mask & SPEED) != 0)
        {
            writer.Write(state.mSpeed);
        }

        if ((mask & GUARD) != 0)
        {
            writer.Write(state.mGuard);
        }

        if ((mask & WEAPON) != 0)
        {
            writer.Write(state.mWeapon);
        }
    }

    public static bool TryRead(byte[] data, ref int index, ref State state, bool full)
    {
        if (data.Length - index < 3)
        {
            return false;
        }

        int mask = data[index++];
        bool speed = (mask & SPEED) != 0;
        bool guard = (mask & GUARD) != 0;
        bool weapon = (mask & WEAPON) != 0;
        int size = 2 + (speed ? 4 : 0) + (guard ? 1 : 0) + (weapon ? 4 : 0);

        if (mask > ALL || (full && mask != ALL) || data.Length - index < size)
        {
            return false;
        }

        state.mAttack = BitConverter.ToUInt16(data, index);
        index += 2;

        if (speed)
        {
            state.mSpeed = BitConverter.ToSingle(data, index);
            index += 4;
        }

        if (guard)
        {
            state.mGuard = data[index++] != 0;
        }

        if (weapon)
        {
            state.mWeapon = BitConverter.ToInt32(data, index);
            index += 4;
        }

        return !float.IsNaN(state.mSpeed) && !float.IsInfinity(state.mSpeed) && state.mSpeed >= 0 && (state.mWeapon == 0 || state.mWeapon == 1);
    }
}
```

## 위치와 함께 보내기

[RoomMotion.cs](/sdk-docs/backend/match/note/dead-reckoning)는 위치와 속도를 기록한 다음 `RoomAnimation.Write`를 호출합니다. 두 컴포넌트를 같은 오브젝트에 추가하면 애니메이션을 따로 전송하거나 `OnMatchRelay`를 한 번 더 등록할 필요가 없습니다.

- **보낼 때** 내 캐릭터에는 매 프레임 `SetInput`으로 입력을 먼저 적용합니다. 송신 시각이 되면 직전에 보낸 값과 비교해 바뀐 파라미터만 기록합니다. 예를 들어 방어 키만 눌렀으면 변경 표시 1바이트에 `GUARD`를 표시하고 공격 번호 2바이트와 방어 여부 1바이트를 씁니다.
- **받을 때** `TryRead`는 직전에 받은 상태에 바뀐 값만 덮어씁니다. 표시 중인 값이 아니라 **가장 최근에 받은 값**을 기준으로 삼아야 버퍼에서 재생을 기다리는 변경분이 사라지지 않습니다. `RoomMotion`은 위치를 표시할 시각에 맞춰 `Apply`를 호출합니다.
- **같은 속도로 계속 달릴 때** `Speed`를 매번 보내지 않아도 이전 값으로 달리기를 유지합니다. 다만 위치 패킷까지 끊겨 최대 외삽 시간이 지나면 화면에서만 `Speed`를 0으로 바꿉니다.
- **처음 보낼 때와 재접속 직후**, 그리고 1초마다 두 캐릭터의 전체 상태를 보냅니다. 변경분을 받지 못한 경우에도 다음 전체 상태에서 값을 다시 맞출 수 있습니다.

## 짧은 공격 동작을 빠뜨리지 않으려면

Trigger는 전환에 사용되면 초기화됩니다. 0.05초마다 Animator를 읽어 전송하면 두 번 읽는 사이에 끝난 입력을 놓칠 수 있습니다. 그래서 `SetTrigger`를 호출하는 쪽에서 공격 번호도 올리고, 이후 패킷마다 마지막 번호를 보냅니다.

예를 들어 상대가 마지막으로 재생한 공격이 7번이면, 8번을 처음 확인했을 때 한 번만 `SetTrigger`를 호출합니다. 8번이 담긴 첫 패킷을 놓쳐도 다음 패킷에서 8번을 확인할 수 있습니다. 재접속으로 상태를 다시 맞출 때는 번호만 기록하고 예전 공격은 재생하지 않습니다.

예제에서는 짧은 시간에 여러 번 누른 공격을 한 번의 연출로 합칩니다. 타격 횟수나 피해량을 계산할 때는 Animator의 재생 횟수를 사용하지 마세요. [슈퍼 게이머](/sdk-docs/backend/match/supervisor-and-superuser)가 공격별로 판정한 결과와 남은 체력 등을 게임 상태로 동기화해 주세요.
