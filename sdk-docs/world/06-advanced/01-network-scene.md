---
sidebar_label: NetworkScene
description: "NetworkScene"
---

# NetworkScene

파티별 전용 던전, 개인 공간 등 독립적인 NetworkScene을 생성하고 관리합니다.

`NetworkClient.LoadNetworkScene()` 한 줄로 NetworkScene 생성, 플레이어 이동, 빈 NetworkScene 정리까지 자동으로 처리됩니다.

## 사용 사례

- **인스턴스 던전**: 파티별 전용 던전
- **개인 공간**: 플레이어별 하우징/개인 영역
- **매칭 기반 게임**: PvP 아레나, 미니게임 등

## 설정

### 1. NetworkManager에 씬 등록

NetworkManager Inspector의 **Network Scenes** 배열에 NetworkScene으로 사용할 씬을 추가합니다.

```csharp
[Serializable]
public class NetworkScene
{
    public string scene;              // 씬 경로
    public int maxPlayers;            // 최대 플레이어 수
    public bool clientLoadAdditive;   // 클라이언트 Additive 로드 여부
}
```

### 2. Inspector 설정 항목

| 항목 | 설명 |
|------|------|
| **Scene** | NetworkScene으로 사용할 씬 선택 |
| **Max Players** | 해당 NetworkScene의 최대 동시 접속자 |
| **Client Load Additive** | 클라이언트의 씬 로드 방식 |

### 3. Client Load Additive 옵션

| 값 | 동작 | 사용 사례 |
|----|------|----------|
| `false` | 기존 씬 교체 (Normal) | 독립적인 던전 씬 |
| `true` | 기존 씬 유지 + 추가 로드 (Additive) | UI/매니저 씬을 유지해야 할 때 |

**Additive 구조 예시:**
```
GameScene (UI, 매니저 - 항상 유지)
├── FieldScene (Additive)
└── DungeonScene (Additive - 입장/퇴장)
```

### 4. Build Settings

네트워크 씬은 반드시 **Build Settings**에 포함되어야 합니다.

## API

### 씬 입장

```csharp
public static void NetworkClient.LoadNetworkScene(string sceneName, List<ulong> playerNetIds = null)
```

| 파라미터 | 설명 |
|---------|------|
| `sceneName` | NetworkManager의 Network Scenes에 등록된 씬 이름 |
| `playerNetIds` | 함께 입장할 플레이어들의 NetID (선택) |

- 요청자는 **자동으로 추가**되므로 `playerNetIds`에 포함하지 않아도 됩니다.
- `playerNetIds`가 null이거나 비어 있으면 요청자 혼자 입장합니다.
- 다른 플레이어를 함께 데려가려면 다음 조건을 모두 만족해야 합니다. 하나라도 어긋나면 요청 전체가 거절되고 `NetworkSceneErrorMessage`가 옵니다.
  - 요청자가 파티장이어야 합니다.
  - `playerNetIds`의 플레이어가 모두 요청자의 파티원이어야 합니다.
  - 함께 입장할 플레이어가 모두 접속 중이고, 요청자와 같은 장면(같은 NetworkScene 인스턴스 또는 둘 다 NetworkScene 밖)에 있어야 합니다.
- 다른 오브젝트의 자식으로 붙어 있는 플레이어(탈것에 탄 상태 등)는 장면을 옮길 수 없습니다. 입장과 퇴장 모두 먼저 부모에서 떼어 내야 합니다.
- 씬에 배치된 오브젝트를 플레이어로 쓰는 경우(`AddPlayerForConnection`에 씬 오브젝트를 넘긴 경우)에는 장면을 옮길 수 없습니다. 플레이어는 프리팹으로 스폰해야 합니다.
- 서버는 씬을 다 불러온 뒤 이동 직전에 위 조건을 다시 확인합니다. 그사이 요청자나 동반자가 접속을 끊었거나, 파티를 떠났거나, 다른 장면으로 옮겼으면 아무도 입장하지 않습니다. 이때 요청자가 접속 중이면 `NetworkSceneErrorMessage`를 보내고, 불러온 씬은 내립니다.
- NetworkScene 인스턴스 안에서 다른 인스턴스로 바로 옮길 수 있습니다. 이전 인스턴스의 참가자에서 빠지고, 클라이언트는 이전 인스턴스의 오브젝트를 지운 뒤 새 인스턴스로 전환합니다.
  - 둘 다 `clientLoadAdditive`가 `true`이고 씬이 다르면 클라이언트가 새 씬을 불러온 뒤 이전 씬을 언로드합니다. 같은 씬이면 클라이언트에 이미 있는 씬을 그대로 씁니다.
  - `clientLoadAdditive`가 `false`인 인스턴스에서 `true`인 인스턴스로는 바로 옮길 수 없습니다. 먼저 퇴장한 뒤 입장해야 합니다.
