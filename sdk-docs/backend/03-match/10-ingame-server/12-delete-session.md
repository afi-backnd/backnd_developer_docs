---
sidebar_label: "게임방 폐기"
description: "게임방 폐기"
---

# 게임방 폐기

첫 유저가 게임방에 접속한 뒤 10초 안에 매칭된 유저가 모두 게임방에 접속하지 않으면 그 게임방은 폐기됩니다.  
샌드박스 모드로 성사된 게임은 모든 유저의 접속을 기다리지 않으므로 폐기되지 않습니다.  

게임방이 폐기되면 이미 게임방에 접속해 있던 유저들에게 아래 이벤트가 차례로 호출됩니다.  

[게임 결과 이벤트](/sdk-docs/backend/match/ingame-server/result/match-game-result)  
**게임 시작 실패(첫 유저가 입장한 뒤 10초 안에 모든 유저가 게임방에 접속하지 않은 경우)**  
ErrInfo : ErrorCode.Exception  
Reason : status code: 400, reason: {"errorCode":"BadParameterException","message":"bad headCount, 잘못된 headCount 입니다","statusCode":400}  

> 게임은 `Some gamers are not connected. (0)` 사유로 종료되지만, 결과 없이 끝나 서버가 빈 결과를 저장하지 못하므로 위 값으로 호출됩니다.  

[인게임 서버 접속 종료 이벤트](/sdk-docs/backend/match/ingame-server/leave-game-server/leave-server-event)  
**게임방이 폐기되고 서버에서 접속을 끊은 경우**  
ErrInfo : ErrorCode.Success
