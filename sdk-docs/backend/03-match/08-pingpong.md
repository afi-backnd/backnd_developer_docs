---
sidebar_label: "메시지 송수신"
description: "Poll"
---

# Poll

public int **Poll**();

## 설명

보낼 메시지를 서버로 전송하고, 서버에서 받은 메시지로 이벤트 핸들러를 호출합니다.  
한 번 호출하면 매칭 서버와 인게임 서버의 메시지를 함께 처리합니다.  

- 메시지를 주고받으려면 **Poll 함수를 주기적으로 호출**해야 합니다. Poll이 호출되지 않으면 메시지가 서버로 전송되지 않고 이벤트 핸들러도 호출되지 않습니다.  
- 이벤트 핸들러는 Poll을 호출한 스레드에서 실행됩니다. MonoBehaviour의 `Update`에서 Poll을 호출하면 이벤트 핸들러 안에서 Unity API를 사용할 수 있습니다.  
- 이벤트 핸들러는 한 번에 한 스레드에서만 실행됩니다. 다른 스레드가 이벤트를 처리하는 중에 호출한 Poll과 이벤트 핸들러 안에서 다시 호출한 Poll은 이벤트를 처리하지 않습니다.  
- 서버와의 연결을 확인하는 핑도 Poll에서 전송합니다. 앱이 백그라운드로 전환되는 등의 이유로 Poll 호출이 오래 멈추면 인게임 서버와의 연결이 끊어질 수 있습니다. 끊어진 연결의 재접속은 [재접속](/sdk-docs/backend/match/ingame-server/reconnect-game-server/architecture) 문서를 참고해 주세요.  

## Example

```csharp
using BackEnd;
using UnityEngine;

public class MatchPoller : MonoBehaviour
{
    void Update()
    {
        Backend.Match.Poll();
    }
}
```

## Return Value

- 이번 호출에서 처리한 이벤트 수

---

# OnException

public ExceptionEventHandler **OnException**;

## 전달인자

| Value | Type      | Description |
| :---- | :-------- | :---------- |
| e     | Exception | 발생한 예외 |

## 설명

Poll 함수로 이벤트를 처리하는 중에 발생한 예외를 전달하는 이벤트 핸들러입니다.  

- 개발자가 작성한 이벤트 핸들러 안에서 발생한 예외와 SDK가 서버와 메시지를 주고받는 중에 발생한 예외가 전달됩니다.  
- OnException을 등록하지 않으면 이벤트 핸들러 안에서 발생한 예외가 로그에 출력되지 않습니다. OnException을 등록해 예외를 기록해 주세요.  
- OnException 핸들러 안에서 다시 예외가 발생하면 그 예외는 Poll을 호출한 코드로 전달됩니다.  
- `SendDataToInGameRoom`처럼 함수를 호출할 때 바로 발생하는 예외(잘못된 인자, 송신 제한 초과, 서버에 연결되어 있지 않음 등)는 OnException으로 전달되지 않고 함수를 호출한 코드에서 발생합니다.  

## Example

```csharp
Backend.Match.OnException += (e) =>
{
    Debug.LogException(e);
};
```
