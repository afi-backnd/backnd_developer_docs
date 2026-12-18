---
sidebar_label: "게임방 나가기"
description: "게임방 나가기"
---

# 게임방 나가기

게임방에서 나가는 함수는 없습니다.  
게임방은 게임이 종료될 때 닫히며, 이때 모든 유저가 게임방에서 나갑니다.  
결과 처리 완료, 매치 제한 시간 초과, [게임방 폐기](/sdk-docs/backend/match/ingame-server/delete-session)가 모두 게임 종료에 해당합니다.  

게임 도중 [LeaveGameServer](/sdk-docs/backend/match/ingame-server/leave-game-server/leave-server)를 호출하거나 앱을 종료하면 인게임 서버와의 연결만 끊깁니다.  

- 서버는 연결이 끊긴 유저를 게임방에 남겨 두고, 다른 유저에게 [OnSessionOffline](/sdk-docs/backend/match/ingame-server/session-offline)을 호출합니다.  
- 게임이 종료되기 전에는 [수동 재접속](/sdk-docs/backend/match/ingame-server/reconnect-game-server/reconnect)으로 같은 게임방에 다시 들어갈 수 있습니다.  
- 연결이 끊긴 지 1시간이 지나면 게임방에서 나간 것으로 처리되고, 다른 유저에게 그 유저의 [OnLeaveInGameServer](/sdk-docs/backend/match/ingame-server/leave-game-server/leave-server-event)가 호출됩니다.  
- 연결을 끊고 새 매칭을 신청해도 이전 게임이 패배로 처리되지는 않으며, 이전 게임은 남은 유저들끼리 계속 진행됩니다.  
- 결과 처리 방법이 기본이면 연결이 끊긴 유저도 결과를 보내야 하므로, 그 유저가 돌아오지 않으면 결과가 처리되지 않습니다. 자세한 내용은 [게임 결과 메시지 전송](/sdk-docs/backend/match/ingame-server/result/match-result) 문서를 참고해 주세요.  
