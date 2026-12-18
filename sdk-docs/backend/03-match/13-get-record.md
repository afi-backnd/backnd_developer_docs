---
sidebar_label: "매칭 기록 조회"
description: "GetMatchRecord"
---

# GetMatchRecord

public BackendReturnObject **GetMatchRecord**(string **gamerIndate**, MatchType **matchType**, MatchModeType **matchModeType**, string **matchCardIndate**);  
public BackendReturnObject **GetMatchRecord**(string **gamerIndate**, MatchType **matchType**, MatchModeType **matchModeType**, string **matchCardIndate**, int **limit**);  
public BackendReturnObject **GetMatchRecord**(string **gamerIndate**, MatchType **matchType**, MatchModeType **matchModeType**, string **matchCardIndate**, int **limit**, string **offset**);

## 파라미터

| Value           | Type          | Description                                    |
| :-------------- | :------------ | :--------------------------------------------- |
| gamerIndate     | string        | 조회할 유저의 inDate                           |
| matchType       | MatchType     | 조회할 매칭 카드의 매치 타입                   |
| matchModeType   | MatchModeType | 조회할 매칭 카드의 매치 모드 타입              |
| matchCardIndate | string        | 조회할 매칭 카드의 inDate                      |
| limit           | int           | (optional) 조회할 시즌 개수(기본값 10)         |
| offset          | string        | (optional) 페이징 시작점                       |

## 설명

유저의 매칭 카드별 누적 전적을 조회합니다.  
경기 하나하나의 기록이 아니라, 매칭 카드에서 쌓은 승리·무승부·패배 수와 포인트·MMR을 시즌 단위로 합산한 기록입니다.  

- `gamerIndate`에 다른 유저의 inDate를 넣으면 그 유저의 전적을 조회할 수 있습니다. 내 전적은 `Backend.UserInDate`로 조회합니다.  
- `matchType`, `matchModeType`에는 조회할 매칭 카드의 매치 타입과 매치 모드 타입을 넣습니다. 매칭 카드 정보는 [GetMatchList](/sdk-docs/backend/match/get-list)로 확인할 수 있습니다.  
- 시즌 단위가 '기간 없음'인 매칭 카드는 모든 기록이 하나의 row에 담겨 리턴됩니다.  
- 뒤끝 콘솔에서 시즌 단위를 '주간'이나 '월간'으로 설정한 매칭 카드는 시즌마다 row가 하나씩 리턴됩니다.  
- rows는 가장 최근 시즌부터 리턴됩니다.  
  > 시즌 단위가 주간이고 한 달가량의 매칭 기록이 있으면, 0번 인덱스에 4주 차, 1번 인덱스에 3주 차... 순으로 배열이 생성됩니다.  

:::note
GetMatchRecord는 SendQueue로 호출할 수 없습니다. 비동기로 호출하려면 아래 비동기 함수를 사용해 주세요.  
:::

## Example

### 동기

```csharp
Backend.Match.GetMatchRecord(gamerIndate, MatchType.Random, MatchModeType.OneOnOne, matchCardIndate);

Backend.Match.GetMatchRecord(gamerIndate, MatchType.Random, MatchModeType.OneOnOne, matchCardIndate, 10);

Backend.Match.GetMatchRecord(gamerIndate, MatchType.Random, MatchModeType.OneOnOne, matchCardIndate, 10, offset);
```

### 비동기

```csharp
Backend.Match.GetMatchRecord(gamerIndate, MatchType.Random, MatchModeType.OneOnOne, matchCardIndate, (callback) =>
{
    // 이후 처리
});

Backend.Match.GetMatchRecord(gamerIndate, MatchType.Random, MatchModeType.OneOnOne, matchCardIndate, 10, (callback) =>
{
    // 이후 처리
});

Backend.Match.GetMatchRecord(gamerIndate, MatchType.Random, MatchModeType.OneOnOne, matchCardIndate, 10, offset, (callback) =>
{
    // 이후 처리
});
```

## ReturnCase

### Success cases

**기록이 존재하는 경우**  
statusCode : 200  
message : Success  
returnValue : GetReturnValuetoJSON 참조

**기록이 없는 경우**  
statusCode : 200  
message : Success  
returnValue : {"rows":[]}

### Error cases

**matchType에 MatchType.MMR, matchModeType에 MatchModeType.Melee를 넣은 경우**  
statusCode : 400  
errorCode : BadRequestException  
message : MMR 매치 타입은 Melee 매치모드타입을 선택할 수 없습니다.

## GetReturnValuetoJSON

```json
// 랜덤
{
    "rows":
    [
        {
            "victory": { "N": "3" },
            "draw": { "N": "0" },
            "defeat": { "N": "1" },
            "championship": { "N": "3" }, // 1등을 한 횟수
            "partition": { "S": "_match_records_random_OneOnOne_2026-12-17T03:19:45.549Z_" }, // 매치 타입, 매치 모드 타입, 매칭 카드 inDate
            "inDate": { "S": "2026-12-17" }, // 시즌 시작 날짜('기간 없음'의 경우 매칭 카드 생성 날짜)
            "updatedAt": { "S": "2026-12-17T03:40:20.273Z" }, // 기록이 마지막으로 갱신된 시각
            "nickname": { "S": "theBackend" }
        }
    ]
}

// 포인트
{
    "rows":
    [
        {
            "point": { "N": "1000" }, // 포인트
            "victory": { "N": "1" },
            "draw": { "N": "1" },
            "defeat": { "N": "1" },
            "championship": { "N": "1" },
            "partition": { "S": "_match_records_point_OneOnOne_2019-12-01T05:00:00.000Z_" },
            "inDate": { "S": "2019-12-08" },
            "updatedAt": { "S": "2019-12-10T05:32:44.985Z" },
            "nickname": { "S": "theBackend" }
        }
    ]
}

// MMR
{
    "rows":
    [
        {
            "mmr": { "N": "1000" }, // MMR
            "victory": { "N": "1" },
            "draw": { "N": "1" },
            "defeat": { "N": "1" },
            "partition": { "S": "_match_records_mmr_OneOnOne_2019-12-01T05:00:00.000Z_" },
            "inDate": { "S": "2019-12-08" },
            "updatedAt": { "S": "2019-12-10T05:32:44.985Z" },
            "nickname": { "S": "theBackend" }
        }
    ]
}
```

## Sample Code

```csharp
public void GetMyMatchRecord(string matchCardIndate)
{
    var bro = Backend.Match.GetMatchRecord(Backend.UserInDate, MatchType.Random, MatchModeType.OneOnOne, matchCardIndate);

    if (!bro.IsSuccess())
    {
        Debug.LogError("Backend.Match.GetMatchRecord Error : " + bro);
        return;
    }

    LitJson.JsonData rows = bro.FlattenRows();

    for (int i = 0; i < rows.Count; i++)
    {
        string season = rows[i]["inDate"].ToString();
        int victory = int.Parse(rows[i]["victory"].ToString());
        int draw = int.Parse(rows[i]["draw"].ToString());
        int defeat = int.Parse(rows[i]["defeat"].ToString());

        Debug.Log($"{season} 시즌 : {victory}승 {draw}무 {defeat}패");
    }
}
```
