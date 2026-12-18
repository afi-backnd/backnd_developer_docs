---
sidebar_label: "레이턴시 확인"
description: "Latency"
---

# Latency

public Latency **Latency**();

## 설명

인게임 서버와 클라이언트 사이의 왕복 지연 시간(RTT)을 밀리초(ms) 단위로 확인할 수 있습니다.  

- 인게임 서버에 접속해 있는 동안 SDK가 서버와 핑을 주고받아 지연 시간을 측정합니다. 응답을 받은 뒤 약 3초마다 다시 측정합니다.  
- 측정에는 기기 시간과 무관한 시계를 사용합니다. 기기의 시간 설정이 바뀌어도 측정값은 영향을 받지 않습니다.  
- 매칭 서버의 지연 시간은 제공하지 않습니다.  
- 인게임 서버에 접속한 직후에는 측정값이 없을 수 있습니다. 첫 측정값은 `OnSessionJoinInServer` 이벤트가 성공으로 호출된 뒤 서버의 첫 핑 응답을 받으면 기록됩니다.  
- 인게임 서버와의 접속이 종료되면 측정값이 초기화됩니다. 자동 재접속 중에는 이전 측정값이 유지됩니다.  

## 측정 예시

2026년 12월에 라이브 인게임 서버에서 측정한 왕복 지연 시간입니다.  
서울의 Wi-Fi 환경에서 PC 클라이언트로 1인·2인 게임을 4번 진행했습니다. 게임마다 90초 동안 초당 20번씩 `SendDataToInGameRoom`으로 데이터를 보내고, 보낸 데이터가 인게임 서버를 거쳐 자신에게 돌아오기까지 걸린 시간을 쟀습니다.  
`Latency` 함수의 측정값은 핑 응답 시간이므로 아래 값과 측정 방법이 다릅니다.  

| 항목 | 측정값 |
| :--- | :--- |
| 중앙값 | 7~10ms |
| 95번째 백분위수(100번 중 95번은 이 값 이하) | 14~18ms |
| 최댓값 | 55~104ms |

통신 환경에 따라 지연 시간이 순간적으로 늘어날 수 있습니다. 실제 값은 유저의 기기와 통신 환경, 서버와의 거리에 따라 다르므로 서비스 환경에서 `Latency` 함수로 확인해 주세요.  

## Latency 클래스

| Value      | Type | Description                       |
| :--------- | :--- | :-------------------------------- |
| NowLatency | long | 가장 최근에 측정한 지연 시간      |
| MinLatency | long | 측정한 지연 시간 중 최솟값        |
| MaxLatency | long | 측정한 지연 시간 중 최댓값        |
| AvgLatency | long | 측정한 지연 시간의 평균(소수점 이하 버림) |

## Example

### long 타입으로 확인

```csharp
// 현재 레이턴시
long now = Backend.Match.Latency().NowLatency;
// 최대 레이턴시
long max = Backend.Match.Latency().MaxLatency;
// 최소 레이턴시
long min = Backend.Match.Latency().MinLatency;
// 평균 레이턴시
long avg = Backend.Match.Latency().AvgLatency;

Debug.Log(avg);
// 출력 예
// 7
```

### string 타입으로 확인

시간 뒤에 **ms**가 붙은 문자열을 리턴합니다.  

```csharp
// 최소/평균/최대 레이턴시
Backend.Match.Latency().ToString();
// 현재 레이턴시
Backend.Match.Latency().ToString("now");
// 최대 레이턴시
Backend.Match.Latency().ToString("max");
// 최소 레이턴시
Backend.Match.Latency().ToString("min");
// 평균 레이턴시
Backend.Match.Latency().ToString("avg");

Debug.Log(Backend.Match.Latency().ToString());
Debug.Log(Backend.Match.Latency().ToString("now"));
// 출력 예
// RTT Min/Avg/Max: 7/8/8 ms
// 7 ms
```

`ToString`에 "now", "max", "min", "avg" 이외의 값을 넣으면 `ToString()`과 같은 문자열을 리턴합니다.  

## 측정값이 없는 경우

매칭 서버에만 접속해 있거나, 인게임 서버에 접속한 뒤 첫 측정값을 받기 전에는 아래 값이 리턴됩니다.  

| Value      | 값                                        |
| :--------- | :---------------------------------------- |
| MinLatency | long.MaxValue(9223372036854775807)        |
| NowLatency | 0                                         |
| MaxLatency | 0                                         |
| AvgLatency | 0                                         |
