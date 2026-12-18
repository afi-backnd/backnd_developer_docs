---
sidebar_label: "매칭 서버 구조"
description: "매칭 서버 구조"
---

# 매칭 서버 구조

## 매칭 서버

매칭 서버는 뒤끝 콘솔에서 만든 매칭 조건에 맞는 유저들을 모아 매칭을 성사시킵니다.  
유저는 아래 순서로 매칭 서버에 접속한 뒤 매칭을 신청합니다.  

![매칭 서버 접속부터 매칭 성사까지의 흐름](https://developer.thebackend.io/static/img/unity/matchMake/2-1.png)

### 1. 매칭 서버 접속

[JoinMatchMakingServer](/sdk-docs/backend/match/server/join-match-making-sever/join-server)로 매칭 서버에 접속합니다.  
[OnJoinMatchMakingServer](/sdk-docs/backend/match/server/join-match-making-sever/join-server-event) 이벤트가 성공으로 호출되면 접속이 완료된 것입니다.  

### 2. 대기방 생성

[CreateMatchRoom](/sdk-docs/backend/match/server/create-match-room/create-room)으로 매칭을 신청할 대기방을 만듭니다.  
혼자 매칭을 신청할 때도 대기방을 먼저 만들어야 합니다.  
대기방을 만든 유저가 방장이 됩니다.  

### 3. 매칭 신청

방장이 [RequestMatchMaking](/sdk-docs/backend/match/server/request-match/request-match)으로 매칭을 신청합니다.  

### 4. 매칭 성사

조건에 맞는 유저가 모두 모이면 매칭이 성사됩니다.  
샌드박스를 활성화한 매칭 카드는 뒤끝 콘솔에서 설정한 시간이 지나면 유저가 모두 모이지 않아도 매칭이 성사됩니다.  
매칭이 성사되면 매칭된 모든 유저에게 [OnMatchMakingResponse](/sdk-docs/backend/match/server/request-match/responses) 이벤트로 아래 정보가 전달됩니다.  

- 성사된 매칭 카드의 inDate
- 샌드박스 매칭 여부
- 접속할 인게임 서버 주소와 포트
- 입장할 게임방 토큰

이 정보로 인게임 서버에 접속하는 방법은 [인게임 서버 접속](/sdk-docs/backend/match/server/request-match/join-game-server) 문서를 참고해 주세요.  

## 유저 초대하기

다른 유저와 함께 매칭을 신청하려면 대기방에 유저를 초대합니다.  
아래는 유저 A가 만든 대기방에 유저 B를 초대해 함께 매칭을 신청하는 흐름입니다.  

```mermaid
sequenceDiagram
    participant A as 유저 A(방장)
    participant S as 매칭 서버
    participant B as 유저 B
    A->>S: CreateMatchRoom()
    S-->>A: OnMatchMakingRoomCreate
    A->>S: InviteUser("B의 닉네임")
    S-->>A: OnMatchMakingRoomInvite
    S-->>B: OnMatchMakingRoomSomeoneInvited
    B->>S: AcceptInvitation(roomId, roomToken)
    S-->>B: OnMatchMakingRoomInviteResponse
    S-->>B: OnMatchMakingRoomUserList
    S-->>A: OnMatchMakingRoomJoin
    S-->>B: OnMatchMakingRoomJoin
    A->>S: RequestMatchMaking(...)
    S-->>A: OnMatchMakingResponse(Match_InProgress)
    S-->>B: OnMatchMakingResponse(Match_InProgress)
    S-->>A: OnMatchMakingResponse(Success)
    S-->>B: OnMatchMakingResponse(Success)
```

### 1. 유저 초대

[InviteUser](/sdk-docs/backend/match/server/invite-user-match-room/invite-user)에 초대할 유저의 닉네임을 넣어 호출합니다.  
초대할 유저는 매칭 서버에 접속해 있고, 다른 대기방에 들어가 있지 않아야 합니다.  

### 2. 초대 수락

초대받은 유저는 [OnMatchMakingRoomSomeoneInvited](/sdk-docs/backend/match/server/invite-user-match-room/invited-room-event) 이벤트로 받은 RoomId와 RoomToken으로 [AcceptInvitation](/sdk-docs/backend/match/server/invite-user-match-room/accept-invitation)을 호출합니다.  
수락하면 바로 대기방에 입장하고, 대기방의 모든 유저에게 [OnMatchMakingRoomJoin](/sdk-docs/backend/match/server/join-match-room/join-room-event) 이벤트가 호출됩니다.  
초대를 거절하면 초대한 유저에게는 아무 이벤트도 호출되지 않습니다.  
대기방에 모인 유저끼리는 [ChatToMatchRoom](/03-match/09-server/10-chat-match-room/01-chat-to-match-room.md)으로 채팅 메시지를 주고받을 수 있습니다.  

### 3. 매칭 신청

방장만 매칭을 신청할 수 있습니다.  
대기방에 유저가 2명 이상이면 아래 조건을 지켜야 합니다.  

- 팀전 매칭만 신청할 수 있습니다. 1:1과 개인전은 신청할 수 없습니다.  
- 대기방 인원은 한 팀 인원(뒤끝 콘솔에서 설정한 매칭 인원의 절반) 이하여야 합니다.  
  예를 들어 매칭 인원이 4명인 팀전은 한 팀이 2명이므로, 대기방에 1명이나 2명이 있을 때만 신청할 수 있습니다.  

매칭 신청 접수와 매칭 결과는 대기방의 모든 유저에게 [OnMatchMakingResponse](/sdk-docs/backend/match/server/request-match/responses) 이벤트로 전달됩니다.  
