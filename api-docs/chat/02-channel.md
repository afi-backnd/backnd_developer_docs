---
sidebar_label: 채널
description: "채널"
---

# 채널

채널을 생성 및 삭제하거나 채널 목록을 조회할 수 있습니다.

## 채널 타입

뒤끝 채팅은 3가지의 채널 타입을 제공합니다.  
오픈 채널, 프라이빗 채널, (베이스의 길드 기능을 사용하는 경우에 유용한) 길드 채널로 타입이 구분되어 있으며  
채널 그룹, 채널 이름, 채널 번호 속성을 가집니다.

:::info
Platform API의 채널 생성·삭제·조회는 오픈 채널만 지원합니다. [시스템 메시지](/api-docs/chat/message)는 세 가지 채널 타입에 모두 보낼 수 있습니다.
:::

아래는 API 사용 시 채널 타입(`channel_type`)으로 넣어야 하는 값입니다.

| Channel Type  | Value           |
| :------------ | :--------------- |
| 오픈 채널      | 1                |
| 길드 채널      | 2                |
| 프라이빗 채널   | 3               |

## 오픈 채널

전체 채널, 언어별 채널 등 인원이 유동적으로 변하는 경우에 적합한 타입입니다.  
인원이 많아짐에 따라 자동으로 채널 번호가 확장되고,  
자동으로 입장이 처리되며 FALLBACK 채널을 지정할 수 있습니다.

채널 인원이 최대 인원(`max_count`)에 도달하면 같은 채널 그룹과 채널 이름으로 다음 번호의 채널(2, 3, …)이 만들어집니다.

### 오픈 채널 그룹 리스트 가져오기

#### HTTP request

```js
GET https://platformapi.thebackend.io/chat/v1/open_channel_groups
```

#### Responses

오픈 채널 그룹 이름 목록을 반환합니다. 오픈 채널이 없으면 빈 배열(`[]`)을 반환합니다.

```json title="Status: 200 OK"
[
  "global"
]
```

#### Error

