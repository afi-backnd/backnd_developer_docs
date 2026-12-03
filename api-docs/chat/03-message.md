---
sidebar_label: 채팅 메시지
description: "채팅 메시지"
---

# 채팅 메시지

특정 채널에 메시지를 보낼 수 있습니다.

## 시스템 메시지

특정 채널에 시스템 메시지를 보낼 수 있습니다. 시스템 메시지는 채널에 입장해 있는 유저에게 관리자 메시지(`SYSTEM_MESSAGE`)로 전달되며, 메타데이터를 함께 보낼 수 있습니다.

### 시스템 메시지 보내기

#### HTTP request

```js
POST https://platformapi.thebackend.io/chat/v1/system_message
```

#### Request body

| Property name  | Type           | Description           |
| :------------ | :--------------- |:--------------- |
| channel_type     | number                | [채널 타입](/api-docs/chat/channel#채널-타입). 1: 오픈 채널, 2: 길드 채널, 3: 프라이빗 채널                |
| channel_group     | string                | 채널 그룹                |
| channel_name     | string                | 채널 이름                |
| channel_id     | number                | 채널 번호                |
| message     | string                | 채팅 메시지. 콘솔에서 설정한 [메시지 길이](/guide/console-guide/chat/settings#메시지) 이하로 입력합니다.                |
| metadata     | object                | (선택) 메시지와 함께 전달할 메타데이터. 키와 값은 모두 문자열입니다.                |

```json
{
  "channel_type": 1,
  "channel_group": "global",
  "channel_name": "server-1",
  "channel_id": 1,
  "message": "반갑습니다. Platform API 개발자 문서 입니다.",
  "metadata": {
    "notice_type": "event",
    "event_id": "2024-summer"
  }
}
```

채널 타입에 따라 `channel_group`, `channel_name`, `channel_id`에 입력하는 값이 다릅니다.

| 채널 타입 | channel_group | channel_name | channel_id |
| :-- | :-- | :-- | :-- |
| 오픈 채널(1) | 채널 그룹 | 채널 이름 | 채널 번호 |
| 길드 채널(2) | 빈 값이 아닌 아무 문자열(예: `guild`) | 빈 값이 아닌 아무 문자열(예: `guild`) | 길드 채널 번호 |
| 프라이빗 채널(3) | 채널 그룹 | 빈 값이 아닌 아무 문자열 | 채널 번호 |

- 오픈 채널은 채널 번호마다 따로 보내야 합니다. 인원이 많아져 2번 이상의 채널이 있으면 [오픈 채널 리스트 가져오기](/api-docs/chat/channel#오픈-채널-리스트-가져오기)로 채널 번호를 확인한 뒤 번호마다 요청하세요.
- 길드 채널 번호는 길드의 inDate를 Unix 시간(밀리초)으로 바꾼 값입니다. 예를 들어 inDate가 `2024-06-17T09:50:23.123Z`인 길드의 채널 번호는 `1718617823123`입니다. 길드원이 길드 채널에 한 번도 입장하지 않았다면 채널이 없으므로 메시지를 보낼 수 없습니다.
- 공백으로만 이루어진 메시지는 보낼 수 없습니다.

#### 메타데이터

`metadata`에 넣은 키와 값은 시스템 메시지와 함께 유저에게 전달됩니다. 공지 종류, 이동할 화면, 이벤트 ID처럼 메시지 본문 외의 정보를 클라이언트에 전달할 때 사용합니다.

- 키와 값은 모두 문자열이어야 합니다. 숫자나 객체를 값으로 넣으면 `400401` 오류가 발생합니다.
- 빈 문자열(`""`)은 키로 사용할 수 없습니다.
- 모든 키와 값의 길이를 합한 값이 2,000바이트 이하여야 합니다.
- `metadata`를 생략하면 메타데이터 없이 전달됩니다.

클라이언트는 채팅 메시지 콜백으로 받은 `MessageInfo`의 `Metadata`에서 값을 읽습니다. 시스템 메시지는 `MessageType`이 `SYSTEM_MESSAGE`입니다. 채널에 입장할 때 받는 이전 메시지(`ChannelInfo.Messages`)에도 같은 메타데이터가 들어 있습니다.

```csharp
public void OnChatMessage(MessageInfo messageInfo)
{
    if (messageInfo.MessageType != MESSAGE_TYPE.SYSTEM_MESSAGE)
    {
        return;
    }

    if (messageInfo.Metadata.TryGetValue("notice_type", out string noticeType))
    {
        Debug.Log($"공지 종류: {noticeType}, 내용: {messageInfo.Message}");
    }
}
```

`MessageInfo.Metadata`는 채팅 SDK 1.3.0 이상에서 사용할 수 있습니다. Unreal SDK는 1.4.4부터 이전 메시지(`ChannelInfo.Messages`)에도 메타데이터가 들어 있습니다. 자세한 내용은 [Unity SDK 채팅 메시지](/sdk-docs/chat/message)와 [Unreal SDK 채팅 메시지](/sdk-docs/unreal-chat/message)를 확인하세요.

#### Responses

성공하면 요청 본문을 그대로 반환합니다. 길드 채널(2)은 `channel_group`과 `channel_name`이 `guild`로 바뀌어 반환됩니다. `metadata`를 보내지 않았거나 비어 있으면 응답에 `metadata`가 없습니다.

```json title="Status: 200 OK"
{
  "channel_type": 1,
  "channel_group": "global",
  "channel_name": "server-1",
  "channel_id": 1,
  "message": "반갑습니다. Platform API 개발자 문서 입니다.",
  "metadata": {
    "notice_type": "event",
    "event_id": "2024-summer"
  }
}
```

#### Error

| HTTP 상태 | code | message | 원인 |
| :-- | :-- | :-- | :-- |
| 400 | 400101 | `channel_group is required`<br/>`channel_name is required`<br/>`message is required` | 값을 입력하지 않은 경우입니다. |
| 400 | 400101 | `Invalid channel_type` | `channel_type`이 1, 2, 3이 아닌 경우입니다. |
| 400 | 400101 | `Invalid value: "message. It cannot be empty."` | 메시지가 공백으로만 이루어진 경우입니다. |
| 400 | 400101 | `Invalid value: "message. It is too long."` | 메시지가 콘솔에서 설정한 메시지 길이보다 긴 경우입니다. |
| 400 | 400101 | `Invalid value: "metadata. It cannot have an empty key."` | 메타데이터에 빈 키가 있는 경우입니다. |
| 400 | 400101 | `Invalid value: "metadata. It is too long."` | 메타데이터의 키와 값 길이의 합이 2,000바이트를 넘는 경우입니다. |
| 400 | 400401 | `Invalid JSON format` | 메타데이터 값이 문자열이 아닌 경우를 포함해 요청 본문이 올바르지 않은 경우입니다. |
| 400 | 400901 | `The channel does not exist` | 채널이 없는 경우입니다. |
| 500 | 500901 | `Failed to deliver the change to the chat server`<br/>`The chat server did not confirm the change` | 채팅 서버에 메시지를 전달하지 못한 경우입니다. [채팅 서버 반영 실패](/api-docs/chat/intro#채팅-서버-반영-실패)를 확인하세요. |

공통 오류는 [오류 응답](/api-docs/chat/intro#오류-응답)을 확인하세요.
