---
title: Backend-5.18.18
date: 2026-12-18T10:00
slug: backend-5-18-18
---

:::info 업데이트 요약
뒤끝매치의 서버 연결과 인게임 서버 재접속 관련 오류가 수정되었고, 지원이 종료된 뒤끝챗의 공개 타입이 제거되었습니다.
:::

<!--truncate-->

[SDK .NET 4 버전] <a href="https://developer.thebackend.io/sdk/unityPackage/5.18.18/Backend-5.18.18.unitypackage" target="_blank">다운로드</a>

## Versions
- Backend-5.18.18.dll
- Backend-1.1.0.aar

## 5.18.18 Update
**[Updates]**
- [뒤끝매치] 매치 서버 연결 방식이 개선되었습니다.
   - 서버 주소로 조회된 IPv4·IPv6 주소에 차례로 접속을 시도해, 한 주소가 응답하지 않아도 다른 주소로 접속합니다.
   - 작은 데이터를 자주 보낼 때 전송이 늦어지던 현상을 줄였습니다.
- [뒤끝챗] 지원이 종료된 뒤끝챗에서 사용하던 공개 타입이 제거되었습니다.
   - `ChatEventArgs`, `WhisperEventArgs`, `GlobalChatEventArgs`, `NotificationEventArgs`, `RecentChatLogsEventArgs`, `ChatChannelInfo`와 이 타입을 쓰는 이벤트 핸들러 대리자를 제거했습니다. 프로젝트에 이 타입을 참조하는 코드가 남아 있으면 삭제해 주세요.

**[Fixes]**
- [뒤끝매치] 인게임 서버 자동 재접속 관련 오류가 수정되었습니다.
   - 인게임 서버 연결이 연결 재설정이나 TLS 오류로 끊기거나 서버 응답이 95초 동안 없을 때, 자동 재접속을 시도하지 않고 바로 인게임 서버에서 퇴장하던 문제를 수정했습니다. [[재접속]](/sdk-docs/backend/match/ingame-server/reconnect-game-server/architecture)
   - 자동 재접속 중 서버 주소 조회나 연결이 바로 실패하면 재시도와 퇴장 이벤트 없이 멈추던 문제를 수정했습니다.
   - 재접속 연결이 인증을 마치기 전에 끊길 수 있던 문제를 수정했습니다.
   - 재접속을 반복할수록 다음 자동 재접속의 첫 시도가 늦어지던 문제를 수정했습니다.
   - 재접속에 실패해도 재접속 성공 이벤트가 호출되거나, 재접속 뒤 나가지 않은 유저의 퇴장 이벤트가 호출되던 문제를 수정했습니다.
   - 재접속한 클라이언트에서 `IsSuperGamer()`가 `false`를 반환하던 문제를 수정했습니다.
   - 수동 재접속(`JoinGameServer`의 `isReconnect`를 `true`로 호출)이 서버에서 거절된 뒤에도 같은 실패 이벤트를 반복하며 재접속을 계속 시도하던 문제를 수정했습니다. [[재접속 요청]](/sdk-docs/backend/match/ingame-server/reconnect-game-server/reconnect)
- [뒤끝매치] 매치 서버 접속과 이벤트 관련 오류가 수정되었습니다.
   - 매치 서버에 접속하는 동안 `Poll()` 호출과 데이터 송신 함수가 응답하지 않던 문제를 수정했습니다.
   - 서버 접속 준비가 끝나기 전에 `IsMatchServerConnect()`·`IsInGameServerConnect()`가 `true`를 반환해, 그때 보낸 요청으로 연결이 끊길 수 있던 문제를 수정했습니다.
   - 접속이 끝나기 전에 `LeaveMatchMakingServer()`·`LeaveGameServer()`를 호출하면 퇴장 이벤트 대신 접속 성공 이벤트가 호출되던 문제를 수정했습니다.
   - 대기방 채팅과 일부 릴레이 데이터의 발신자가 받는 유저 자신으로 표시되던 문제를 수정했습니다.
   - 채팅 메시지 등 매치 함수의 문자열 인자가 UTF-8로 1,024바이트를 넘을 때 한도를 512바이트로 잘못 알리는 예외가 발생하던 문제를 수정했습니다(이제 `ArgumentException`이 발생합니다). [[채팅 메시지의 크기 제한]](/sdk-docs/backend/match/note/throttling#채팅-메시지의-크기-제한)
   - 기기 시간을 바꾸면 재접속 제한 시간, 데이터 송신량 제한, 지연 시간 측정이 잘못 계산되던 문제를 수정했습니다.

## SDK 포함 Nuget

| nuget 이름                     | 버전       | 라이센스                             |
| ----------------------------- | ---------- | ----------------------------------- |
| WebSocket4Net 0.14.1          | 0.14.1     | APACHE LICENSE, VERSION 2.0         |
| LitJson                       | 0.17.0     | The Unlicense                       |
| .NET Reactor                  | 7.9.0.0    | End-User License Agreement("EULA") |
