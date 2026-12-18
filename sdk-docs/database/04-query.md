---
sidebar_label: 데이터 조회
description: "데이터 조회"
---

# 데이터 조회

LINQ를 사용하여 직관적이고 강력한 쿼리를 작성할 수 있습니다.

## 기본 조회

### 전체 목록 조회
`ToList()`를 사용하여 테이블의 모든 데이터를 조회합니다.

```csharp
var allUsers = await DBClient.From<User>().ToList();
```

### 단일 항목 조회
`FirstOrDefault()`를 사용하여 조건에 맞는 첫 번째 항목을 조회합니다.

```csharp
var user = await DBClient.From<User>()
    .Where(x => x.Username == "user_001")
    .FirstOrDefault();
```

## 조건 검색 (Where)

`Where` 절을 사용하여 다양한 조건을 조합할 수 있습니다.

:::warning 성능 주의
**인덱스(Index)**나 **기본 키(PrimaryKey)**를 사용하지 않는 조건 검색은 테이블 전체를 탐색하는 **풀 스캔(Full Scan)** 방식으로 처리됩니다.
데이터가 많아질수록 조회 속도가 느려질 수 있으므로, 빈번하게 조회하는 필드는 인덱스로 설정하거나 기본 키를 활용하는 것이 좋습니다. `bool`, `json` 타입 컬럼에는 인덱스를 설정할 수 없습니다. [인덱스 생성 가이드](/guide/console-guide/database/table-editor/#테이블-수정)
:::

```csharp
// 레벨이 10 이상인 유저
var highLevelUsers = await DBClient.From<User>()
    .Where(x => x.Level >= 10)
    .ToList();

// 경험치가 200 초과 1200 미만인 유저
var midUsers = await DBClient.From<User>()
    .Where(x => x.Experience > 200 && x.Experience < 1200)
    .ToList();

// 활성 상태이면서 레벨이 5 초과인 유저
var activeHighLevel = await DBClient.From<User>()
    .Where(x => x.IsActive == true && x.Level > 5)
    .ToList();

// 날짜 비교
var recentUsers = await DBClient.From<User>()
    .Where(x => x.CreatedAt > DateTime.UtcNow.AddDays(-1))
    .ToList();
```

문자열 부분 검색(`Contains`, `StartsWith`, `EndsWith`)은 지원하지 않습니다. 사용할 수 있는 연산자는 [지원하는 연산자](./07-supported-operators.md)를 참고하세요.

## 정렬 및 페이징

### 정렬 (OrderBy / OrderByDescending)

```csharp
// 레벨 내림차순 정렬 (높은 순)
var topUsers = await DBClient.From<User>()
    .OrderByDescending(x => x.Level)
    .ToList();

// 경험치 오름차순 정렬 (낮은 순)
var beginnerUsers = await DBClient.From<User>()
    .OrderBy(x => x.Experience)
    .ToList();
```

### 개수 제한 및 건너뛰기 (Take / Skip)

`Take`와 `Skip`을 조합하여 페이징 기능을 구현할 수 있습니다.

```csharp
// 상위 3명만 조회
var top3 = await DBClient.From<User>()
    .OrderByDescending(x => x.Level)
    .Take(3)
    .ToList();

// 2페이지 조회 (한 페이지당 2명씩일 때, 2명 건너뛰고 2명 조회)
var secondPage = await DBClient.From<User>()
    .OrderBy(x => x.Id)
    .Skip(2)
    .Take(2)
    .ToList();
```

## 집계 (Count / Any)

데이터의 개수를 세거나 존재 여부를 확인할 수 있습니다.

```csharp
// 전체 유저 수
long totalCount = await DBClient.From<User>().Count();

// 조건에 맞는 유저 수
long activeCount = await DBClient.From<User>()
    .Where(x => x.IsActive == true)
    .Count();

// 특정 조건의 데이터 존재 여부 확인
bool hasHighLevel = await DBClient.From<User>()
    .Where(x => x.Level > 10)
    .Any();
```

## 요청 사용량 확인

`Client`의 `LastReadBandwidthMB`, `LastWriteBandwidthMB` 속성으로 마지막으로 끝난 요청이 사용한 읽기(Read)·쓰기(Write) 사용량을 확인할 수 있습니다. `ToList()`, `First()`, `FirstOrDefault()`, `Count()`, `Any()`처럼 결과 객체가 따로 없는 조회의 사용량은 이 속성으로 확인합니다.

```csharp
var users = await DBClient.From<User>()
    .Where(x => x.Level >= 10)
    .ToList();

Debug.Log($"읽기 사용량: {DBClient.LastReadBandwidthMB} MiB, 쓰기 사용량: {DBClient.LastWriteBandwidthMB} MiB");
```

| 속성 | 타입 | 설명 |
|------|------|------|
| `LastReadBandwidthMB` | `double` | 마지막으로 끝난 요청의 읽기(Read) 사용량 |
| `LastWriteBandwidthMB` | `double` | 마지막으로 끝난 요청의 쓰기(Write) 사용량 |

- 단위는 MiB(1 MiB = 1,048,576바이트)입니다.
- 실패한 요청처럼 서버 응답에 사용량 값이 없으면 `0`입니다.
- 조회뿐 아니라 삽입·수정·삭제·트랜잭션 요청이 끝났을 때도 값이 바뀝니다. 삽입·수정·삭제·트랜잭션은 결과 객체(`InsertResult`, `MutationResult`, `TransactionResult`)의 `ReadBandwidthMB`, `WriteBandwidthMB`로도 같은 값을 확인할 수 있습니다.
- 마지막으로 끝난 요청 하나의 값입니다. 여러 요청을 동시에 보내면 어느 요청의 값인지 보장하지 않으므로, 확인할 요청을 `await`로 기다린 직후에 읽으세요.

:::note
`com.backnd.database` 1.0.1 이상에서 사용할 수 있습니다.
:::
