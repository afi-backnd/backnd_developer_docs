---
sidebar_label: 유저 제재
description: "유저 제재"
---

# 유저 제재

제재된 유저의 목록을 조회하거나,  
특정 유저에게 채팅 금지를 적용하고 해제할 수 있습니다.

채팅 금지된 유저는 채널에 입장하고 메시지를 받을 수 있지만 채팅 메시지를 보낼 수 없습니다. 메시지를 보내면 SDK에서 `CHAT_BAN` 오류와 남은 금지 시간을 받습니다. 자세한 내용은 [Unity SDK 에러](/sdk-docs/chat/error)를 확인하세요.

### 제재된 유저 목록 가져오기

#### HTTP request

```js
GET https://platformapi.thebackend.io/chat/v1/block_user_list
```

#### Responses

채팅 금지를 적용한 유저 목록을 반환합니다. 제재된 유저가 없으면 빈 배열(`[]`)을 반환합니다.

```json title="Status: 200 OK"
[
  {
    "gamer_id": "1234",
    "count": 1,
    "start_time": "2024-06-20T12:06:34Z",
    "end_time": "2024-06-21T12:06:34Z"
  }
]
```

| Property name  | Type           | Description           |
| :------------ | :--------------- |:--------------- |
| gamer_id | string | 유저의 고유 아이디 |
| count | number | 채팅 금지를 적용한 횟수 |
| start_time | string | 마지막으로 채팅 금지를 적용한 시각(UTC) |
| end_time | string | 채팅 금지가 끝나는 시각(UTC). 채팅 금지를 해제하면 해제한 시각으로 바뀝니다. |

:::info
채팅 금지 기간이 끝났거나 해제된 유저도 목록에 남습니다. 현재 채팅 금지 중인지는 `end_time`이 현재 시각보다 뒤인지로 확인하세요.
:::

#### Error

공통 오류만 발생합니다. [오류 응답](/api-docs/chat/intro#오류-응답)을 확인하세요.

------

### 특정 유저에게 채팅 금지 제재하기

#### HTTP request

```js
PUT https://platformapi.thebackend.io/chat/v1/block_user_chat
```

#### Request body

| Property name  | Type           | Description           |
| :------------ | :--------------- |:--------------- |
| gamer_id     | string                | 유저의 고유 아이디(45바이트 이하). 커스텀 인증을 사용하는 경우 인증 서버가 반환한 `uid`입니다.               |
| days     | number                | 제재 일수. 1~100 또는 9999를 입력합니다.                |

```json
{
  "gamer_id": "1234",
  "days": 3
}
```

- 채팅 금지는 바로 적용되어, 유저가 다음에 보내는 메시지부터 막힙니다.
- 이미 채팅 금지 중인 유저에게 다시 요청하면 기간이 더해지지 않고 요청한 시각부터 `days`일 동안으로 다시 설정되며, `count`가 1 늘어납니다.
- 뒤끝 인증을 사용하는 프로젝트에서는 가입된 유저의 `gamer_id`만 입력할 수 있습니다. [신고 목록](/api-docs/chat/report)의 `to_gamer_id`를 그대로 사용할 수 있습니다.

#### Responses

성공하면 요청 본문을 그대로 반환합니다.

```json title="Status: 200 OK"
{
  "gamer_id": "1234",
  "days": 3
}
```

#### Error

| HTTP 상태 | code | message | 원인 |
| :-- | :-- | :-- | :-- |
| 400 | 400101 | `gamer_id is required` | `gamer_id`를 입력하지 않은 경우입니다. |
| 400 | 400101 | `gamer_id is too long` | `gamer_id`가 45바이트를 넘는 경우입니다. |
| 400 | 400101 | `days is required` | `days`를 입력하지 않았거나 0 이하인 경우입니다. |
| 400 | 400901 | `days is too big` | `days`가 1~100 또는 9999가 아닌 경우입니다. |
| 400 | 400901 | `The user is not found` | 뒤끝 인증을 사용하는 프로젝트에서 `gamer_id`에 해당하는 유저가 없는 경우입니다. |

공통 오류는 [오류 응답](/api-docs/chat/intro#오류-응답)을 확인하세요.

------

### 특정 유저의 채팅 금지 해제하기

#### HTTP request

```js
DELETE https://platformapi.thebackend.io/chat/v1/block_user_chat
```

#### Request body

| Property name  | Type           | Description           |
| :------------ | :--------------- |:--------------- |
| gamer_id     | string                | 유저의 고유 아이디               |

```json
{
  "gamer_id": "1234"
}
```

해제하면 `end_time`이 해제한 시각으로 바뀌고, 유저는 바로 메시지를 보낼 수 있습니다.

#### Responses

성공하면 요청 본문을 그대로 반환합니다.

```json title="Status: 200 OK"
{
  "gamer_id": "1234"
}
```

#### Error

| HTTP 상태 | code | message | 원인 |
| :-- | :-- | :-- | :-- |
| 400 | 400101 | `gamer_id is required` | `gamer_id`를 입력하지 않은 경우입니다. |
| 400 | 400901 | `The user is not blocked` | 채팅 금지 중인 유저가 아닌 경우입니다. |

공통 오류는 [오류 응답](/api-docs/chat/intro#오류-응답)을 확인하세요.