- 인스턴스를 떠나는 플레이어가 그 인스턴스의 씬 오브젝트에 가지고 있던 클라이언트 권한은 해제됩니다. 프리팹으로 스폰한 소유 오브젝트의 권한은 그대로 둡니다.
- 인스턴스 참가자(`NetworkSceneInstance.playerNetIds`)는 정리 주기마다 그 씬에 실제로 있는 플레이어 기준으로 다시 계산합니다. 게임 코드가 플레이어 오브젝트를 교체해도 인스턴스가 비었다고 잘못 판정하지 않습니다.

### 서버에서 입장시키기

매칭 결과처럼 파티가 아닌 묶음을 입장시킬 때는 서버 코드에서 호출합니다.

```csharp
public static bool NetworkSceneManager.LoadNetworkScene(string sceneName, IReadOnlyList<NetworkConnectionToClient> players)
```

| 파라미터 | 설명 |
|---------|------|
| `sceneName` | NetworkManager의 Network Scenes에 등록된 씬 이름 |
| `players` | 입장시킬 플레이어의 연결. 모두 접속 중이고 플레이어 오브젝트가 있어야 합니다 |

- 서버에서만 호출합니다. 파티 조건과 "같은 장면" 조건은 보지 않습니다. 다른 조건(접속, 스폰된 플레이어 오브젝트, 부모에 붙지 않은 상태, `clientLoadAdditive`가 `false`인 인스턴스에서 `true`인 인스턴스로 바로 옮기지 않기)은 클라이언트 요청과 같습니다.
- 씬 이름이 없거나, `players`가 비었거나, 위 조건을 만족하지 않는 연결이 있거나, `maxPlayers`를 넘으면 `false`를 반환하고 아무것도 하지 않습니다.
- `true`는 입장 작업을 예약했다는 뜻입니다. 씬을 불러오는 중에 실패하면 서버 로그에 오류가 남습니다.
- 씬을 불러오는 동안 접속을 끊었거나 위 조건을 벗어난 플레이어만 빼고 입장시킵니다. 남은 플레이어가 없으면 씬을 불러오지 않거나, 불러온 씬을 내립니다.

```csharp
[Server]
void StartArena(List<NetworkConnectionToClient> matchedPlayers)
{
    if (!NetworkSceneManager.LoadNetworkScene("Arena", matchedPlayers))
    {
        Debug.LogError("아레나 입장 실패");
    }
}
```

### 씬 퇴장

```csharp
public static void NetworkClient.UnloadNetworkScene()
```

- 현재 NetworkScene에서 퇴장합니다.
- 씬 핸들은 내부적으로 관리되므로 별도 저장이 불필요합니다.
- `clientLoadAdditive`가 `true`면 클라이언트가 인스턴스 씬을 언로드합니다. `false`면 서버의 현재 메인 씬(활성 씬)으로 전환합니다. Online Scene 설정이 비어 있어도 퇴장할 수 있습니다.

## 사용 예시

### 솔로 던전 입장

```csharp
public class DungeonEntrance : MonoBehaviour
{
    public void EnterDungeon()
    {
        NetworkClient.LoadNetworkScene("Dungeon_Forest");
    }
}
```

### 파티 던전 입장

```csharp
public class DungeonEntrance : MonoBehaviour
{
    public void EnterDungeonWithParty()
    {
        if (!NetworkClient.Party.IsInParty)
        {
            Debug.Log("파티에 먼저 가입하세요");
            return;
        }

        // 파티장만 호출할 수 있고, 파티원이 모두 같은 씬에 있어야 합니다
        NetworkClient.Party.LoadNetworkScene("Dungeon_Raid");
    }
}
```

### 던전 퇴장

```csharp
public class DungeonExit : MonoBehaviour
{
    public void ExitDungeon()
    {
        NetworkClient.UnloadNetworkScene();
    }
}
```

## NetworkScene 내 오브젝트 스폰

NetworkScene에서 오브젝트를 스폰할 때는 `NetworkServer.SpawnInNetworkScene()`을 사용합니다.

```csharp
public static void NetworkServer.SpawnInNetworkScene(GameObject obj, GameObject root, NetworkConnection ownerConnection = null)
```

| 파라미터 | 설명 |
|---------|------|
| `obj` | 스폰할 오브젝트 |
| `root` | 씬을 참조할 기준 오브젝트 (해당 오브젝트가 속한 씬에 스폰됨) |
| `ownerConnection` | 소유자 연결 (선택) |

```csharp
public class DungeonSpawner : NetworkBehaviour
{
    public GameObject monsterPrefab;
    public Transform[] spawnPoints;

    public override void OnStartServer()
    {
        SpawnMonsters();
    }

    [Server]
    void SpawnMonsters()
    {
        foreach (var point in spawnPoints)
        {
            GameObject monster = Instantiate(monsterPrefab, point.position, point.rotation);

            // 현재 오브젝트(this.gameObject)가 속한 씬에 스폰
            NetworkServer.SpawnInNetworkScene(monster, gameObject);
        }
    }
}
```

