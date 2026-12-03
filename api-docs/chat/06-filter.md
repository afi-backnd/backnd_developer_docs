---
sidebar_label: 비속어
description: "비속어"
---

# 비속어

비속어 표현 목록을 기반으로 유저의 채팅 메시지를 실시간으로 필터링할 수 있습니다.  
API를 통해 비속어 목록을 조회하고 관리하세요.

### 비속어 리스트 가져오기

#### HTTP request

```js
GET https://platformapi.thebackend.io/chat/v1/bad_word_list
```

#### Responses

언어별 비속어 목록을 반환합니다. `language`가 `all`인 목록은 모든 언어에 적용됩니다. 등록된 목록이 없으면 빈 배열(`[]`)을 반환합니다.

```json title="Status: 200 OK"
[
  {
    "filters": ["GM", "MASTER"],
    "language": "all"
  },
  {
    "filters": ["지엠", "마스터"],
    "language": "ko"
  }
]
```

#### Error

공통 오류만 발생합니다. [오류 응답](/api-docs/chat/intro#오류-응답)을 확인하세요.

------

### 비속어 목록 수정하기

#### HTTP request

```js
PUT https://platformapi.thebackend.io/chat/v1/bad_word_list
```

#### Request body

| Property name  | Type           | Description           |
| :------------ | :--------------- |:--------------- |
| language     | string                | 비속어를 적용할 언어. `all`(모든 언어) 또는 언어 코드(예: `ko`, `en`, `ja`, `zh-CN`, `zh-TW`)를 입력합니다.               |
| filters     | string array                | 비속어 리스트                |

```json
{
  "language": "ko",
  "filters": ["지엠", "마스터"]
}
```

- 요청한 `filters`가 해당 언어의 기존 목록 전체를 대체합니다. 단어를 추가하려면 기존 목록에 새 단어를 더해서 보내세요.
- 언어 코드는 채팅 서버가 사용하는 형식으로 바뀌어 저장됩니다. 예를 들어 `ko-KR`과 `ko-kr`은 `ko`로, `zh-cn`은 `zh-CN`으로 저장됩니다.
- 조회 결과에 `ko-kr`처럼 변환되지 않은 언어 코드의 목록이 있으면, 그 목록은 채팅 서버에 적용되지 않습니다. 같은 단어를 변환된 언어 코드(예: `ko`)로 다시 저장하세요. API로 `ko-kr`을 보내도 `ko`로 바뀌어 저장되므로 변환되지 않은 목록은 API로 지울 수 없고, 아래의 언어 개수 제한에도 계속 포함됩니다. 언어가 이미 4개 등록되어 있어 `The total count of filters is too big` 오류가 발생하면 콘솔의 [부적절 표현](/guide/console-guide/chat/settings#부적절-표현) 설정에서 목록을 정리한 뒤 다시 저장하세요.
- `all`을 제외하고 단어가 등록된 언어는 4개까지 설정할 수 있습니다. 언어의 목록을 비우려면 `filters`를 빈 배열(`[]`)로 보내세요.
- `all`의 `filters`는 빈 배열로 보낼 수 없습니다.
- 단어 하나의 길이는 2~48바이트이며, 공백으로만 이루어진 단어는 사용할 수 없습니다.
- `filters` 전체는 JSON 기준 100,000바이트 이하여야 합니다.
- 수정한 목록은 채팅 서버에 바로 적용됩니다.

#### Responses

성공하면 요청 본문을 반환합니다. `language`는 저장된 언어 코드로 반환됩니다.

```json title="Status: 200 OK"
{
  "language": "ko",
  "filters": ["지엠", "마스터"]
}
```

#### Error

| HTTP 상태 | code | message | 원인 |
| :-- | :-- | :-- | :-- |
| 400 | 400101 | `language is required` | `language`를 입력하지 않은 경우입니다. |
| 400 | 400101 | `Invalid value: "language.` | 지원하지 않는 언어 코드인 경우입니다. |
| 400 | 400101 | `all language not allowed empty filters` | `all`의 `filters`가 빈 배열인 경우입니다. |
| 400 | 400101 | `The filter is too short or too long` | 2~48바이트가 아니거나 공백으로만 이루어진 단어가 있는 경우입니다. |
| 400 | 400901 | `The total count of filters is too big` | `all`을 제외하고 단어가 등록된 언어가 4개를 넘는 경우입니다. |
| 400 | 400901 | `The filters is too big` | `filters`가 100,000바이트를 넘는 경우입니다. |
| 500 | 500901 | `Failed to deliver the change to the chat server`<br/>`The chat server did not confirm the change` | 채팅 서버에 변경을 반영하지 못한 경우입니다. [채팅 서버 반영 실패](/api-docs/chat/intro#채팅-서버-반영-실패)를 확인하세요. |

공통 오류는 [오류 응답](/api-docs/chat/intro#오류-응답)을 확인하세요.
