---
sidebar_label: 빌드 & 배포
description: "빌드 & 배포"
---

# 빌드 & 배포

Unity에서 Linux 서버 빌드 후 콘솔에 업로드하면 서버가 배포되고 자동 스케일링됩니다. 서버 인프라 구축 없이 게임 개발에 집중할 수 있습니다.

## 빌드

### Unity 빌드 설정

1. Unity 편집기에서 **File > Build Settings**로 이동합니다.
![빌드 설정 메뉴](/img/docs/guide/world/sdk/build/01.png)

2. **Platform**에서 **Dedicated Server**를 선택합니다.
![서버 플랫폼 선택](/img/docs/guide/world/sdk/build/02.png)

3. **Target Platform**을 **Linux**로 선택합니다.
![Linux 선택](/img/docs/guide/world/sdk/build/03.png)

4. **Switch Platform** 버튼을 클릭하여 플랫폼을 변경합니다.
![Switch Platform 버튼](/img/docs/guide/world/sdk/build/04.png)

5. 우측 하단의 **Build** 버튼을 클릭합니다.
![Build 버튼](/img/docs/guide/world/sdk/build/05.png)

6. 빌드 파일의 이름을 입력하고 저장 위치를 선택합니다.
![빌드 파일 저장](/img/docs/guide/world/sdk/build/06.png)

## 배포

### 빌드 파일 준비

1. 빌드가 완료된 폴더로 이동하여 생성된 파일들의 상위 폴더를 선택합니다.
![상위 폴더 선택](/img/docs/guide/world/sdk/build/07.png)

2. 선택한 폴더를 zip 또는 gz 형식으로 압축합니다.
![폴더 압축](/img/docs/guide/world/sdk/build/08.png)

### 서버 업로드

1. 콘솔 페이지에서 **월드 서버**를 클릭합니다.
![월드 메뉴 선택](/img/docs/guide/world/sdk/build/09.png)

2. 월드 서버 목록에서 배포 해야 할 월드 서버를 선택합니다.
![월드 서버 메뉴](/img/docs/guide/world/sdk/build/10.png)

3. **빌드 파일 업로드** 버튼을 클릭하여 압축한 빌드 파일을 업로드합니다.
![빌드 파일 업로드](/img/docs/guide/world/sdk/build/11.png)

## 빌드 파일 요구사항

### 압축 파일 형식
- 지원: `.zip`, `.gz`
- 미지원: `.rar`, `.7z` 등

### 파일명 규칙
압축 파일명과 빌드 파일명이 동일해야 합니다:
```
✅ 올바른 예시:
MyGame.zip
└── MyGame.x86_64
└── MyGame_Data/

❌ 잘못된 예시:
MyGame_v1.zip
└── MyGame.x86_64  // 파일명 불일치
```

### 파일 구조
실행 파일은 최상위 디렉토리에 위치해야 합니다:
```
✅ 올바른 구조:
MyGame.zip
├── MyGame.x86_64       // 최상위 위치
├── MyGame_Data/
│   ├── Resources/
│   ├── Managed/
│   └── ...

❌ 잘못된 구조:
MyGame.zip
├── Build/
│   └── MyGame.x86_64   // 하위 디렉토리에 위치
└── MyGame_Data/
```

:::note
빌드 파일 업로드 시 다음 사항을 반드시 확인해주세요:
- 압축 파일과 실행 파일의 이름이 반드시 일치해야 합니다.
- 실행 파일은 반드시 최상위 디렉토리에 있어야 합니다.
- zip 또는 gz 형식만 지원됩니다.
:::

## 0.2.7로 올릴 때 배포 순서

0.2.7은 0.2.6과 호환되지 않는 변경을 포함합니다. 서버 빌드와 클라이언트 빌드를 함께 0.2.7로 올리세요.

- **접속 방식:** 0.2.7 클라이언트는 0.2.6 서버에 접속하지 못하고 `HandshakeFailed`로 끝납니다.
- **NetworkTransform·NetworkRigidbody:** 동기화 메시지 형식이 바뀌었습니다. 0.2.6 클라이언트가 이 컴포넌트가 붙은 플레이어로 0.2.7 서버에 접속하면, 위치를 보내기 시작할 때 서버가 읽지 못해 그 연결을 끊습니다.
- **NetworkBehaviour가 33개 이상인 오브젝트:** 어느 컴포넌트의 값이 바뀌었는지 알리는 형식이 바뀌었습니다. 한 NetworkIdentity에 NetworkBehaviour가 33개 이상 붙어 있으면 0.2.6과 섞어 쓸 때 값이 다른 컴포넌트에 적용됩니다.

권장 순서는 다음과 같습니다.

1. 0.2.7 서버 빌드와 0.2.7 클라이언트 빌드를 함께 준비합니다.
2. 서버 빌드를 배포한 뒤 곧바로 클라이언트 업데이트를 강제합니다(스토어 강제 업데이트 등).
3. 업데이트하지 않은 0.2.6 클라이언트에는 업데이트 안내를 보여 주세요.

| 서버 | 클라이언트 | 결과 |
|---|---|---|
| 0.2.6 | 0.2.6 | 지금과 같습니다 |
| 0.2.7 | 0.2.7 | 인증, 중복 로그인, 재접속을 씁니다 |
| 0.2.7 | 0.2.6 | NetworkTransform·NetworkRigidbody를 쓰는 플레이어는 위치를 보내기 시작하면 끊깁니다. 이 컴포넌트를 쓰지 않는 게임만 입장 정책 `AllowLegacy`(기본값)에서 접속합니다 |
| 0.2.6 | 0.2.7 | 접속하지 못하고 `HandshakeFailed`로 끝납니다 |

:::warning
0.2.7로 올린 뒤에 서버만 0.2.6으로 되돌리면 0.2.7 클라이언트는 접속하지 못합니다. 되돌려야 하면 서버와 클라이언트를 함께 되돌리세요.
:::

## 서버 예외 처리

Dedicated Server로 빌드한 서버는 클라우드와 로컬 모두, 메인 스레드에서 예외(`LogType.Exception`)나 Assert 로그가 나오면 종료합니다. 클라우드에서는 월드 서버가 다시 시작되고, 재시작이 반복되면 콘솔에서 월드 서버가 오류 상태로 표시됩니다. 로컬에서 Dedicated Server 빌드로 시험할 때도 같은 조건으로 종료하므로, 배포 전에 같은 오류를 확인할 수 있습니다. 에디터에서는 종료하지 않습니다.

| 예외가 난 곳 | 처리 |
|---|---|
| `Update` 등에서 처리하지 않은 예외 | 종료 |
| `OnStartServer` 같은 수명 주기 콜백 | 종료 |
| `NetworkIdentity.clientAuthorityCallback`, `NetworkDiagnostics`의 메시지 이벤트 구독자 | 종료 |
| `OnSerialize`·`OnDeserialize` | 오류 로그를 남기고 계속 실행. 서버가 클라이언트가 보낸 상태를 읽다 실패하면 기본 설정에서 그 연결을 끊음 |
| `[Command]`와 메시지 처리기(그 안에서 불리는 NetworkManager의 `OnServerReady`·`OnServerAddPlayer` 포함) | 기본 설정에서는 그 연결만 끊고 오류 로그를 남김 |
| SDK가 처리 중 잡아서 복구한 실패(NetworkScene 작업과 이동 처리, 관심 영역 갱신) | 오류 로그만 남기고 계속 실행 |

게임 코드에서 예상한 실패는 예외를 던지지 말고 직접 처리하십시오. 기록만 남기려면 `Debug.LogError`를 쓰십시오.
