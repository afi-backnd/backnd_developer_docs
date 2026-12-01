---
sidebar_label: NetworkTransform
description: "NetworkTransform"
---

# NetworkTransform

컴포넌트 하나로 오브젝트의 위치, 회전, 크기를 네트워크에 동기화합니다. 보간 처리가 내장되어 있어 부드러운 움직임이 보장됩니다.

## 컴포넌트 종류

NetworkTransform은 두 가지 유형을 제공합니다:
- NetworkTransformReliable: 높은 대역폭, 일반적인 지연 시간
- NetworkTransformUnreliable: 낮은 대역폭, 매우 낮은 지연 시간

:::note
특별히 매우 낮은 지연 시간이 필요한 경우가 아니라면 NetworkTransformReliable 사용을 권장합니다.
:::

## 기본 설정

NetworkTransform 컴포넌트를 사용하려면 반드시 NetworkIdentity 컴포넌트가 필요합니다.

## 동기화 설정

Inspector에서 다음 옵션들을 설정하여 게임 오브젝트의 동기화 방식을 제어할 수 있습니다:

### Selective Sync (선택적 동기화)
게임 오브젝트의 Transform 속성 중 어떤 요소를 네트워크로 동기화할지 선택합니다:

- Sync Position
  - true: 게임 오브젝트의 위치가 네트워크 상에서 동기화됩니다
  - false: 위치 동기화가 비활성화되며, 로컬에서의 위치 변경이 다른 클라이언트에 전송되지 않습니다
  
- Sync Rotation
  - true: 게임 오브젝트의 회전이 네트워크 상에서 동기화됩니다
  - false: 회전 동기화가 비활성화되며, 로컬에서의 회전 변경이 다른 클라이언트에 전송되지 않습니다
  
- Sync Scale
  - true: 게임 오브젝트의 크기가 네트워크 상에서 동기화됩니다
  - false: 크기 동기화가 비활성화되며, 로컬에서의 크기 변경이 다른 클라이언트에 전송되지 않습니다

### Interpolation (보간)
네트워크로 수신된 Transform 값들 사이의 부드러운 전환을 제어합니다:

- Interpolate Position
  - true: 위치 변경이 부드럽게 보간되어 표시됩니다
  - false: 위치 변경이 즉시 적용됩니다
  
- Interpolate Rotation
  - true: 회전 변경이 부드럽게 보간되어 표시됩니다
  - false: 회전 변경이 즉시 적용됩니다
  
- Interpolate Scale
  - true: 크기 변경이 부드럽게 보간되어 표시됩니다
  - false: 크기 변경이 즉시 적용됩니다

:::note
- Selective Sync 설정은 런타임 중에 변경하지 않는 것이 좋습니다
- 일반적으로 Position과 Rotation은 동기화하고, Scale은 필요한 경우에만 활성화합니다
- 부드러운 움직임을 위해 Position과 Rotation의 Interpolation은 활성화하는 것을 권장합니다
:::

### Coordinate Space (좌표계)
트랜스폼 동기화의 기준이 되는 좌표계를 설정합니다:

- Local
  - 부모 오브젝트를 기준으로 한 상대적인 좌표계를 사용합니다
  - 오브젝트가 다른 오브젝트의 자식일 때 유용합니다
  - 부모 오브젝트의 움직임에 따라 상대적으로 동기화됩니다

- World
  - 월드 좌표계를 기준으로 절대적인 위치를 사용합니다
  - 독립적으로 움직이는 오브젝트에 적합합니다
  - 부모 오브젝트와 관계없이 절대적인 위치로 동기화됩니다

## 텔레포트

순간이동은 서버에서 `ServerTeleport`로 실행합니다. 서버의 위치를 바꾸고, 소유 클라이언트와 다른 클라이언트에도 같은 위치를 적용합니다.

```csharp
[Server]
void Respawn(NetworkTransformBase networkTransform, Transform spawnPoint)
{
    networkTransform.ServerTeleport(spawnPoint.position, spawnPoint.rotation);
}
```

Sync Direction이 Client To Server인 오브젝트의 소유 클라이언트는 `CmdTeleport`로 서버에 순간이동을 요청할 수 있으며, 요청은 1초에 한 번까지만 받습니다. 서버 이동 검증을 켜면 `ValidateTeleportRequest`가 `true`를 반환한 요청만 적용되고, 기본 구현은 모든 요청을 거부합니다.

```csharp
public class PlayerTransform : NetworkTransformReliable
{
    protected override bool ValidateTeleportRequest(Vector3 destination)
    {
        return Vector3.Distance(transform.position, destination) <= 5f;
    }
}
```

## 서버 이동 검증 (Server Validation)

소유 클라이언트가 위치를 보내는 오브젝트(Sync Direction이 Client To Server이고 Sync Position이 켜진 오브젝트)에서, 서버가 보고된 위치를 검사합니다. 기본값은 꺼짐이며, NetworkRigidbody에도 같은 설정이 있습니다.

- Enable Server Validation: 검증 사용 여부
- Validation Max Speed: 허용하는 최대 이동 속도(units/s, 기본값 10). 3D 거리로 재며 낙하도 포함하고, 이 값의 1.1배까지 허용합니다.

검증은 다음과 같이 동작합니다.

- 서버가 관측한 시간만큼 이동 예산이 쌓이고, 보고된 이동 거리만큼 줄어듭니다. 예산은 최대 `1초 + 보고 간격`만큼 쌓이므로, 멈춰 있다가 한 번에 최대 `Validation Max Speed × 1.1 × (1초 + 보고 간격)`까지 이동할 수 있습니다.
- 예산을 넘는 보고는 마지막 유효 위치로 보정되고, 소유 클라이언트의 위치도 서버 위치로 되돌아갑니다. 다른 클라이언트에는 보정된 위치가 전달됩니다.
- 보정할 때마다 서버에서 `OnViolationCorrected(보고 위치, 보정 위치)` 이벤트가 발생합니다.

```csharp
networkTransform.OnViolationCorrected += (reported, corrected) =>
{
    Debug.LogWarning($"이동 보정: {reported} -> {corrected}");
};
```

:::note
- 검증을 켠 오브젝트를 서버에서 옮길 때는 `ServerTeleport`를 사용하세요. transform을 직접 바꾸거나 `RpcTeleport`만 호출하면 다음 보고가 보정됩니다.
- 1초보다 긴 네트워크 지연 몰림이나 Validation Max Speed의 1.1배를 넘는 정상 이동(빠른 낙하 등)도 보정됩니다. 서버 코드에서 상황에 맞게 Validation Max Speed를 바꿀 수 있습니다.
- 접속 직후나 소유권이 바뀐 직후에는 서버와 동기화를 마칠 때까지(왕복 지연 정도) 보고가 반영되지 않습니다.
- 게임 진행 중에 서버에서만 NetworkTransform 컴포넌트를 껐다 켜지 마세요.
:::