## 플레이어 스폰 위치

NetworkScene에 `NetworkStartPosition` 컴포넌트를 배치하면 입장한 플레이어가 해당 위치에 자동 배치됩니다.

- **Random**: 여러 NetworkStartPosition 중 무작위 선택
- **RoundRobin**: 순차 선택 (현재 구현에서는 첫 번째 사용)

NetworkStartPosition이 없으면 플레이어 위치가 변경되지 않습니다.

## 에러 처리

```csharp
public class SceneErrorHandler : MonoBehaviour
{
    void Start()
    {
        NetworkClient.RegisterHandler<NetworkSceneErrorMessage>(OnSceneError);
    }

    void OnSceneError(NetworkSceneErrorMessage msg)
    {
        Debug.LogError($"씬 에러: {msg.errorMessage}");
    }
}
```

### 에러 메시지

| 에러 | 원인 |
|------|------|
| `Scene '{name}' is not in the build settings.` | 등록된 씬이 Build Settings에 없음 |
| `NetworkScene '{name}' not found.` | NetworkManager에 씬이 등록되지 않음 |
| `Scene '{name}' is full. Max players: {maxPlayers}` | maxPlayers 초과 |
| `No player identity.` | 요청자의 플레이어 오브젝트가 없음 |
| `Only the party leader can bring other players.` | 파티장이 아닌 플레이어가 다른 플레이어를 데려가려 함 |
| `Player {netId} is not in your party.` | 요청자의 파티원이 아닌 플레이어가 목록에 있음 |
| `Player {netId} is not connected.` | 목록의 플레이어가 접속 중이 아님 |
| `Player {netId} is not in the same scene.` | 목록의 플레이어가 요청자와 다른 씬에 있음 |
| `Your scene changed while '{name}' was loading.` | 씬을 불러오는 동안 요청자가 다른 장면으로 옮겨 입장이 취소됨 |
| `Leave the current network scene before entering '{name}'.` | `clientLoadAdditive`가 `false`인 인스턴스에서 `true`인 인스턴스로 바로 옮기려 함 |
| `Player {netId} cannot change scenes while attached to another object.` | 입장·퇴장할 플레이어가 다른 오브젝트의 자식으로 붙어 있음 |
| `Player {netId} is a scene object and cannot change scenes.` | 입장·퇴장할 플레이어가 씬에 배치된 오브젝트임 |
| `You are not part of this scene.` | 해당 씬에 없는 플레이어가 퇴장 요청 |
| `Scene with handle {handle} not found.` | 유효하지 않은 씬 핸들로 퇴장 요청 |
| `No scene to return to.` | `clientLoadAdditive`가 `false`인 인스턴스에서 퇴장하는데, 서버의 활성 씬이 런타임에 만든 씬이라 경로가 없음 |

## 자동 정리

빈 NetworkScene은 자동으로 정리됩니다. 플레이어가 없는 NetworkScene은 약 30초 뒤 서버에서 자동으로 언로드됩니다. 이 시간은 서버 실행 시간 기준이라 서버 시계가 조정돼도 달라지지 않습니다.

## 전체 예시

```csharp
public class DungeonManager : MonoBehaviour
{
    [Header("던전 설정")]
    public string dungeonSceneName = "Dungeon_Boss";
    public int requiredPlayers = 4;

    void Start()
    {
        // 에러 핸들러 등록
        NetworkClient.RegisterHandler<NetworkSceneErrorMessage>(OnSceneError);
    }

    // 던전 입장
    public void EnterDungeon()
    {
        if (!NetworkClient.Party.IsInParty)
        {
            Debug.Log("파티에 먼저 가입하세요");
            return;
        }

        if (NetworkClient.Party.MemberCount < requiredPlayers)
        {
            Debug.Log($"최소 {requiredPlayers}명 필요");
            return;
        }

        // 파티장만 호출할 수 있고, 파티원이 모두 같은 씬에 있어야 합니다
        NetworkClient.Party.LoadNetworkScene(dungeonSceneName);
    }

    // 던전 퇴장
    public void ExitDungeon()
    {
        NetworkClient.UnloadNetworkScene();
    }

    void OnSceneError(NetworkSceneErrorMessage msg)
    {
        Debug.LogError(msg.errorMessage);
    }
}
```

:::note
1. NetworkScene은 **Build Settings**에 포함되어야 합니다
2. 씬 내 오브젝트 스폰 시 `NetworkServer.SpawnInNetworkScene()` 사용
3. `NetworkStartPosition` 배치로 플레이어 스폰 위치 지정
4. 빈 NetworkScene은 자동 정리
:::
