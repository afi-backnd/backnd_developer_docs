---
sidebar_label: "인자 & 리턴 클래스 정보"
description: "인자/리턴 클래스 정보"
---

# 인자/리턴 클래스 정보

뒤끝매치 함수의 인자로 사용하거나 이벤트로 전달되는 클래스의 정보입니다.  

## ErrorInfo

에러 정보를 표현하는 클래스입니다.  

| Value           | Type                                                                                              | Description                    |
| :-------------- | :------------------------------------------------------------------------------------------------ | :----------------------------- |
| Category        | ErrorCode                                                                                         | 에러 분류                      |
| Detail          | ErrorCode                                                                                         | 에러 상세 정보                 |
| SocketErrorCode | [SocketError](https://learn.microsoft.com/ko-kr/dotnet/api/system.net.sockets.socketerror)        | 소켓 에러 코드                 |
| Reason          | string                                                                                            | 성공/실패 사유                 |

## SessionInfo

세션 정보를 표현하는 클래스입니다.  
세션은 매칭 서버나 인게임 서버에 접속한 각각의 클라이언트를 의미합니다.  

| Value     | Type      | Description                                                   |
| :-------- | :-------- | :------------------------------------------------------------ |
| SessionId | SessionId | 세션 ID                                                       |
| NickName  | string    | 세션 유저의 닉네임                                            |
| IsRemote  | bool      | 다른 유저의 세션인지 여부(내 세션이면 false, 다른 유저의 세션이면 true) |

## MatchInGameRoomInfo

접속해야 할 인게임 서버와 게임방 정보가 포함되어 있습니다.  

| Value                  | Type        | Description                                             |
| :--------------------- | :---------- | :------------------------------------------------------ |
| m_inGameServerEndPoint | TcpEndPoint | 접속할 인게임 서버의 엔드포인트 정보                    |
| m_inGameRoomToken      | string      | 접속할 게임방의 토큰                                    |
| m_enableSandbox        | bool        | [샌드박스 매칭](/sdk-docs/backend/match/using-sandbox) 여부 |

## TcpEndPoint

서버의 주소와 포트 번호가 포함되어 있습니다.  

| Value     | Type   | Description      |
| :-------- | :----- | :--------------- |
| m_address | string | 엔드포인트 주소  |
| m_port    | ushort | 포트 번호        |

## MatchMakingUserInfo

매칭 서버의 대기방에 있는 유저의 기본 정보를 표현하는 클래스입니다.  
대기방 유저 목록, 입장·퇴장, 초대 이벤트에서 전달됩니다.  

| Value       | Type      | Description        |
| :---------- | :-------- | :----------------- |
| m_sessionId | SessionId | 세션 ID            |
| m_nickName  | string    | 세션 유저의 닉네임 |

## MatchUserGameRecord

게임방에 입장한 유저의 정보와 전적을 표현하는 클래스입니다.  
전적 값은 매칭이 성사된 매칭 카드에서 유저가 쌓은 누적 기록입니다. 서버가 전적을 받지 못한 항목은 -1로 전달됩니다.  

| Value                  | Type      | Description                                      |
| :--------------------- | :-------- | :----------------------------------------------- |
| m_sessionId            | SessionId | 세션 ID                                          |
| m_nickname             | string    | 세션 유저의 닉네임                               |
| m_isSuperGamer         | bool      | 슈퍼 게이머(게임방의 방장) 여부                  |
| m_teamNumber           | byte      | 팀 번호                                          |
| m_numberOfMatches      | int       | 총 경기 수(승리, 무승부, 패배 수의 합)           |
| m_numberOfWin          | int       | 승리 수                                          |
| m_numberOfDraw         | int       | 무승부 수                                        |
| m_numberOfDefeats      | int       | 패배 수                                          |
| m_numberOfChampionship | int       | 1등 횟수                                         |
| m_points               | int       | 포인트. 포인트 매치에서 사용합니다.              |
| m_mmr                  | int       | MMR. MMR 매치에서 사용합니다.                    |

## MatchGameResult

게임 결과를 서버로 보낼 때 사용하는 클래스입니다.  

| Value     | Type               | Description                                    |
| :-------- | :----------------- | :--------------------------------------------- |
| m_winners | List < SessionId > | 승자 리스트(개인전은 1등부터 순서대로 넣습니다) |
| m_losers  | List < SessionId > | 패자 리스트                                    |
| m_draws   | List < SessionId > | 무승부 리스트                                  |
