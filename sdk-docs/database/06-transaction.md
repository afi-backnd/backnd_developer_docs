---
sidebar_label: 트랜잭션
description: "트랜잭션"
---

# 트랜잭션

트랜잭션은 여러 데이터베이스 작업을 **하나의 원자적(Atomic) 단위**로 묶어 실행하는 기능입니다. 트랜잭션 내의 모든 작업은 **전부 성공하거나 전부 실패**합니다.

## 언제 사용하나요?

- **재화 거래**: 골드 차감과 아이템 지급이 동시에 이루어져야 할 때
- **아이템 합성**: 재료 아이템 삭제와 결과 아이템 지급이 함께 이루어져야 할 때

:::tip 핵심 포인트
트랜잭션을 사용하면 중간에 오류가 발생해도 **데이터 정합성**이 보장됩니다. 예를 들어, 골드를 차감한 후 아이템 지급에 실패하면 골드 차감도 자동으로 취소됩니다.
:::

## 기본 사용법

`Transaction()` 메서드로 트랜잭션 빌더를 생성하고, 작업을 추가한 후 `Commit()`로 실행합니다.

```csharp
var result = await DBClient.Transaction()
    .From<User>().Where(x => x.Id == visitorId).Update(updatedUser)
    .From<Inventory>().Insert(newItem)
    .Commit();

if (result.Success)
{
    Debug.Log($"트랜잭션 성공: {result.OperationCount}개 작업 완료");
}
else
{
    Debug.LogError($"트랜잭션 실패: {result.Error}");
}
```

## 지원 작업

| 작업 | 설명 |
|------|------|
| `Insert(model)` | 새 데이터 삽입 |
| `Update(model)` | 기존 데이터 수정 |
| `Delete()` | 조건에 맞는 데이터 삭제 |
| `Set(field, value)` | 필드 값 지정 |
| `Inc(field, value)` | 숫자 필드 증가 |
| `Dec(field, value)` | 숫자 필드 감소 |
| `Update()` | `Set()`, `Inc()`, `Dec()`로 지정한 필드 수정 |

`Set()`, `Inc()`, `Dec()`로 지정한 수정은 `Update()`를 호출하거나, 다음 `From()`을 호출하거나, 트랜잭션 빌더를 변수에 담아 `Commit()`을 호출할 때 트랜잭션에 추가됩니다.

## 사용 예제

### 재화 거래 (골드로 아이템 구매)

유저의 골드를 차감하고 인벤토리에 아이템을 추가하는 작업을 원자적으로 처리합니다.
이 예제에서 `UserId`는 `UserCurrency` 테이블의 기본 키입니다. 골드가 부족하면 `Where()` 조건에 맞는 행이 없어 트랜잭션 전체가 실패하고, 아이템도 지급되지 않습니다.

```csharp
public async Task<bool> PurchaseItem(string visitorId, string itemCode, long price)
{
    var newItem = new InventoryItem
    {
        ItemCode = itemCode,
        Quantity = 1,
        AcquiredAt = DateTime.UtcNow
    };

    var result = await DBClient.Transaction()
        // 1. 골드 차감 (골드가 가격 이상일 때만)
        .From<UserCurrency>()
            .Where(x => x.UserId == visitorId && x.Gold >= price)
            .Dec(x => x.Gold, price)
        // 2. 아이템 지급
        .From<InventoryItem>()
            .Insert(newItem)
        .Commit();

    return result.Success;
}
```

### 아이템 합성

재료 아이템 두 개를 삭제하고 결과 아이템을 지급합니다. `Id`는 `InventoryItem` 테이블의 기본 키입니다. 재료 아이템 중 하나라도 없으면 트랜잭션 전체가 실패하므로, 재료 없이 결과 아이템만 지급되는 일이 없습니다.

```csharp
public async Task<bool> CombineItems(long materialItemId1, long materialItemId2, string resultItemCode)
{
    var result = await DBClient.Transaction()
        // 1. 첫 번째 재료 아이템 삭제
        .From<InventoryItem>()
            .Where(x => x.Id == materialItemId1)
            .Delete()
        // 2. 두 번째 재료 아이템 삭제
        .From<InventoryItem>()
            .Where(x => x.Id == materialItemId2)
            .Delete()
        // 3. 결과 아이템 지급
        .From<InventoryItem>()
            .Insert(new InventoryItem
            {
                ItemCode = resultItemCode,
                Quantity = 1,
                AcquiredAt = DateTime.UtcNow
            })
        .Commit();

    return result.Success;
}
```

