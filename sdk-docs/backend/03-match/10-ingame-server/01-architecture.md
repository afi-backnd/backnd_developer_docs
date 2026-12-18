---
sidebar_label: "인게임 서버 구조"
description: "인게임 서버 구조"
---

# 인게임 서버 구조

매칭이 성사된 뒤 인게임 서버에 접속해 게임을 진행하고 끝내는 흐름을 설명합니다.  

## 인게임 서버 접속하기

인게임 서버는 매칭된 유저끼리 실시간으로 메시지를 주고받을 수 있는 기능을 제공합니다.  
유저는 아래 순서로 인게임 서버와 게임방에 접속해 게임을 시작합니다.  

![image](https://developer.thebackend.io/static/img/unity/matchMake/3-1.png)

### 1. 인게임 서버 접속하기

매칭이 성사되면 [OnMatchMakingResponse](/sdk-docs/backend/match/server/request-match/responses)로 인게임 서버 주소와 포트 번호를 받습니다. 이 값으로 [JoinGameServer](/sdk-docs/backend/match/ingame-server/join-game-server/join-server)를 호출합니다.  
접속 결과는 [OnSessionJoinInServer](/sdk-docs/backend/match/ingame-server/join-game-server/join-server-event) 이벤트로 전달됩니다.  

### 2. 게임방 접속하기

인게임 서버 접속이 완료되면 매칭이 성사될 때 받은 게임방 토큰으로 [JoinGameRoom](/sdk-docs/backend/match/ingame-server/join-session/join-room)을 호출합니다.  
게임방에 접속하면 게임방에 입장해 있는 유저 리스트([OnSessionListInServer](/sdk-docs/backend/match/ingame-server/join-session/session-list))와 게임방 접속 성공 메시지([OnMatchInGameAccess](/sdk-docs/backend/match/ingame-server/join-session/join-room-event))를 함께 받습니다.  

첫 유저가 게임방에 접속한 뒤 10초 안에 매칭된 유저가 모두 접속하지 않으면 [게임방이 폐기](/sdk-docs/backend/match/ingame-server/delete-session)됩니다.  
매칭이 성사되면 바로 인게임 서버와 게임방에 접속해 주세요.  

### 3. 게임 시작하기

매칭된 모든 유저가 게임방에 접속하면, 뒤끝 콘솔에서 설정한 **매치 시작 대기 시간**이 지난 뒤 서버가 모든 클라이언트에 [게임 시작 메시지](/sdk-docs/backend/match/ingame-server/match-in-game-start)를 보냅니다.  

## 게임 진행하기

![image](https://developer.thebackend.io/static/img/unity/matchMake/3-2.png)

### 1. 바이너리 데이터 송수신하기

게임 시작 메시지를 받은 뒤 [SendDataToInGameRoom](/sdk-docs/backend/match/ingame-server/send-data/send-data-to-game-room)으로 바이너리 데이터를 주고받으며 게임을 진행합니다.  
서버로 보낸 데이터는 보낸 유저를 포함해 게임방에 연결되어 있는 모든 유저에게 브로드캐스팅됩니다.  

### 2. 게임 결과 보내기

게임이 끝나면 [MatchEnd](/sdk-docs/backend/match/ingame-server/result/match-result)로 게임 결과를 서버로 보냅니다.  
뒤끝 콘솔에서 설정한 결과 처리 방법이 기본이면 모든 유저가, 슈퍼 게이머이면 슈퍼 게이머가 결과를 보내야 서버가 결과를 저장합니다.  
첫 결과가 도착한 뒤 15초 안에 필요한 결과가 모이지 않으면 게임은 결과 없이 종료됩니다.  

### 3. 게임 종료

결과 처리가 끝나면 게임이 종료되고, 게임방에 연결되어 있는 모든 유저에게 [게임 결과 이벤트](/sdk-docs/backend/match/ingame-server/result/match-game-result)가 호출됩니다.  
게임이 종료되면 인게임 서버와의 접속도 자동으로 종료됩니다.  

## 게임 중 연결이 끊긴 경우

게임 도중 통신 상태 불량 등으로 인게임 서버와 연결이 끊기면 SDK가 자동으로 재접속을 시도합니다.  
앱을 다시 실행한 경우에는 진행 중인 게임을 확인한 뒤 수동으로 재접속할 수 있습니다.  
자세한 내용은 [재접속 구조](/sdk-docs/backend/match/ingame-server/reconnect-game-server/architecture) 문서를 참고해 주세요.  
