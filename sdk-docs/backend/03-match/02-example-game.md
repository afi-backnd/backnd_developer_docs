---
sidebar_label: "예제 게임"
description: "뒤끝매치 예제 게임"
---

import ExampleCard, { ExampleCardGrid, ExampleHero } from '@site/src/components/ExampleCard';

# 예제 게임

<ExampleHero image="/img/docs/guide/match/example-game/match-room-game.jpg" alt="두 유저가 인게임 서버를 거쳐 실시간으로 대전하는 1:1 룸 게임" />

뒤끝매치로 두 유저가 실시간으로 함께 플레이하는 1:1 룸 게임을 만들 수 있습니다.  
아래 예제를 순서대로 따라 하면 매칭부터 캐릭터 위치·애니메이션 동기화, 채팅, 경기 결과 저장까지 동작하는 게임을 완성할 수 있습니다. 예제 코드는 모두 복사해서 Unity 프로젝트에 바로 넣을 수 있습니다.  

## 따라 만들기

<ExampleCardGrid columns={2}>
  <ExampleCard
    step={1}
    title="1:1 룸 게임 예제"
    tags={['RoomRace.cs', '매칭', '결과 저장']}
    links={[{ label: '예제 보기', href: '../note/room-game-example/' }]}
  >
    로그인한 두 유저가 매칭되어 달리기 경기를 합니다. 매칭 서버 접속부터 게임방 입장, 재접속, 결과 전송과 퇴장까지 한 흐름으로 구현합니다.
  </ExampleCard>
  <ExampleCard
    step={2}
    title="위치 동기화"
    tags={['RoomMotion.cs', '보간', '외삽']}
    links={[{ label: '예제 보기', href: '../note/dead-reckoning/' }]}
  >
    내 캐릭터는 입력대로 바로 움직이고, 상대 캐릭터는 받은 위치를 보간해 부드럽게 따라가게 만듭니다.
  </ExampleCard>
  <ExampleCard
    step={3}
    title="애니메이션 동기화"
    tags={['RoomAnimation.cs', 'Animator']}
    links={[{ label: '예제 보기', href: '../note/animation-sync/' }]}
  >
    이동 속도, 방어 자세, 공격 동작처럼 Animator 파라미터를 위치와 함께 보내 상대 화면에서도 같은 동작이 재생되게 합니다.
  </ExampleCard>
  <ExampleCard
    step={4}
    title="채팅"
    tags={['RoomChat.cs', 'PartyRoom.cs', '대기방', '게임방']}
    links={[{ label: '예제 보기', href: '../note/room-chat/' }]}
  >
    경기 중에 상대와 채팅하고, 친구를 대기방에 초대해 매칭을 신청하기 전에 이야기를 나눕니다.
  </ExampleCard>
</ExampleCardGrid>

## 게임 흐름

예제 게임은 아래 순서로 진행됩니다. 단계마다 사용하는 함수는 [뒤끝매치 구조](/sdk-docs/backend/match/architecture) 문서에서 확인할 수 있습니다.  

```mermaid
flowchart LR
    A[로그인] --> B[매칭 서버 접속<br/>대기방 생성<br/>매칭 신청]
    B --> C[인게임 서버 접속<br/>게임방 입장]
    C --> D[게임 시작]
    D --> E[위치와 애니메이션<br/>동기화, 채팅]
    E --> F[결과 전송<br/>퇴장]
```

## 시작하기 전에

| 준비할 것 | 확인할 곳 |
| --- | --- |
| 뒤끝 베이스 SDK 설치와 Client App ID, Signature Key 입력 | [시작하기 - Unity Project에 뒤끝 인증 정보 적용](/sdk-docs/backend/base/start-up#step3-unity-project에-뒤끝-인증-정보-적용) |
| 뒤끝 콘솔에서 1:1 매칭 카드 생성 | [매치 관리 콘솔 가이드](/guide/console-guide/backnd-match/basic) |
| 회원가입·로그인과 닉네임 생성 | [뒤끝매치 시작하기](/sdk-docs/backend/match/start-up) |

## 예제 프로젝트

<ExampleCardGrid>
  <ExampleCard
    title="뒤끝 예제 프로젝트"
    tags={['GitHub', 'Unity']}
    links={[{ label: 'GitHub에서 보기', href: 'https://github.com/afi-backnd' }]}
  >
    뒤끝 기능을 사용해 만든 Unity 예제 프로젝트를 GitHub에서 내려받을 수 있습니다.
  </ExampleCard>
</ExampleCardGrid>