## TransactionResult

`Commit()`는 `TransactionResult` 객체를 반환합니다.

| 속성 | 타입 | 설명 |
|------|------|------|
| `Success` | `bool` | 트랜잭션 성공 여부 |
| `OperationCount` | `int` | 트랜잭션에 포함된 작업 수 |
| `TotalAffectedRows` | `int` | 영향받은 총 행 수 |
| `Message` | `string` | 결과 메시지 |
| `Error` | `string` | 에러 메시지 (실패 시) |
| `ReadBandwidthMB` | `double` | 트랜잭션이 사용한 읽기(Read) 사용량. 단위는 MiB이며, 실패했거나 서버 응답에 값이 없으면 `0` |
| `WriteBandwidthMB` | `double` | 트랜잭션이 사용한 쓰기(Write) 사용량. 단위는 MiB이며, 실패했거나 서버 응답에 값이 없으면 `0` |

`ReadBandwidthMB`, `WriteBandwidthMB`는 `com.backnd.database` 1.0.1 이상에서 사용할 수 있습니다. 자세한 내용은 [요청 사용량 확인](./04-query.md#요청-사용량-확인)을 참고하세요.

```csharp
var result = await DBClient.Transaction()
    .From<User>().Where(x => x.Id == 1).Update(user)
    .From<Inventory>().Insert(item)
    .Commit();

if (result.Success)
{
    Debug.Log($"성공! {result.OperationCount}개 작업, {result.TotalAffectedRows}행 변경, 쓰기 사용량: {result.WriteBandwidthMB} MiB");
}
else
{
    Debug.LogError($"실패: {result.Error}");
    // 모든 작업이 자동으로 롤백됨
}
```

## OfCurrentUser()

`UserTable`에서 현재 로그인한 유저의 데이터만 대상으로 작업할 때 사용합니다.
트랜잭션 안의 수정과 삭제에는 기본 키 조건이 필요하므로 `Where()`로 기본 키도 함께 지정합니다.

```csharp
var result = await DBClient.Transaction()
    .From<UserCurrency>()
        .OfCurrentUser()
        .Where(x => x.UserId == visitorId)
        .Dec(x => x.Gold, 1000)
    .From<InventoryItem>()
        .Insert(newItem)
    .Commit();
```

## 제한사항

:::warning 트랜잭션 제한
- **최대 작업 수**: 트랜잭션당 최대 **100개** 작업까지 지원됩니다.
- **지원 작업**: INSERT, UPDATE, DELETE만 지원됩니다. SELECT는 트랜잭션에 포함할 수 없습니다.
- **WHERE 조건**:
  - `Delete()`, `Set()`, `Inc()`, `Dec()`: `Where()`에 기본 키의 모든 컬럼을 `==` 조건으로 지정해야 합니다. 다른 조건은 `&&`로 더할 수 있습니다.
  - `Update(model)`: `Where()`가 없으면 모델의 PrimaryKey로 자동 생성됩니다. `Where()`를 지정할 때는 기본 키 조건이 포함되어야 합니다.
  - `Where()` 조건에 맞는 행이 없으면 트랜잭션 전체가 실패합니다.
- **같은 행 중복 작업 불가**: 한 트랜잭션에서 같은 행을 두 번 이상 대상으로 할 수 없습니다.
- **동일 필드 중복 수정 불가**: 같은 작업 내에서 동일한 필드를 여러 번 수정할 수 없습니다.
:::

```csharp
// 잘못된 예: 동일 필드 중복 수정
await DBClient.Transaction()
    .From<User>()
        .Where(x => x.Id == visitorId)
        .Inc(x => x.Gold, 100)
        .Inc(x => x.Gold, 50)  // 오류 발생
        .Update()
    .Commit();

// 올바른 예: 한 번에 합산하여 수정
await DBClient.Transaction()
    .From<User>()
        .Where(x => x.Id == visitorId)
        .Inc(x => x.Gold, 150)  // 100 + 50
        .Update()
    .Commit();
```
