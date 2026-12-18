---
description: "시작하기"
---

# 시작하기

뒤끝매치는 조건에 맞는 유저들을 매칭하고, 매칭된 유저들이 실시간으로 데이터를 주고받으며 게임할 수 있게 해 주는 기능입니다.  

:::info 뒤끝매치를 이용하려면 뒤끝 베이스 SDK가 필요합니다.
뒤끝매치 기능은 뒤끝 베이스 SDK에 포함되어 있어 따로 설치할 SDK가 없습니다. 뒤끝 베이스 SDK는 [뒤끝 베이스 시작하기](/sdk-docs/backend/base/start-up)에서 내려받을 수 있습니다.  
:::

## 이용 조건

- 뒤끝 베이스에 회원가입·로그인한 유저만 매칭 서버와 인게임 서버에 접속할 수 있습니다. 뒤끝 베이스 없이 뒤끝매치만 사용할 수는 없습니다.  
- 유저에게 닉네임이 있어야 합니다. 닉네임이 없는 유저가 매칭 서버에 접속하면 `OnJoinMatchMakingServer` 이벤트의 `ErrInfo.Category`가 `AuthenticationFailed`, `ErrInfo.Reason`이 `Does not support empty nickname.`으로 전달됩니다.  
- 뒤끝매치는 추가 요금 없이 모든 요금제에서 같은 기능을 제공합니다. 다만 매칭 카드 조회, 서버 접속 시 유저 인증, 게임 결과 저장, 전적 조회에서는 DB 이용이 발생합니다. 자세한 내용은 [DB 이용이 발생하는 기능](/guide/getting-started/detail-backnd/db-usage/cosit-in-function)을 참고해 주세요.  
- 뒤끝매치는 TCP 소켓으로 서버에 접속합니다. 소켓 연결을 지원하지 않는 WebGL 빌드에서는 뒤끝매치를 사용할 수 없습니다.  
- 뒤끝펑션 코드에서는 `Backend.Match`를 사용할 수 없습니다.  

## 이용 순서

1. 뒤끝 콘솔에서 매칭 카드를 생성합니다. 매칭 카드의 설정 항목은 [매치 관리 콘솔 가이드](/guide/console-guide/backnd-match/basic)를 참고해 주세요.  
2. 유저가 [회원가입·로그인](/sdk-docs/backend/base/user/signup-and-login)합니다.  
3. 닉네임이 없는 유저는 [닉네임 생성](/sdk-docs/backend/base/user/nickname/insert) 함수로 닉네임을 만듭니다. 닉네임을 바꿀 때는 [닉네임 수정](/sdk-docs/backend/base/user/nickname/update) 함수를 사용합니다.  
4. MonoBehaviour의 `Update`에서 `Backend.Match.Poll()`을 매 프레임 호출합니다. 이벤트를 받으려면 [메시지 송수신 함수](/sdk-docs/backend/match/pingpong)를 주기적으로 호출해야 합니다.  
5. [매칭 서버에 접속](/sdk-docs/backend/match/server/join-match-making-sever/join-server)한 뒤 대기방을 만들고 매칭을 신청합니다.  
6. 매칭이 성사되면 인게임 서버에 접속해 게임을 진행하고, 게임이 끝나면 결과를 서버로 보냅니다.  

매칭부터 게임 종료까지의 전체 흐름은 [뒤끝매치 구조](/sdk-docs/backend/match/architecture) 문서를, 실제로 동작하는 예제는 [예제 게임](/sdk-docs/backend/match/example-game) 문서를 참고해 주세요.  

## 지연 시간

서울의 Wi-Fi 환경에서 측정한 인게임 서버와 클라이언트 사이의 왕복 지연 시간은 중앙값 7~10ms, 95번째 백분위수 14~18ms였습니다.  
지연 시간은 기기와 통신 환경에 따라 다릅니다. 측정 조건과 확인 방법은 [레이턴시 확인](./11-check-latency.md#측정-예시) 문서를 참고해 주세요.  
