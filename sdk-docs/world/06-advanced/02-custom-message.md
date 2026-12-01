---
sidebar_label: 커스텀 메시지
description: "커스텀 메시지"
---

# 커스텀 메시지

SyncVar, Command, RPC 외에 직접 네트워크 메시지를 정의할 수 있습니다. 플레이어 스폰 전 캐릭터 생성, 로비 통신 등에 활용합니다.

## 예시: 캐릭터 생성

:::tip
로그인할 때 이미 정해진 캐릭터 정보(코스튬, 성별 등)로 바로 그리려면 커스텀 메시지 없이 [인증과 중복 로그인](../../advanced/authentication#접속한-캐릭터-그리기)의 방법을 쓰세요. 이 예시는 접속한 뒤 캐릭터 생성 화면에서 고른 값으로 플레이어를 만드는 경우입니다.
:::

### 1. 메시지 정의

```csharp
public struct CreateCharacterMessage : NetworkMessage
{
    public string characterName;
    public int classId;
}
```

### 2. 서버 - NetworkManager에서 처리

```csharp
public class GameNetworkManager : NetworkManager
{
    [Header("직업별 프리팹")]
    public GameObject warriorPrefab;
    public GameObject magePrefab;
    public GameObject archerPrefab;

    public override void OnStartServer()
    {
        base.OnStartServer();
        NetworkServer.RegisterHandler<CreateCharacterMessage>(OnCreateCharacter);
    }

    void OnCreateCharacter(NetworkConnectionToClient conn, CreateCharacterMessage msg)
    {
        if (conn.identity != null)
        {
            return;
        }

        GameObject prefab = msg.classId switch
        {
            1 => warriorPrefab,
            2 => magePrefab,
            3 => archerPrefab,
            _ => playerPrefab
        };

        Transform startPos = GetStartPosition();
        GameObject player = startPos != null ? Instantiate(prefab, startPos.position, startPos.rotation) : Instantiate(prefab);
        player.GetComponent<Player>().playerName = msg.characterName;

        NetworkServer.AddPlayerForConnection(conn, player);
    }
}
```

- 직업별 프리팹은 NetworkManager의 **Registered Spawnable Prefabs**에 등록합니다.
- `playerName`은 SyncVar입니다. `AddPlayerForConnection`을 호출하기 전에 채워야 모든 클라이언트가 캐릭터를 스폰할 때 같은 값을 받습니다.
- 클라이언트가 보낸 값이므로 이름 길이 같은 값의 범위를 서버에서 검사하세요.

### 3. 클라이언트 - 캐릭터 생성 UI

```csharp
public class CharacterCreateUI : MonoBehaviour
{
    public void OnCreateButtonClick(string name, int classId)
    {
        var msg = new CreateCharacterMessage
        {
            characterName = name,
            classId = classId
        };
        NetworkClient.Send(msg);
    }
}
```

NetworkManager의 **Auto Create Player**는 끄세요. 켜 두면 접속하자마자 기본 플레이어가 만들어져, 이 메시지로 캐릭터를 만들 수 없습니다.

## 서버 → 클라이언트 전송

```csharp
// 메시지 정의
public struct GameResultMessage : NetworkMessage
{
    public bool isWin;
    public int score;
}

// 클라이언트: 핸들러 등록
void Start()
{
    NetworkClient.RegisterHandler<GameResultMessage>(OnGameResult);
}

void OnGameResult(GameResultMessage msg)
{
    Debug.Log($"결과: {(msg.isWin ? "승리" : "패배")}, 점수: {msg.score}");
}

// 서버: 특정 클라이언트에게 전송
[Server]
void SendResult(NetworkConnectionToClient conn, bool win, int score)
{
    conn.Send(new GameResultMessage { isWin = win, score = score });
}
```

## 지원 타입

네트워크 메시지 필드에 사용할 수 있는 타입은 다음과 같습니다.

| 분류         | 타입 목록                                                                 |
| ------------ | ------------------------------------------------------------------------- |
| **기본 타입**    | byte, sbyte, short, ushort, int, uint, long, ulong, float, double, decimal, bool, char, string |
| **Unity 타입**   | Vector2, Vector3, Vector4, Quaternion, Color, Color32, Rect, Plane, Ray  |
| **네트워크 타입**| NetworkIdentity, GameObject, NetworkBehaviour                            |
