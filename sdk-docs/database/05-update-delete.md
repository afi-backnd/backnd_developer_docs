---
sidebar_label: 데이터 수정 및 삭제
description: "데이터 수정 및 삭제"
---

# 데이터 수정 및 삭제

데이터베이스에 저장된 데이터를 수정하거나 삭제하는 방법을 설명합니다.

:::warning 성능 주의
`Where` 절을 사용하여 대상을 특정할 때, **인덱스(Index)**나 **기본 키(PrimaryKey)**를 사용하지 않으면 테이블 전체를 탐색하는 **풀 스캔(Full Scan)** 방식으로 처리됩니다.
데이터가 많아질수록 작업 속도가 느려질 수 있으므로 주의가 필요합니다. `bool`, `json` 타입 컬럼에는 인덱스를 설정할 수 없습니다. [인덱스 생성 가이드](/guide/console-guide/database/table-editor/#테이블-수정)
:::

## 데이터 수정 (Update)

데이터를 수정하려면 먼저 대상을 특정한 후 `Update` 메서드를 호출해야 합니다.

### 단일 객체 수정

일반적으로 데이터를 조회한 후, 값을 변경하고 다시 저장하는 방식을 사용합니다.
`Update(model)`은 기본 키를 제외한 모든 컬럼을 전달한 객체의 값으로 덮어씁니다.

```csharp
// 1. 수정할 유저 조회
var user = await DBClient.From<User>()
    .Where(x => x.Username == "user_001")
    .FirstOrDefault();

if (user != null)
{
    // 2. 값 변경
    user.Level = 5;
    user.Experience = 1000;
    user.LastLogin = DateTime.UtcNow;

    // 3. 변경된 내용 저장 (ID를 기준으로 업데이트)
    var result = await DBClient.From<User>()
        .Where(x => x.Id == user.Id)
        .Update(user);

    Debug.Log($"업데이트 완료: {result.AffectedRows}행 영향");
}
```

### 특정 필드만 수정

특정 필드만 수정하려면, 수정할 필드만 `Set` 메서드로 지정할 수 있습니다.

```csharp
// 특정 필드만 수정
var result = await DBClient.From<User>()
    .Where(x => x.Id == targetId)
    .Set(x => x.Level, 10)
    .Set(x => x.Experience, 5000)
    .Update();

Debug.Log($"업데이트 완료: {result.AffectedRows}행 영향");
```

### 조건부 일괄 수정

특정 조건에 맞는 데이터를 한 번에 수정할 수도 있습니다.

```csharp
// 비활성 유저를 모두 활성화 상태로 변경
var result = await DBClient.From<User>()
    .Where(x => x.IsActive == false)
    .Set(x => x.IsActive, true)
    .Update();

Debug.Log($"{result.AffectedRows}명의 유저가 활성화되었습니다.");
```

:::warning
일부 필드만 채운 객체를 `Update(model)`에 전달하면 채우지 않은 컬럼도 그 객체의 값(`0`, `false`, `null` 등)으로 덮어씁니다. 일부 필드만 수정할 때는 `Set()`을 사용하세요.
:::

## MutationResult

`Update()`, `Delete()` 메서드는 `MutationResult` 객체를 반환합니다.

| 속성 | 타입 | 설명 |
|------|------|------|
| `AffectedRows` | `int` | 영향받은 행 수 |
| `Operation` | `string` | 실행된 작업 타입 ("UPDATE", "DELETE") |
| `Message` | `string` | 결과 메시지 |
| `ReadBandwidthMB` | `double` | 이 요청이 사용한 읽기(Read) 사용량. 단위는 MiB이며, 서버 응답에 값이 없으면 `0` |
| `WriteBandwidthMB` | `double` | 이 요청이 사용한 쓰기(Write) 사용량. 단위는 MiB이며, 서버 응답에 값이 없으면 `0` |

`ReadBandwidthMB`, `WriteBandwidthMB`는 `com.backnd.database` 1.0.1 이상에서 사용할 수 있습니다. 자세한 내용은 [요청 사용량 확인](./04-query.md#요청-사용량-확인)을 참고하세요.

```csharp
var result = await DBClient.From<User>()
    .Where(x => x.Id == targetId)
    .Update(user);

if (result.AffectedRows > 0)
{
    Debug.Log("업데이트 성공!");
}
else
{
    Debug.Log("업데이트할 데이터가 없습니다.");
}
```

## 산술 연산자 (Inc / Dec)

데이터를 조회하지 않고 직접 숫자 필드를 증가(Increment)하거나 감소(Decrement)할 수 있습니다.  

### 언제 사용하나요?

- **카운터/누적치 갱신**
- **소모/차감 처리**
- **동시성 환경**

`Update()`로 값을 직접 덮어쓰는 방식은 보통 **조회 → 값 계산 → 저장** 흐름이 필요합니다. 반면 `Inc()`/`Dec()`는 서버에서 **증감 연산을 바로 적용**하므로, 값 덮어쓰기 방식보다 충돌 가능성을 줄일 수 있습니다.

:::tip 핵심 포인트
- **조회 없이 증감**: 네트워크/처리 비용 감소
- **원자적(Atomic) 처리**: 한 번의 실행으로 여러 필드를 함께 갱신
:::

### 예시: 내 점수 및 전적 반영 (Inc / Dec)

쓰기 권한이 `SELF`인 유저 테이블에서 내 점수와 전적을 함께 갱신하는 예제입니다. 쓰기 권한이 `SELF`이면 다른 유저의 행은 수정되지 않습니다.

:::warning 다른 유저의 데이터는 서버에서 갱신하세요
쓰기 권한에 `OTHERS`를 주면 모든 게임 클라이언트가 다른 유저의 행을 수정할 수 있습니다. 상대 유저의 전적처럼 다른 유저의 값을 바꾸거나, 승패처럼 서버가 검증해야 하는 결과를 반영할 때는 클라이언트에서 처리하지 말고 결과를 검증한 뒤 [뒤끝펑션](/sdk-docs/function/backnd-features/database)에서 갱신하세요.
:::

```csharp
[Table("battle_record", TableType.UserTable, ClientAccess = true, ReadPermissions = new[] { TablePermission.SELF }, WritePermissions = new[] { TablePermission.SELF })]
public class BattleRecord : BaseModel
{
    [PrimaryKey]
    [Column(NotNull = true)]
    public string InDate { get; set; } // 유저 식별자 (inDate)

    [Column(NotNull = true, DefaultValue = "1000")]
    public int MMR { get; set; } = 1000;

    [Column(NotNull = true, DefaultValue = "0")]
    public int Wins { get; set; } = 0;

    [Column(NotNull = true, DefaultValue = "0")]
    public int Losses { get; set; } = 0;
}

// 승리 처리 예시: 내 점수와 승리 횟수 증가
await DBClient.From<BattleRecord>()
    .Where(x => x.InDate == myInDate)
    .Inc(x => x.MMR, scoreChange)
    .Inc(x => x.Wins, 1)
    .Update();

// 패배 처리 예시: 내 점수 감소와 패배 횟수 증가
await DBClient.From<BattleRecord>()
    .Where(x => x.InDate == myInDate)
    .Dec(x => x.MMR, scoreChange)
    .Inc(x => x.Losses, 1)
    .Update();
```

### 사용 규칙 및 주의사항

- **숫자 필드만 지원**: `int`, `long`, `float`, `double` 등 숫자 타입 컬럼에만 사용하세요.
- **반드시 `Update()` 호출**: `Inc()`/`Dec()`를 체이닝한 뒤 `Update()`를 호출해야 실제로 반영됩니다.
- **`Where()` 조건 필요**: `Set()`/`Inc()`/`Dec()` 뒤에 호출하는 `Update()`는 `Where()` 조건이 없으면 예외가 발생합니다.

## 데이터 삭제 (Delete)

`Delete` 메서드를 사용하여 조건에 맞는 데이터를 삭제합니다.

### 단일 삭제

```csharp
// ID가 특정 값인 유저 삭제
var result = await DBClient.From<User>()
    .Where(x => x.Id == targetId)
    .Delete();

Debug.Log($"삭제 완료: {result.AffectedRows}행 영향");
```

### 조건부 일괄 삭제

```csharp
// 레벨이 1 미만인 모든 유저 삭제
var result = await DBClient.From<User>()
    .Where(x => x.Level < 1)
    .Delete();

Debug.Log($"{result.AffectedRows}명의 유저가 삭제되었습니다.");
```
