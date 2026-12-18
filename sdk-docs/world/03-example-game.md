---
title: 예제 게임
description: "월드 예제 게임"
---

import ExampleCard, { ExampleCardGrid } from '@site/src/components/ExampleCard';

# 예제 게임

월드 SDK로 만든 Unity 예제 프로젝트를 GitHub에서 제공합니다.  
예제를 내려받아 실행하면 여러 플레이어가 같은 월드에 접속해 함께 움직이는 모습을 바로 확인할 수 있습니다. 각 저장소 첫 화면에서 실행 영상도 볼 수 있습니다.  

## 예제 목록

<ExampleCardGrid>
  <ExampleCard
    title="2D 예제"
    image="/img/docs/guide/world/example-game/world-2d-sample.jpg"
    imageAlt="여러 클라이언트가 같은 2D 월드에 접속해 함께 플레이하는 화면"
    tags={['2D', '물리', 'MIT']}
    links={[
      { label: 'GitHub에서 보기', href: 'https://github.com/afi-backnd/world-2d-sample' },
      { label: '실행 방법', href: '#예제-실행하기' },
    ]}
  >
    물리가 적용된 2D 맵에서 여러 플레이어가 실시간으로 함께 플레이하는 예제입니다.
  </ExampleCard>
  <ExampleCard
    title="3D 예제"
    image="/img/docs/guide/world/example-game/world-3d-sample.jpg"
    imageAlt="여러 플레이어 캐릭터가 같은 3D 월드에서 함께 움직이는 화면"
    tags={['3D', 'URP', 'MIT']}
    links={[
      { label: 'GitHub에서 보기', href: 'https://github.com/afi-backnd/world-3d-sample' },
      { label: '실행 방법', href: '#예제-실행하기' },
    ]}
  >
    URP를 사용하는 3D 맵에서 여러 플레이어가 실시간으로 함께 플레이하는 예제입니다.
  </ExampleCard>
  <ExampleCard
    title="보스 레이드 예제"
    image="/img/docs/guide/world/example-game/world-bossraid-sample.jpg"
    imageAlt="여러 플레이어가 함께 드래곤 보스를 공격하는 화면"
    tags={['3D', '협동', '보스 레이드']}
    links={[
      { label: 'Discord로 문의', href: 'https://discord.gg/w8WTaPttfJ' },
      { label: '소개 보기', href: 'https://github.com/afi-backnd/world-bossraid-sample' },
    ]}
  >
    여러 플레이어가 함께 보스를 공격하고 기여도에 따라 보상을 받는 협동 예제입니다. 에셋 라이선스 문제로 프로젝트 파일은 공개하지 않으므로 Discord로 문의해 주세요.
  </ExampleCard>
</ExampleCardGrid>

## 개발 환경

2D·3D 예제는 다음 환경에서 만들었습니다.  

| 항목 | 버전 |
| --- | --- |
| Unity | 2022.3.62f1 |
| 월드 SDK(`com.backnd.world`) | 0.0.26 |
| URP(3D 예제만) | 14.0.12 |

예제가 사용하는 월드 SDK 버전은 프로젝트의 `Packages/manifest.json`에서 확인할 수 있습니다.  

:::caution 예제의 SDK 버전
2D·3D 예제는 월드 SDK 0.0.26과 Unity 2022.3으로 만들었습니다. 이 문서가 설명하는 최신 월드 SDK는 Unity 6 LTS(6000.0.23f1 이상)가 필요하고, Inspector에 표시되는 항목 이름 등 일부 화면이 예제와 다릅니다.  
예제는 프로젝트에 들어 있는 SDK 버전 그대로 실행해 주세요.  
:::

## 예제 실행하기

2D 예제를 기준으로 설명합니다. 3D 예제도 순서는 같고, 씬과 오브젝트 이름만 다릅니다.  

### 1. 프로젝트 내려받기

저장소를 클론합니다.  

```bash
git clone https://github.com/afi-backnd/world-2d-sample.git
```

Git을 사용하지 않는다면 저장소 페이지에서 **Code → Download ZIP**을 눌러 내려받은 뒤 압축을 풉니다.  

### 2. Unity에서 열기

1. Unity Hub에서 **Add → Add project from disk**를 누르고 내려받은 폴더를 선택합니다.  
2. Unity 2022.3 버전으로 프로젝트를 엽니다.  

예제의 `Packages/manifest.json`에 월드 SDK 레지스트리가 이미 등록되어 있습니다. [SDK 설치](/sdk-docs/worlds/getting-started/install)의 레지스트리 설정은 하지 않아도 되며, 프로젝트를 처음 열 때 월드 SDK가 자동으로 설치됩니다.  

### 3. 콘솔에서 월드 서버 만들기

[프로젝트 설정](/sdk-docs/worlds/getting-started/setup-project) 문서의 **월드 프로젝트 활성화하기**와 **월드 서버 생성하기**를 따라 월드 기능을 켜고 서버를 만듭니다.  

### 4. 키 입력하기

1. Project 창에서 씬을 엽니다.  

   | 예제 | 씬 | 네트워크 매니저 오브젝트 |
   | --- | --- | --- |
   | 2D 예제 | `Assets/Scenes/SampleScene.unity` | `GameNetworkManager` |
   | 3D 예제 | `Assets/Scenes/Playground.unity` | `NetworkManager` |

2. Hierarchy에서 네트워크 매니저 오브젝트를 선택합니다.  
3. Inspector의 **Backnd Client App ID**, **Backnd Signature Key**, **Backnd UUID**에 콘솔의 Client App ID, Signature Key, 월드 서버 UUID를 붙여 넣습니다.  
   콘솔에서 각 값을 찾는 방법은 [프로젝트 설정](/sdk-docs/worlds/getting-started/setup-project)의 **SDK 초기 설정하기**를 참고해 주세요.  
4. 씬을 저장합니다.  

### 5. 실행하기

Unity 에디터에서 **Play** 버튼을 눌러 실행합니다.  
여러 플레이어가 함께 접속하는 모습을 보려면 **File → Build And Run**으로 실행 파일을 만들어 에디터와 함께 실행합니다.  

## 라이선스

2D·3D 예제는 MIT 라이선스를 따릅니다. 자세한 내용은 각 저장소의 `LICENSE` 파일을 확인해 주세요.  
