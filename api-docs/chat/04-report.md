---
sidebar_label: 신고
description: "신고"
---

# 신고

신고 목록을 조회할 수 있습니다.

### 신고 목록 가져오기

#### HTTP request

```js
GET https://platformapi.thebackend.io/chat/v1/report_list
```

#### Responses

최근 90일 동안 접수된 신고를 오래된 순서로 반환합니다. 신고가 없으면 빈 배열(`[]`)을 반환합니다.

```json title="Status: 200 OK"
[
  {
    "report_id":       152,
    "to_gamer_id":     "0",
    "to_gamer_name":   "a0",
    "from_gamer_id":   "1",
    "from_gamer_name": "a1",
    "message":         "XXXXXXXXXXXXXXXXXX",
    "keyword":         "INAPPROPRIATE",
    "reason":          "비속어 및 성적 발언",
    "status":          0,
    "value":           0,
    "update_at":       "",
    "create_at":       "2024-06-17T09:50:23.123Z"
  }
]
```

| Property name  | Type           | Description           |
| :------------ | :--------------- |:--------------- |
| report_id | number | 신고된 메시지의 번호. 신고마다 붙는 고유 번호가 아니므로 같은 메시지가 여러 번 신고되면 같은 값이 반복됩니다. 귓속말 신고는 0입니다. |
| to_gamer_id | string | 신고된 유저의 `gamer_id` |
| to_gamer_name | string | 신고된 유저의 닉네임 |
| from_gamer_id | string | 신고한 유저의 `gamer_id` |
| from_gamer_name | string | 신고한 유저의 닉네임 |
| message | string | 신고된 메시지 |
| keyword | string | 신고 사유의 Key. 콘솔의 [신고 설정](/guide/console-guide/chat/settings#신고)에서 지정한 값입니다. |
| reason | string | 신고 사유 |
| status | number | 처리 상태. 신고 직후에는 0입니다. |
| value | number | 처리 값. 신고 직후에는 0입니다. |
| update_at | string | 처리 정보가 바뀐 시각. 바뀐 적이 없으면 빈 문자열입니다. |
| create_at | string | 신고 시각(UTC, `YYYY-MM-DDTHH:MM:SS.sssZ`) |

#### Error

공통 오류만 발생합니다. [오류 응답](/api-docs/chat/intro#오류-응답)을 확인하세요.
