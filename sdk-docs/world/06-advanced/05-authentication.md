---
sidebar_label: 인증과 중복 로그인
description: "인증과 중복 로그인"
---

# 인증과 중복 로그인

0.2.7부터 클라이언트는 접속할 때 토큰 하나를 서버에 보내고, 서버의 게임 코드가 토큰을 보고 접속을 받아들일지 정합니다. 토큰에 무엇을 담고 어떻게 확인할지는 게임이 정하고, SDK는 그 결과로 접속, 중복 로그인, 재접속을 처리합니다.

- 뒤끝 로그인을 쓰지 않아도 됩니다. 토큰 확인은 게임의 웹 서버나 원하는 인증 수단으로 합니다.
- 접속 세션은 SDK가 무작위 값으로 만듭니다. 같은 사용자가 여러 번 접속하거나 같은 순간에 많은 사용자가 접속해도 서로의 연결에 영향을 주지 않습니다.

## 두 가지 사용 방식

| 방식 | 토큰에 담는 값 | 서버 게임 코드가 하는 일 | 맞는 정보 |
|---|---|---|---|
| 간단한 방식 | 캐릭터 정보 JSON | JSON을 읽고 값이 올바른지 검사한 뒤 수락 | 코스튬, 성별처럼 클라이언트가 바꿔도 승패에 영향이 없는 정보 |
| 확실한 방식 | 게임 웹 서버가 발급한 일회성 티켓 | 인증 서버에 티켓을 확인하고, 받은 사용자 ID와 캐릭터 정보로 수락 | 장비, 능력치처럼 조작되면 안 되는 정보. 중복 로그인을 처리해야 하는 게임 |

두 방식 모두 같은 순서로 처리합니다.

1. 클라이언트가 `StartClient(token)`으로 접속합니다.
2. 서버에서 `OnServerAuthenticate(conn, request)`가 불립니다. 게임 코드가 토큰을 확인하고, 캐릭터 정보를 `conn.authenticationData`에 담은 뒤 `ServerAcceptAuthentication`을 호출합니다.
3. 클라이언트가 플레이어를 요청하면(NetworkManager의 **Auto Create Player**가 켜져 있으면 SDK가 자동으로 보냅니다) 서버에서 `OnServerAddPlayer(conn)`가 불립니다. 게임 코드가 캐릭터를 만들고 캐릭터 정보를 SyncVar에 채운 뒤 `AddPlayerForConnection`을 호출합니다.
4. 캐릭터가 서버와 그 캐릭터를 볼 수 있는 클라이언트에 스폰되고, 각 클라이언트는 `OnStartClient`에서 SyncVar 값으로 외형을 그립니다.

## 클라이언트: 토큰으로 접속하기

```csharp
NetworkManager.Instance.StartClient(token);
```

- `token`은 서버의 `OnServerAuthenticate`에 그대로 전달되는 문자열입니다. 토큰 없이 접속하려면 `StartClient()`를 호출합니다.
- UTF-8 4,096바이트까지 보낼 수 있습니다.
- 토큰은 서버의 게임 코드에만 전달되고, 다른 클라이언트에는 전달되지 않습니다.

:::warning 장기 로그인 토큰을 그대로 보내지 마세요
게임 클라이언트와 월드 서버 사이의 UDP 통신은 암호화되지 않습니다. 확실한 방식에서는 장기 로그인 토큰이나 비밀번호 대신, 게임 웹 서버가 월드 접속용으로 발급한 짧은 수명의 일회성 티켓을 보내세요.
:::

접속 결과는 기존 콜백으로 받습니다. 서버가 접속을 받아들이면 `OnClientConnect`가 불리고, 거절하거나 연결이 끊기면 `OnClientDisconnect`가 불립니다. 끊긴 이유는 `NetworkClient.disconnectReason`에서 읽습니다.

## 서버: 접속 확인하기

`NetworkManager`를 상속해 `OnServerAuthenticate`를 재정의합니다. 확인이 끝나면 `ServerAcceptAuthentication`이나 `ServerRejectAuthentication`을 호출합니다. 캐릭터를 만들 때 쓸 정보는 `conn.authenticationData`에 담아 둡니다.

