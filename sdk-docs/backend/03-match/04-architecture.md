---
sidebar_label: "뒤끝매치 구조"
description: "뒤끝매치 구조"
---

# 뒤끝매치 구조

뒤끝매치는 유저를 매칭하는 매칭 서버와 매칭된 유저들이 게임을 진행하는 인게임 서버로 이루어져 있습니다.  
클라이언트는 각 서버와 TCP 기반의 암호화 연결(TLS)을 맺습니다.  

## 메시지 처리 방식

### 메시지 송신

서버로 메시지를 보내는 함수를 호출하면 SDK는 보낼 데이터를 송신 큐에 넣고, Poll 함수가 호출될 때 순서대로 서버로 보냅니다.  

### 메시지 수신

SDK는 서버에서 받은 메시지를 수신 큐에 넣어 두고, Poll 함수가 호출될 때 받은 순서대로 이벤트 핸들러를 호출합니다.  

### Poll 함수

메시지를 보내고 이벤트를 받으려면 **클라이언트에서 Poll 함수를 주기적으로 호출해야 합니다.**  
Poll 함수가 호출되지 않으면 메시지가 서버로 전송되지 않고 이벤트도 호출되지 않습니다.  

- 이벤트 핸들러는 Poll을 호출한 스레드에서 실행됩니다.  
- MonoBehaviour의 `Update`에서 Poll을 호출하는 방법을 권장합니다. 이벤트 핸들러가 메인 스레드에서 실행되어 핸들러 안에서 Unity API를 사용할 수 있습니다.  
- 별도 스레드에서 Poll을 호출하면 이벤트 핸들러도 그 스레드에서 실행됩니다. 이 경우 핸들러 안에서 Unity API를 호출할 수 없습니다.  

자세한 내용은 [메시지 송수신](/sdk-docs/backend/match/pingpong) 문서를 참고해 주세요.  

---

## 매칭 서버 구조

![image](https://developer.thebackend.io/static/img/unity/matchMake/1-1.png)

매칭 서버에 접속한 클라이언트는 위 그림과 같이 원하는 매치 타입과 매치 모드 타입으로 매칭을 신청할 수 있습니다.  
매칭을 신청할 때는 뒤끝 콘솔에서 생성한 매칭 카드의 inDate를 함께 보냅니다. 매칭 카드 목록은 [GetMatchList](/sdk-docs/backend/match/get-list) 함수로 조회할 수 있습니다.  

매칭 서버 구조에 대한 자세한 설명은 [매칭 서버 구조](/sdk-docs/backend/match/server/architecture) 문서를 참고해 주세요.  

---

## 인게임 서버 구조

매칭이 성사된 뒤 게임이 끝날 때까지의 흐름은 다음과 같습니다.  

1. 매칭이 성사되면 `OnMatchMakingResponse` 이벤트로 접속할 인게임 서버 주소와 게임방 토큰(`MatchInGameRoomInfo`)을 받습니다. 게임방 토큰은 매칭된 유저만 사용할 수 있습니다.  
2. `JoinGameServer` 함수로 인게임 서버에 접속하고, `OnSessionJoinInServer` 이벤트가 성공으로 호출되면 `JoinGameRoom` 함수로 게임방에 입장합니다.  
3. 게임방에 입장한 유저는 `OnSessionListInServer` 이벤트로 게임방에 있는 유저 목록을 받습니다. 게임방의 모든 유저는 `OnMatchInGameAccess` 이벤트로 새로 입장한 유저의 정보를 받습니다.  
4. 매칭된 유저가 모두 입장하면, 뒤끝 콘솔에서 설정한 매치 시작 대기 시간이 지난 뒤 `OnMatchInGameStart` 이벤트가 호출됩니다.  
5. 게임 중에는 `SendDataToInGameRoom` 함수로 데이터를 보내고, `OnMatchRelay` 이벤트로 데이터를 받습니다.  
6. 게임이 끝나면 `MatchEnd` 함수로 게임 결과를 보냅니다. 서버가 결과를 처리하면 `OnMatchResult` 이벤트가 호출됩니다.  

인게임 서버 구조에 대한 자세한 설명은 [인게임 서버 구조](/sdk-docs/backend/match/ingame-server/architecture) 문서를 참고해 주세요.  
