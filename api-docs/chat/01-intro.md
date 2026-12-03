---
sidebar_label: 시작하기
description: "시작하기"
---

# 시작하기
채팅 서버의 데이터를 직접 관리할 수 있도록 라이브옵스 기능을 API 형태로 제공합니다. 별도의 운영 대시보드를 구축한 경우, Platform API를 직접 연결하여 보다 효과적으로 게임을 운영할 수 있습니다.  
제공되는 API는 표준 HTTP 프로토콜을 사용하며, HTTP 요청에 대한 응답으로 JSON 페이로드를 반환합니다.

:::info
Platform API는 클라이언트 사이드 기능이 아닙니다. 클라이언트 기능을 구현하기 위해서는 SDK를 사용하세요.  
Master API Token은 운영 도구나 게임 서버처럼 외부에 공개되지 않는 곳에서만 사용하고, 게임 클라이언트에는 넣지 마세요.
:::

## 채팅 API 사용 방법

### Base URL

아래 URL로 API 요청을 보내세요.
```js
https://platformapi.thebackend.io/chat/v1
```

### Headers
모든 API 요청에는 다음 헤더를 포함합니다.
```js
Content-Type: application/json; charset=utf8
Authorization: Bearer YOUR_MASTER_TOKEN
```

- `YOUR_MASTER_TOKEN`에는 뒤끝 콘솔의 채팅 설정 화면에 있는 Master API Token 값을 넣습니다. 토큰 위치는 [콘솔 가이드](/guide/console-guide/chat/settings#platform-api)에서 확인할 수 있습니다.
- `Authorization` 값은 `Bearer`, 공백, 토큰 순서로 입력합니다. `Bearer`는 대소문자를 구분합니다.

### 요청
다음은 오픈 채널 그룹 목록을 조회하는 요청 예시입니다.
```shell
curl -X GET https://platformapi.thebackend.io/chat/v1/open_channel_groups \
-H "Authorization: Bearer YOUR_MASTER_TOKEN" \
-H "Content-Type: application/json; charset=utf8"
```

요청에 성공하면 오픈 채널 그룹 목록이 담긴 JSON 페이로드를 반환합니다.
```json title="Status: 200 OK"
[
  "global"
]
```

사용할 수 있는 모든 기능과 엔드 포인트에 대한 자세한 내용은 이어지는 API 문서에서 확인하세요.

## 공통 규칙

- 요청 본문은 JSON으로 보냅니다. `DELETE` 요청도 요청 본문에 JSON을 담아 보냅니다.
- 응답의 시각은 모두 UTC 기준입니다.
- 문자열의 길이 제한은 UTF-8 바이트 기준입니다. 영문과 숫자는 1글자에 1바이트, 한글은 1글자에 3바이트입니다.

## 오류 응답

인증 단계에서 발생한 오류와 API 처리 중 발생한 오류는 응답 형식이 다릅니다.

### 인증 오류

`Authorization` 헤더가 없거나 토큰이 올바르지 않으면 아래 형식으로 응답합니다.

```json title="Status: 401 Unauthorized"
{
  "message": "invalid api key",
  "error": "Unauthorized",
  "statusCode": 401
}
```

| HTTP 상태 | message | 원인 |
| :-- | :-- | :-- |
| 400 | `["authorization should not be empty", "authorization must be a string"]` | `Authorization` 헤더가 없는 경우입니다. |
| 400 | `invalid authorization type` | `Authorization` 값이 `Bearer`로 시작하지 않는 경우입니다. |
| 401 | `invalid api key` | 토큰이 올바르지 않은 경우입니다. |

### API 오류

API 처리 중 오류가 발생하면 아래 형식으로 응답합니다. `code`로 오류의 종류를, `message`로 구체적인 원인을 확인할 수 있습니다. API별 `message`는 각 문서의 Error 항목에 있습니다.

```json title="Status: 400 Bad Request"
{
  "message": "channel_group is required",
  "code": 400101,
  "error": true
}
```

| HTTP 상태 | code | 원인 |
| :-- | :-- | :-- |
| 400 | 400101 | 필수 값이 없거나 값의 형식·길이가 올바르지 않은 경우입니다. |
| 400 | 400401 | 요청 본문이 올바른 JSON이 아닌 경우입니다(`Invalid JSON format`). 값의 타입이 다른 경우(예: 문자열 대신 숫자)도 포함됩니다. |
| 400 | 400901 | 대상이 없거나 이미 있는 경우, 또는 허용된 범위나 조합을 벗어난 경우입니다. |
| 403 | 403100 | 프로젝트에서 채팅을 사용할 수 없는 경우입니다(`Project is not available`). 콘솔에서 채팅이 활성화되어 있는지 확인하세요. |
| 500 | 500901 | 서버 내부 오류(`Internal Server Error`)이거나, 채팅 서버에 변경을 반영하지 못한 경우입니다. |

### 채팅 서버 반영 실패

채널 삭제, 시스템 메시지 전송, 비속어 목록 수정은 실행 중인 채팅 서버에 변경을 바로 전달합니다. 전달에 실패하면 `500901` 코드와 함께 아래 `message` 중 하나로 응답합니다.

| message | 상태 | 대응 |
| :-- | :-- | :-- |
| `Failed to deliver the change to the chat server` | 채팅 서버에 변경이 전달되지 않았습니다. 채널 삭제는 취소되고, 시스템 메시지는 전송되지 않습니다. 비속어 목록은 저장되지만 채팅 서버에는 적용되지 않습니다. | 같은 요청을 다시 보내세요. |
| `The chat server did not confirm the change` | 채팅 서버가 변경을 반영했는지 확인되지 않았습니다. 이미 반영되었을 수 있습니다. | 조회 API나 콘솔에서 결과를 확인한 뒤 다시 보낼지 판단하세요. 시스템 메시지를 다시 보내면 유저가 같은 메시지를 두 번 받을 수 있습니다. |