이 문서의 예제에 나오는 `MyNetworkManager`는 모두 같은 클래스입니다. 두 방식 중 하나를 고르고, [접속한 캐릭터 그리기](#접속한-캐릭터-그리기)의 `OnServerAddPlayer`를 같은 클래스에 넣으세요. 예제 파일에는 `using BACKND;`와 쓰는 Unity·.NET 네임스페이스(`System`, `System.Collections`, `System.Collections.Generic`, `UnityEngine`, `UnityEngine.Networking`)가 필요합니다. `LoadMyCharacter`, `IsValidCharacter`처럼 SDK에 없는 함수와 티켓 서버 주소는 게임이 작성합니다.

아래 예제는 두 방식에서 같이 쓰는 캐릭터 정보입니다.

```csharp
[Serializable]
public class CostumeSlot
{
    public int type;
    public int id;
}

[Serializable]
public class CharacterInfo
{
    public int gender;
    public CostumeSlot[] costumes;
}
```

### 간단한 방식: 토큰에 캐릭터 JSON 담기

클라이언트는 자기 캐릭터 정보를 JSON으로 만들어 토큰으로 보냅니다.

```csharp
CharacterInfo info = LoadMyCharacter();
NetworkManager.Instance.StartClient(JsonUtility.ToJson(info));
```

서버는 JSON을 읽고 검사한 뒤 수락합니다.

```csharp
public class MyNetworkManager : NetworkManager
{
    public override void OnServerAuthenticate(NetworkConnectionToClient conn, AuthenticationRequest request)
    {
        CharacterInfo info = ParseCharacter(request.token);

        if (info == null || !IsValidCharacter(info))
        {
            NetworkServer.ServerRejectAuthentication(conn, "invalid character");
            return;
        }

        conn.authenticationData = info;
        NetworkServer.ServerAcceptAuthentication(conn, string.Empty, false);
    }

    static CharacterInfo ParseCharacter(string json)
    {
        try
        {
            return JsonUtility.FromJson<CharacterInfo>(json);
        }
        catch (ArgumentException)
        {
            return null;
        }
    }
}
```

- `IsValidCharacter`는 게임이 작성합니다. 코스튬 목록이 비어 있지 않은지, 코스튬 ID가 게임 데이터에 있는지 같은 값의 범위를 검사하세요.
- 클라이언트가 만든 값이라 조작할 수 있습니다. 아이템 보유 여부나 장비 능력치처럼 서버가 보증해야 하는 정보는 확실한 방식으로 받으세요.

### 확실한 방식: 인증 서버에서 사용자 정보 받기

클라이언트는 게임 웹 서버에서 받은 티켓을 토큰으로 보냅니다. 서버는 그 티켓을 게임의 인증 서버에 확인하고, 응답으로 받은 사용자 ID와 캐릭터 정보로 수락합니다.

:::warning 확실한 방식에서는 입장 정책을 바꾸세요
입장 정책(`Authentication Policy`)의 기본값 `AllowLegacy`에서는 0.2.6 형식으로 접속한 클라이언트가 `OnServerAuthenticate`를 거치지 않고 들어옵니다. 모든 접속에 티켓 확인을 요구하려면 입장 정책을 `RequireVerifiedIdentity`로 두세요([입장 정책](#입장-정책)).
:::

```csharp
[Serializable]
public class TicketResult
{
    public string userId;
    public CharacterInfo character;
}

public class MyNetworkManager : NetworkManager
{
    public override void OnServerAuthenticate(NetworkConnectionToClient conn, AuthenticationRequest request)
    {
        StartCoroutine(VerifyTicket(conn, request.token));
    }

    IEnumerator VerifyTicket(NetworkConnectionToClient conn, string ticket)
    {
        WWWForm form = new WWWForm();
        form.AddField("ticket", ticket);

        using (UnityWebRequest web = UnityWebRequest.Post("https://my-game.example.com/world-ticket", form))
        {
            yield return web.SendWebRequest();

            if (web.result != UnityWebRequest.Result.Success)
            {
                NetworkServer.ServerRejectAuthentication(conn, "invalid ticket");
                yield break;
            }

            TicketResult result = ParseTicketResult(web.downloadHandler.text);

            if (result == null || string.IsNullOrEmpty(result.userId) || result.character == null || !IsValidCharacter(result.character))
            {
                NetworkServer.ServerRejectAuthentication(conn, "invalid ticket result");
                yield break;
            }

            conn.authenticationData = result.character;
            NetworkServer.ServerAcceptAuthentication(conn, result.userId, true);
        }
    }

    static TicketResult ParseTicketResult(string json)
    {
        try
        {
            return JsonUtility.FromJson<TicketResult>(json);
        }
        catch (ArgumentException)
        {
            return null;
        }
    }
}
```

`ServerAcceptAuthentication(conn, userIdentifier, verified)`의 `userIdentifier`는 서버가 정한 사용자 ID이고, `verified`는 게임이 그 ID를 실제로 확인했는지를 뜻합니다. 중복 로그인 정책은 확인한 ID(`verified = true`)에만 적용됩니다.

- 인증 서버의 응답도 그대로 믿지 말고 검사하세요. 응답을 읽지 못했거나, 사용자 ID가 비었거나, 캐릭터 정보가 없으면 거절합니다.
- `verified = true`인데 `userIdentifier`가 비어 있으면 SDK가 그 접속을 `AuthenticationRejected`로 거절합니다. 확인한 사용자로 들어왔는데 ID가 없으면 중복 로그인 검사에서 빠지기 때문입니다.
- `userIdentifier`는 UTF-8 128바이트까지입니다. 이보다 길면 SDK가 접속을 거절합니다.

### 수락과 거절 규칙

- 두 함수는 Unity 메인 스레드에서 호출해야 합니다. 다른 스레드에서 호출하면 오류 로그를 남기고 무시합니다.
- 한 연결에 대한 결과는 처음 호출한 것 하나만 반영됩니다. 연결이 이미 끊겼거나 시간이 초과된 뒤의 호출은 경고 로그만 남깁니다.
- 결과를 `Authentication Timeout`(기본 30초) 안에 알리지 않으면 서버가 연결을 닫고, 클라이언트는 `AuthenticationTimeout` 사유를 받습니다.
- `OnServerAuthenticate`를 재정의하지 않으면 토큰을 보지 않고 확인하지 않은 접속(`userIdentifier`는 빈 문자열, `identityVerified`는 `false`)으로 받아들입니다. 그래서 입장 정책이 `RequireVerifiedIdentity`이면 모든 접속이 거절됩니다.
- 재정의할 때 `base.OnServerAuthenticate`를 호출하지 마세요. 기본 구현이 그 자리에서 수락하므로 게임의 확인 결과가 반영되지 않습니다.
- `ServerRejectAuthentication`에 넘긴 메시지는 UTF-8 1,024바이트까지 클라이언트에 전달되고, 넘는 부분은 잘립니다.
- 호스트 모드의 로컬 플레이어는 인증을 거치지 않습니다. 인증은 따로 실행한 클라이언트로 시험하세요.

수락된 연결에서 다음 값을 읽을 수 있습니다.

| 속성 | 설명 |
|---|---|
| `conn.userIdentifier` | 서버가 수락할 때 정한 사용자 ID. 확인하지 않은 접속(`identityVerified`가 `false`)의 값은 계정 구분에 쓰지 마세요 |
| `conn.identityVerified` | 게임이 확인한 ID인지 여부 |
| `conn.authenticationData` | 게임이 담아 둔 값(캐릭터 정보 등). 재접속한 연결로 이어집니다 |

:::note
`conn.connectionId`는 SDK가 연결마다 정하는 값이라 재접속하면 바뀝니다. 계정 구분에는 게임이 확인한 `conn.userIdentifier`를 쓰고, 연결 하나에만 필요한 상태는 연결 객체로 구분하세요. 확인한 사용자의 연결은 `NetworkServer.TryGetConnection(userIdentifier, out conn)`으로 찾을 수 있습니다.
:::

### 인증 전 연결

인증이 끝나기 전의 연결은 월드에 들어오지 않은 상태입니다.

- 게임 메시지를 처리하지 않습니다. `requireAuthentication: false`로 등록한 처리기도 불리지 않습니다.
- 씬 변경, `SendToAll` 같은 방송을 받지 않습니다. 수락되면 현재 씬을 받습니다.
- 수락되기 전에 끊긴 연결에는 `OnServerConnect`와 `OnServerDisconnect`가 모두 불리지 않습니다.
- 이 상태에서 클라이언트가 게임 메시지나 Command를 보내면 서버가 연결을 끊습니다. 클라이언트는 `OnClientConnect`가 불린 뒤에 보내세요.

## 접속한 캐릭터 그리기

수락한 연결이 플레이어를 요청하면 서버에서 `OnServerAddPlayer`가 불립니다. 여기서 캐릭터를 만들고, `AddPlayerForConnection`을 호출하기 전에 `conn.authenticationData`의 캐릭터 정보를 SyncVar에 채웁니다. 그러면 캐릭터가 스폰될 때 그 값이 함께 전달되어, 본인과 다른 클라이언트, 나중에 들어온 클라이언트가 모두 `OnStartClient`에서 같은 값을 읽습니다. 서버의 캐릭터도 같은 값을 가지므로 서버 로직은 `OnStartServer`에서 읽으면 됩니다.

```csharp
public class MyNetworkManager : NetworkManager
{
    public GameObject femalePrefab;

    public override void OnServerAddPlayer(NetworkConnectionToClient conn)
    {
        CharacterInfo info = conn.authenticationData as CharacterInfo;
        GameObject prefab = info != null && info.gender == 1 ? femalePrefab : playerPrefab;

        Transform start = GetStartPosition();
        GameObject player = start != null ? Instantiate(prefab, start.position, start.rotation) : Instantiate(prefab);

        if (info != null)
        {
            player.GetComponent<PlayerAppearance>().Setup(info);
        }

        NetworkServer.AddPlayerForConnection(conn, player);
    }
}
```

```csharp
public class PlayerAppearance : NetworkBehaviour
{
    [SerializeField] CharacterView view;

    [SyncVar] int gender;
    readonly SyncDictionary<int, int> costumes = new SyncDictionary<int, int>();

    [Server]
    public void Setup(CharacterInfo info)
    {
        gender = info.gender;

        foreach (CostumeSlot slot in info.costumes)
        {
            costumes[slot.type] = slot.id;
        }
    }

    public override void OnStartClient()
    {
        view.SetGender(gender);

        foreach (KeyValuePair<int, int> costume in costumes)
        {
            view.SetCostume(costume.Key, costume.Value);
        }
    }
}
```

- `CharacterView`는 게임의 외형 표시 컴포넌트입니다.
- 캐릭터 정보에 따라 프리팹이 달라지면(`femalePrefab` 등) 쓰는 프리팹을 모두 NetworkManager의 **Registered Spawnable Prefabs**에 등록하세요. 클라이언트도 같은 프리팹으로 캐릭터를 만듭니다. `OnServerAddPlayer`에서 모든 프리팹을 직접 고른다면 **Player Prefab**은 비워 두어도 됩니다.
- 값을 채우는 때와 읽는 때를 지키세요.
  - SyncVar와 SyncDictionary는 `AddPlayerForConnection` 전에 채워야 스폰과 함께 전달됩니다. 스폰한 뒤에 채우면 다른 클라이언트에는 기본 외형이 먼저 보였다가 바뀝니다.
  - 초기값은 `OnStartClient`에서 읽어 적용합니다. SyncDictionary·SyncList의 콜백(`OnAdd`, `OnSet`, `OnChange` 등)은 스폰 때 받은 초기값에는 불리지 않습니다. SyncVar의 hook은 스폰 때도 값이 기본값과 다르면 `OnStartClient`보다 먼저 불립니다.
  - 클라이언트가 `OnStartClient`에서 Command로 자기 외형을 서버에 보내는 방식은 쓰지 마세요. 다른 클라이언트에는 기본 외형이 먼저 보이고, 클라이언트가 아무 값이나 보낼 수 있습니다.
- 접속한 뒤 외형이 바뀌는 처리(코스튬 변경 등)는 게임이 정합니다. SyncVar hook이나 컬렉션 콜백으로 받아도 되고, [커스텀 메시지](../../advanced/custom-message)를 써도 됩니다.

### 전달 수단 고르기

캐릭터 정보는 모든 클라이언트가 스폰할 때 가지고 있어야 하는 상태이므로, 스폰과 함께 전달되는 수단을 씁니다.

| 수단 | 나중에 들어온 클라이언트 | `OnStartClient`에서 값이 있는가 | 맞는 용도 |
|---|---|---|---|
| SyncVar | 받습니다 | 있습니다 | 성별, 헤어 ID처럼 개수가 정해진 값 |
| SyncList / SyncDictionary | 받습니다 | 있습니다 | 슬롯별 코스튬, 장비 목록 |
| `OnSerialize` / `OnDeserialize` 재정의 | 받습니다 | 있습니다 | 전송 형식을 직접 정하고 싶을 때 |
| 커스텀 메시지 / ClientRpc | 받지 못합니다. 보낸 순간에 받을 대상이던 클라이언트만 받습니다 | 없습니다. 스폰 뒤에 도착합니다 | 효과, 알림 같은 한 번뿐인 이벤트 |

## 입장 정책

`NetworkManager`의 `Authentication Policy`로 어떤 연결을 받을지 정합니다.

| 정책 | 0.2.6 클라이언트 | 0.2.7 클라이언트, 확인하지 않은 접속 | 0.2.7 클라이언트, 확인한 사용자 |
|---|---|---|---|
| `AllowLegacy`(기본) | 받습니다 | 받습니다 | 받습니다 |
| `RejectLegacyClients` | 거절합니다 | 받습니다 | 받습니다 |
| `RequireVerifiedIdentity` | 거절합니다 | 거절합니다(`AuthenticationRejected`) | 받습니다 |

0.2.6 클라이언트는 인증 단계 없이 곧바로 들어오고(`OnServerAuthenticate`가 불리지 않습니다), `identityVerified`는 `false`입니다. 다만 0.2.7은 NetworkTransform·NetworkRigidbody 메시지 형식이 바뀌어, 이 컴포넌트를 쓰는 0.2.6 클라이언트는 위치를 보내기 시작하면 끊깁니다. 서버와 클라이언트는 함께 올리세요([빌드 & 배포](../../build-deploy)).

## 중복 로그인

확인한(`verified = true`) 같은 사용자 ID로 새 로그인이 들어오면 `Duplicate Login Policy`대로 처리합니다. 확인하지 않은 ID에는 적용하지 않습니다. 클라이언트가 보낸 값으로 정한 ID라면, 그 값만 알면 다른 사용자를 끊을 수 있게 되기 때문입니다.

| 정책 | 동작 |
|---|---|
| `ReplaceExisting`(기본) | 기존 연결에 `DuplicateLogin` 사유를 알리고 끊습니다. 새 연결이 들어옵니다. |
| `RejectNew` | 새 연결을 `DuplicateLogin` 사유로 거절합니다. 기존 연결은 그대로입니다. |
| `AllowMultiple` | 둘 다 접속합니다. `TryGetConnection`은 가장 최근에 수락된 연결을 돌려줍니다. |

`ReplaceExisting`에서 기존 플레이어를 어떻게 할지는 `Duplicate Login Player Handling`으로 정합니다.

| 값 | 동작 |
|---|---|
| `Respawn`(기본) | 기존 연결이 끊긴 것과 같은 규칙으로 기존 플레이어를 정리하고 기존 연결을 끊습니다. 새 연결은 평소처럼 플레이어를 만듭니다. |
| `TakeOver` | 새 연결이 기존 플레이어(같은 netId, 위치, NetworkScene 인스턴스, 파티)를 이어받습니다. |

`Respawn`에서는 기존 연결의 `OnServerDisconnect`가 새 로그인을 수락하는 `ServerAcceptAuthentication` 호출 안에서, 기존 플레이어가 남아 있는 상태로 한 번 불립니다. 그 전에 기존 플레이어는 파티와 NetworkScene에서 빠지고, 연결이 실제로 닫힐 때 다시 불리지는 않습니다. 끊길 때 저장하는 코드는 그대로 동작하지만, 새 로그인의 캐릭터 정보를 `OnServerAuthenticate`에서 미리 읽었다면 이 저장보다 앞선 값일 수 있습니다. `TakeOver`에서는 플레이어가 새 연결로 넘어가므로 기존 연결의 `OnServerDisconnect`에서 `conn.identity`가 `null`입니다.

기존 연결을 정리하는 동안(예: 기존 연결의 `OnServerDisconnect` 안에서) 같은 사용자의 다른 로그인을 수락하면 나중에 수락한 로그인이 남고, 처리 중이던 로그인은 `DuplicateLogin` 사유로 거절됩니다. 한 사용자 ID로 접속이 둘 이상 남지 않습니다.

`TakeOver`로 플레이어를 이어받는 연결에는 다음이 달라집니다.

- `OnServerReady` 대신 `OnServerPlayerTakenOver(previous, current, player)`가 불립니다. 플레이어가 일반 씬에 있으면 새 연결의 첫 Ready에서, NetworkScene 인스턴스 안에 있으면 새 클라이언트가 그 씬을 불러와 다시 Ready를 보낸 뒤에 불립니다. 연결별로 들고 있던 게임 상태를 여기서 옮기세요.
- 이어받는 동안 `NetworkServer.AddPlayerForConnection`은 플레이어를 붙이지 않고 `false`를 돌려줍니다. 플레이어는 SDK가 넘겨줍니다.
- 새 연결의 `authenticationData`는 새 로그인에서 담은 값입니다. 이어받은 캐릭터의 SyncVar는 이전 값 그대로이므로, 새 로그인의 캐릭터 정보를 반영하려면 `OnServerPlayerTakenOver`에서 다시 채우세요.

## 재접속

네트워크가 바뀌는 등의 이유로 연결이 끊기면, 같은 프로세스에서 `ReconnectClient()`로 다시 접속할 수 있습니다. 서버는 이전 연결을 곧바로 새 연결로 바꾸고, 플레이어와 인증 상태(`userIdentifier`, `identityVerified`, `authenticationData`)를 그대로 이어줍니다. 고객 인증 훅(`OnServerAuthenticate`)은 다시 불리지 않으므로 티켓을 새로 받을 필요가 없습니다.

```csharp
public override void OnClientDisconnect()
{
    base.OnClientDisconnect();

    switch (NetworkClient.disconnectReason)
    {
        case DisconnectReason.ConnectionLost:
            if (!ReconnectClient())
            {
                ShowLoginScreen();
            }
            break;
        case DisconnectReason.DuplicateLogin:
            ShowMessage("다른 기기에서 로그인했습니다.");
            break;
        case DisconnectReason.AuthenticationRejected:
        case DisconnectReason.AuthenticationTimeout:
        case DisconnectReason.ResumeRejected:
            ShowLoginScreen();
            break;
        case DisconnectReason.HandshakeFailed:
            ShowMessage("서버에 연결할 수 없습니다.");
            break;
    }
}
```

- `ReconnectClient()`는 마지막으로 수락된 접속과 같은 월드·같은 주소로 접속합니다. 다음 경우에는 시도하지 않고 `false`를 돌려줍니다.
  - 아직 로그인한 적이 없을 때
  - 다른 기기의 로그인으로 밀려났을 때(`DuplicateLogin`)
  - 서버가 재접속을 거절했을 때
- `OnClientDisconnect` 안에서 호출해도 됩니다. SDK가 정리를 마친 뒤 다음 프레임에 접속합니다.
- 재접속 정보는 메모리에만 있으므로 앱을 다시 시작하면 `StartClient`로 새로 로그인해야 합니다.
- 서버가 이전 연결을 이미 정리한 뒤에는 `ResumeRejected`로 거절됩니다. 서버는 이전 연결에서 마지막으로 받은 지 90초가 지나면 그 연결을 정리합니다. 이때는 새 티켓으로 `StartClient`를 호출하세요.
- SDK는 스스로 재접속하지 않습니다. 재접속할지는 게임이 정합니다.

## 끊긴 이유

| `DisconnectReason` | 뜻 | 권장 처리 |
|---|---|---|
| `None` | 정상 종료 | - |
| `DuplicateLogin` | 같은 사용자의 새 로그인으로 밀려났거나, `RejectNew`에서 새 로그인이 거절됨 | 안내만 하고 자동으로 다시 로그인하지 않음 |
| `AuthenticationRejected` | 서버가 인증을 거절함 | 로그인 화면 |
| `AuthenticationTimeout` | 서버가 정해진 시간 안에 인증 결과를 내지 못함 | 잠시 뒤 다시 로그인 |
| `ResumeRejected` | 재접속 정보가 서버에 없거나 만료됨 | 새 티켓으로 `StartClient` |
| `Reconnected` | 같은 클라이언트의 재접속으로 이전 연결이 대체됨 | 서버가 이전 연결을 닫을 때 쓰는 사유. 재접속한 클라이언트는 새 연결을 쓰므로 보통 받지 않음 |
| `HandshakeFailed` | 서버와 연결을 맺지 못함(서버 무응답, 서버가 0.2.7보다 낮음, 월드 UUID 미설정 등) | 서버 버전, 네트워크, NetworkManager 설정 확인 |
| `ConnectionLost` | 사유 없이 연결이 끊김 | `ReconnectClient()` |

`NetworkClient.disconnectMessage`에는 서버가 거절할 때 보낸 메시지가 들어 있습니다.

## 0.2.7로 올릴 때 확인할 점

- 서버와 클라이언트를 함께 0.2.7로 올리세요. 0.2.7 클라이언트는 0.2.6 서버에 접속하지 못하고 `HandshakeFailed`로 끝나며, NetworkTransform·NetworkRigidbody를 쓰는 0.2.6 클라이언트는 0.2.7 서버에 위치를 보내기 시작하면 끊깁니다. 자세한 순서는 [빌드 & 배포](../../build-deploy)를 참고하세요.
- `StartClient(useridentifier)`는 `StartClient(token)`으로, `NetworkClient.Connect(address, useridentifier)`는 `NetworkClient.Connect(address, token)`으로 바뀌었습니다. 클라이언트는 사용자 ID를 보내지 않고, 사용자 ID는 서버가 `ServerAcceptAuthentication`에서 정합니다. 0.2.6에서 `StartClient("값")`으로 넘기던 값은 이제 토큰으로 서버에 전달되고, `OnServerAuthenticate`를 재정의하지 않으면 쓰이지 않습니다.
- `conn.connectionId`를 사용자 ID로 쓰던 서버 코드는 게임이 확인한 `conn.userIdentifier`를 쓰도록 바꾸세요.
- unreliable 메시지의 최대 크기가 4바이트 줄었습니다. 최대 크기에 가까운 unreliable 메시지를 보내던 게임은 크기를 확인하세요. reliable 최대 크기는 그대로입니다.
- 직접 만든 Transport가 있으면 `ClientConnect(string address)`와 `ClientConnect(Uri uri)`로 재정의를 바꾸세요. 두 번째 인자(`useridentifier`)가 없어졌습니다.
- `NetworkSceneInstance.lastPlayerLeftTime`은 `DateTime`에서 `NetworkTime.localTime` 기준 초(`double`)로 바뀌었습니다.
- NetworkTransform을 상속한 클래스에서 스냅샷 버퍼(`clientSnapshots`, `serverSnapshots`)에 접근할 수 없습니다.