공통 오류만 발생합니다. [오류 응답](/api-docs/chat/intro#오류-응답)을 확인하세요.

------

### 오픈 채널 리스트 가져오기

#### HTTP request

```js
GET https://platformapi.thebackend.io/chat/v1/open_channels
```

#### Parameters

| Parameter name  | Type           | Description           |
| :------------ | :--------------- |:--------------- |
| channel_group     | string                | 조회할 오픈 채널 그룹(필수)                |

```js title="Query string example"
?channel_group=global
```

#### Responses

채널 그룹에 속한 채널을 채널 번호마다 하나씩 반환합니다.

```json title="Status: 200 OK"
[
  {
    "channel_name": "server-1",
    "channel_id": 1,
    "max_count": 50,
    "is_default": true,
    "is_autoscaling": true,
    "players": [
      {
        "gamer_id": "1234",
        "gamer_name": "a1234",
        "language": "ko-KR"
      }
    ],
    "last_chat_time": "2024-06-17 09:50:23",
    "create_at": "2024-06-17 09:47:11"
  }
]
```

| Property name  | Type           | Description           |
| :------------ | :--------------- |:--------------- |
| channel_name | string | 채널 이름 |
| channel_id | number | 채널 번호 |
| max_count | number | 최대 인원 |
| is_default | bool | FALLBACK 채널 여부 |
| is_autoscaling | bool | 내부 설정 값입니다. 오픈 채널은 이 값과 관계없이 인원에 따라 채널 번호가 확장됩니다. |
| players | array | 채널에 입장해 있는 유저 목록. 유저마다 `gamer_id`, `gamer_name`(닉네임), `language`(언어)를 담습니다. |
| last_chat_time | string | 마지막으로 메시지가 전송된 시각(UTC). 메시지가 없으면 빈 문자열입니다. |
| create_at | string | 채널 생성 시각(UTC) |

#### Error

| HTTP 상태 | code | message | 원인 |
| :-- | :-- | :-- | :-- |
| 400 | 400101 | `channel_group is required` | `channel_group`을 입력하지 않은 경우입니다. |
| 400 | 400901 | `The channel group does not exist` | 오픈 채널 그룹이 없는 경우입니다. |

공통 오류는 [오류 응답](/api-docs/chat/intro#오류-응답)을 확인하세요.

------

### 오픈 채널 생성하기

#### HTTP request

```js
PUT https://platformapi.thebackend.io/chat/v1/open_channels
```

#### Request body

| Property name  | Type           | Description           |
| :------------ | :--------------- |:--------------- |
| channel_group     | string                | 오픈 채널 그룹. 4~45바이트의 영문 소문자, 숫자, 하이픈(`-`)으로 입력합니다.                |
| channel_name     | string                | 오픈 채널 이름. 4~45바이트의 영문 소문자, 숫자, 하이픈(`-`)으로 입력합니다.                |
| max_count     | number                | 최대 인원. 2 이상, 요금제에서 선택한 채널 최대 인원 이하로 입력합니다.                |
| is_default     | bool                | FALLBACK 채널 여부                |

```json
{
  "channel_group": "global",
  "channel_name": "server-1",
  "max_count": 50,
  "is_default": true
}
```

- 채널 그룹과 채널 이름에는 [예약어](/guide/console-guide/chat/channels#예약어-채널)(`countrycode`, `language`, `country`, `guild`, `whisper`)를 사용할 수 없습니다.
- 채널 그룹에 이미 채널이 있으면 `max_count`를 기존 채널과 같은 값으로 입력해야 합니다.
- 같은 채널 그룹 안에서 채널 이름은 중복될 수 없습니다.
- 프라이빗 채널이 사용 중인 채널 그룹 이름으로는 오픈 채널을 만들 수 없습니다.
- `is_default`를 `true`로 입력하면 채널 그룹의 기존 FALLBACK 채널은 해제되고, 생성한 채널이 FALLBACK 채널이 됩니다.

#### Responses

생성한 채널 정보를 반환합니다. 새로 만든 채널의 번호(`channel_id`)는 1이고, `create_at`은 생성 시각(UTC)입니다.

```json title="Status: 200 OK"
{
  "channel_group": "global",
  "channel_name": "server-1",
  "channel_id": 1,
  "max_count": 50,
  "is_default": true,
  "create_at": "2024-06-21 07:34:59"
}
```

#### Error

| HTTP 상태 | code | message | 원인 |
| :-- | :-- | :-- | :-- |
| 400 | 400101 | `channel_group is required`<br/>`channel_name is required` | 값을 입력하지 않은 경우입니다. |
| 400 | 400101 | `channel_group is too short or too long`<br/>`channel_name is too short or too long` | 길이가 4~45바이트를 벗어난 경우입니다. |
| 400 | 400101 | `Invalid value: "channel_group. It takes only alphabets, numbers and hyphen."`<br/>`Invalid value: "channel_name. It takes only alphabets, numbers and hyphen."` | 영문 소문자, 숫자, 하이픈 외의 문자가 있는 경우입니다. |
| 400 | 400901 | `The channel group name is reserved`<br/>`The channel name is reserved` | 예약어를 입력한 경우입니다. |
| 400 | 400901 | `max_count is too small` | `max_count`가 2보다 작은 경우입니다. |
| 400 | 400901 | `max_count is too big` | `max_count`가 요금제에서 선택한 채널 최대 인원보다 큰 경우입니다. |
| 400 | 400901 | `The max_count is different` | 채널 그룹의 기존 채널과 `max_count`가 다른 경우입니다. |
| 400 | 400901 | `The channel name already exists` | 같은 채널 그룹에 같은 이름의 채널이 있는 경우입니다. |
| 400 | 400901 | `The channel group name is used by a private channel` | 프라이빗 채널이 같은 채널 그룹 이름을 사용하고 있는 경우입니다. |

공통 오류는 [오류 응답](/api-docs/chat/intro#오류-응답)을 확인하세요.

------

### 오픈 채널 삭제하기

#### HTTP request

```js
DELETE https://platformapi.thebackend.io/chat/v1/open_channels
```

#### Request body

| Property name  | Type           | Description           |
| :------------ | :--------------- |:--------------- |
| channel_group     | string                | 오픈 채널 그룹                |
| channel_name     | string                | 오픈 채널 이름                |

```json
{
  "channel_group": "global",
  "channel_name": "server-1"
}
```

- 채널 이름에 속한 모든 번호의 채널을 함께 삭제합니다.
- 채널에 입장해 있던 유저는 채널에서 퇴장합니다.
- FALLBACK 채널은 삭제할 수 없습니다. 다른 채널을 FALLBACK 채널로 지정한 뒤 삭제하세요.

#### Responses

삭제한 채널 목록을 반환합니다.

```json title="Status: 200 OK"
[
  {
    "channel_group": "global",
    "channel_name": "server-1",
    "channel_id": 1
  },
  {
    "channel_group": "global",
    "channel_name": "server-1",
    "channel_id": 2
  }
]
```

#### Error

| HTTP 상태 | code | message | 원인 |
| :-- | :-- | :-- | :-- |
| 400 | 400101 | `channel_group is required`<br/>`channel_name is required` | 값을 입력하지 않은 경우입니다. |
| 400 | 400901 | `The default channel cannot be deleted` | FALLBACK 채널을 삭제하려는 경우입니다. |
| 400 | 400901 | `The channel name does not exist` | 채널이 없는 경우입니다. |
| 500 | 500901 | `Failed to deliver the change to the chat server`<br/>`The chat server did not confirm the change` | 채팅 서버에 삭제를 반영하지 못한 경우입니다. [채팅 서버 반영 실패](/api-docs/chat/intro#채팅-서버-반영-실패)를 확인하세요. |

공통 오류는 [오류 응답](/api-docs/chat/intro#오류-응답)을 확인하세요.
