---
sidebar_label: "게임 결과 이벤트"
description: "OnMatchResult"
---

# OnMatchResult

public MatchResultEventHandler **OnMatchResult**;

## 전달인자

| Value | Type                 | Description              |
| :---- | :------------------- | :----------------------- |
| args  | MatchResultEventArgs | 결과 처리 성공/실패 여부 |

## MatchResultEventArgs

| Value   | Type      | Description |
| :------ | :-------- | :---------- |
| ErrInfo | ErrorCode | 에러 코드   |
| Reason  | string    | 에러 이유   |

## 설명

게임방의 게임이 종료되었을 때 호출되는 이벤트입니다.  

- 서버의 결과 처리가 끝나면 게임방에 연결되어 있는 모든 클라이언트에서 호출됩니다. 이어서 [인게임 서버 접속 종료 이벤트](/sdk-docs/backend/match/ingame-server/leave-game-server/leave-server-event)가 호출됩니다.  
- 매치 제한 시간이 초과되거나, 모든 유저가 게임방에 접속하지 못해 게임방이 폐기되는 등 결과 없이 게임이 끝나는 경우에도 호출됩니다.  
- 보낸 결과 메시지가 거절된 경우에도 결과를 보낸 클라이언트에서 `InvalidOperation`으로 호출됩니다. 이때는 게임이 끝나지 않으므로 올바른 결과를 다시 보내야 합니다.  

> 이벤트를 받으려면 [메시지 송수신 함수](/sdk-docs/backend/match/pingpong)를 주기적으로 호출해야 합니다.  

## Example

```csharp
Backend.Match.OnMatchResult = (MatchResultEventArgs args) =>
{
    if (args.ErrInfo == ErrorCode.InvalidOperation)
    {
        // 결과 메시지가 거절되었습니다. 게임은 계속 진행 중입니다.
        Debug.LogWarning("결과 거절 : " + args.Reason);
        return;
    }

    if (args.ErrInfo != ErrorCode.Success)
    {
        // 게임이 결과 없이 종료되었거나 결과를 저장하지 못했습니다.
        Debug.LogError("결과 처리 실패 : " + args.ErrInfo + " " + args.Reason);
        return;
    }

    // 결과가 저장되었습니다.
};
```

## ArgumentCase

**결과 처리 성공**  
ErrInfo : ErrorCode.Success

### 결과 메시지가 거절된 경우(게임은 계속 진행됨)

**게임이 시작되기 전에 결과를 보낸 경우**  
ErrInfo : ErrorCode.InvalidOperation  
Reason : The game did not start.

**게임방에 입장하기 전에 결과를 보낸 경우**  
ErrInfo : ErrorCode.InvalidOperation  
Reason : Does not joined room.

**결과에 게임방에 없는 세션 ID가 포함된 경우**  
ErrInfo : ErrorCode.InvalidOperation  
Reason : Session (세션 ID) is not a member of this room.

**결과에 같은 세션 ID가 두 번 이상 포함된 경우**  
ErrInfo : ErrorCode.InvalidOperation  
Reason : Session (세션 ID) appears more than once in the result.

**이미 보낸 결과와 다른 결과를 다시 보낸 경우**  
ErrInfo : ErrorCode.InvalidOperation  
Reason : The result data was already submitted.

### 결과 없이 게임이 끝난 경우

아래 경우에는 결과가 저장되지 않은 채 게임이 종료됩니다.  

| 상황 | Reason |
| :--- | :--- |
| 첫 결과가 도착한 뒤 15초 안에 필요한 결과가 모이지 않은 경우 | Failed to apply game results. (Some users or super gamer did not send the result data.) |
| 뒤끝 콘솔에서 설정한 매치 제한 시간을 초과한 경우 | Timeout |
| 첫 유저가 입장한 뒤 10초 안에 모든 유저가 게임방에 접속하지 않은 경우 | Some gamers are not connected. (0) |
| 매치 시작 대기 시간이 지난 뒤 게임을 시작하지 못한 경우 | Some gamers are not connected. (1) |

샌드박스 모드로 성사된 게임은 ErrInfo가 `ErrorCode.Match_InGame_Timeout`이고 Reason이 위 표의 값입니다.  
샌드박스 모드가 아닌 게임은 결과 없이 끝나면 서버가 빈 결과를 저장하지 못하므로, 아래 값으로 호출됩니다.  

ErrInfo : ErrorCode.Exception  
Reason : status code: 400, reason: {"errorCode":"BadParameterException","message":"bad headCount, 잘못된 headCount 입니다","statusCode":400}

### 서버가 결과를 저장하지 못한 경우

**게임에 참여한 유저의 수와 결과에 포함된 유저 수가 다른 경우**  
ErrInfo : ErrorCode.Exception  
Reason : status code: 400, reason: {"errorCode":"BadParameterException","message":"bad headCount, 잘못된 headCount 입니다","statusCode":400}

**결과에 포함되어 있는 승/패 유저 리스트와 실제 팀 유저들이 일치하지 않는 경우**  
ErrInfo : ErrorCode.Exception  
Reason : status code: 400, reason: {"errorCode":"BadParameterException","message":"bad invalid team infomation, 잘못된 invalid team infomation 입니다","statusCode":400}

**서버가 결과 저장 여부를 확인하지 못한 경우**  
ErrInfo : ErrorCode.Exception  
Reason : The result save outcome is unknown.
