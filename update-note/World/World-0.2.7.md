---
title: World-0.2.7
date: 2026-12-01T10:00
slug: world-0-2-7
---


:::info 업데이트 요약
접속할 때 서버가 토큰으로 사용자를 확인하는 인증 단계가 추가되었습니다.  
중복 로그인 처리와 재접속 기능이 추가되었습니다.  
NetworkTransform에 서버 이동 검증과 서버 텔레포트가 추가되었습니다.  
NetworkScene 입장 규칙이 정리되고, 서버에서 플레이어를 입장시키는 API가 추가되었습니다.  
동시에 접속한 클라이언트가 접속하지 못하던 문제를 비롯한 여러 문제가 수정되었습니다.
:::

:::danger 호환성 변경 안내
0.2.7은 0.2.6 이하와 함께 쓸 수 없습니다. 0.2.7 클라이언트는 0.2.6 서버에 접속하지 못하고, NetworkTransform·NetworkRigidbody를 쓰는 0.2.6 클라이언트는 0.2.7 서버에 위치를 보내기 시작하면 연결이 끊깁니다. 서버 빌드와 클라이언트 빌드를 함께 올려 주세요. 배포 순서는 [빌드 & 배포](/sdk-docs/worlds/build-deploy)를 참고해 주세요.  
`StartClient`에 넘기는 값은 사용자 ID가 아니라 서버에 전달되는 토큰으로 바뀌었습니다. 사용자 ID는 서버가 정합니다. 자세한 내용은 [인증과 중복 로그인](/sdk-docs/worlds/advanced/authentication)을 참고해 주세요.  
IL Weaver가 `com.backnd.tools` 패키지로 분리되었습니다. Package Manager의 Scoped Registry에서 Scope를 `com.backnd`로 바꿔 주세요. 자세한 내용은 [SDK 설치](/sdk-docs/worlds/getting-started/install)를 참고해 주세요.  
unreliable 메시지 최대 크기, 직접 만든 Transport의 `ClientConnect`, `NetworkSceneInstance.lastPlayerLeftTime`, NetworkTransform 스냅샷 버퍼 접근도 바뀌었습니다. 올리기 전에 [0.2.7로 올릴 때 확인할 점](/sdk-docs/worlds/advanced/authentication#027로-올릴-때-확인할-점)을 확인해 주세요.
:::

<!--truncate-->

## 0.2.7 Update
**[Updates]**
- 접속 인증 추가
	 - 클라이언트는 `StartClient(token)`으로 토큰을 보내고, 서버는 `OnServerAuthenticate`에서 토큰을 확인한 뒤 `ServerAcceptAuthentication` 또는 `ServerRejectAuthentication`을 호출합니다. 토큰에 캐릭터 정보 JSON을 담는 방식과, 게임 웹 서버가 발급한 일회성 티켓을 인증 서버에서 확인하는 방식을 모두 쓸 수 있습니다.
	 - 입장 정책(`Authentication Policy`)으로 0.2.6 클라이언트나 확인하지 않은 접속을 거절할 수 있습니다.
- 중복 로그인과 재접속 추가
	 - 게임이 확인한 같은 사용자 ID로 다시 로그인하면 `Duplicate Login Policy`에 따라 기존 연결을 끊거나, 새 로그인을 거절하거나, 둘 다 허용합니다. 기존 플레이어를 새 연결이 그대로 이어받게(`TakeOver`) 할 수도 있습니다.
	 - 기존 연결을 끊을 때(`Respawn`, 기본값)는 기존 플레이어가 남아 있는 상태로 기존 연결의 `OnServerDisconnect`가 불리므로, 연결이 끊길 때 저장하는 코드가 그대로 동작합니다.
	 - 연결이 끊긴 뒤 `ReconnectClient()`로 다시 접속하면 플레이어와 인증 정보를 이어받습니다.
	 - 연결이 끊긴 이유를 `NetworkClient.disconnectReason`으로 확인할 수 있습니다.
- NetworkTransform 서버 이동 검증과 텔레포트 추가
	 - `Enable Server Validation`을 켜면 서버가 소유 클라이언트가 보낸 위치를 최대 속도 기준으로 검사하고, 넘으면 보정합니다. 기본값은 꺼짐이며 NetworkRigidbody에도 같은 설정이 있습니다.
	 - 서버에서 `ServerTeleport`로 순간이동시키면 서버, 소유 클라이언트, 다른 클라이언트에 같은 위치가 적용됩니다.
	 - 원격 오브젝트의 위치 보간이 개선되었습니다.
- NetworkScene 입장 규칙 정리와 서버 입장 API 추가
	 - 다른 플레이어와 함께 입장하는 요청은 파티장만 할 수 있고, 함께 입장할 플레이어는 모두 파티원이며 같은 장면에 있어야 합니다.
	 - 매칭처럼 파티가 아닌 묶음은 서버에서 `NetworkSceneManager.LoadNetworkScene(sceneName, players)`로 입장시킬 수 있습니다.
	 - NetworkScene 인스턴스에서 다른 인스턴스로 바로 옮길 수 있습니다.
- 서버 예외 처리 변경
	 - Dedicated Server 빌드는 로컬에서도 클라우드와 같이 메인 스레드에서 예외나 Assert 로그가 나오면 종료합니다. SDK가 처리 중 복구할 수 있는 실패는 오류 로그만 남기고 계속 실행합니다.
- Player Prefab 설정 변경
	 - `OnServerAddPlayer`를 재정의해 프리팹을 직접 고르면 Player Prefab을 비워 둘 수 있습니다.

**[Fixes]**
- 같은 순간에 접속한 클라이언트 중 일부가 오류 없이 접속하지 못하던 문제를 수정했습니다.
- 일정한 속도로 계속 움직이는 원격 캐릭터의 애니메이션이 약 1초 뒤 멈추던 문제를 수정했습니다. (NetworkAnimator)
- 텔레포트 뒤 원격 오브젝트의 위치가 어긋나던 문제를 수정했습니다. (NetworkTransform)
- 소유 클라이언트가 바꾼 `isKinematic` 값이 덮어써지던 문제를 수정했습니다. (NetworkRigidbody)
- NetworkScene 인스턴스로 옮긴 클라이언트에 이전 장면의 플레이어가 계속 보이던 문제를 수정했습니다.
- 같은 씬의 다른 인스턴스로 옮긴 클라이언트와 인스턴스를 옮긴 호스트가 준비 완료 상태로 돌아오지 않던 문제를 수정했습니다.
- 빈 NetworkScene 인스턴스가 정리되지 않고 남던 문제를 수정했습니다.
- 빈 인스턴스 정리 시간과 파티 초대 만료 시간이 서버 시계 변경에 영향을 받던 문제를 수정했습니다.
- NetworkBehaviour가 33개 이상 붙은 오브젝트에서 동기화 값이 다른 컴포넌트로 들어가던 문제를 수정했습니다.
- 길이가 잘못된 메시지 묶음을 받으면 그 연결의 수신 처리가 멈추던 문제를 수정했습니다. 이제 그 연결을 끊습니다.
- RemoteConfig를 불러온 뒤에도 `IsLoaded`가 `true`가 되지 않던 문제와, 잘못된 값이 있는 설정이 일부만 적용되던 문제를 수정했습니다. 이제 잘못된 값이 있으면 이전 설정을 유지합니다.
- 클라이언트의 일시정지 상태가 곧바로 해제되던 문제를 수정했습니다. 이제 창 포커스를 잃거나 앱이 백그라운드로 간 플레이어는 다른 플레이어에게 일시정지 상태로 보입니다.
- 나중에 보이기 시작한 플레이어의 일시정지 상태가 전달되지 않던 문제를 수정했습니다.
- 연결이 끊긴 클라이언트가 가지고 있던 씬 오브젝트의 권한이 정리되지 않던 문제를 수정했습니다.
