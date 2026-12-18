---
description: "매치 기록"
---

import ConsoleLinkButton from '@site/src/components/ConsoleLinkButton';

# 매치 기록

뒤끝 콘솔에서 유저의 매칭 기록을 매칭 카드별로 조회할 수 있습니다.  
SDK에서는 [GetMatchRecord](/sdk-docs/backend/match/get-record) 함수로 같은 기록을 조회할 수 있습니다.  

<ConsoleLinkButton text="매치 기록 바로가기" menu="realtimeMatch/record" feature="뒤끝매치" title="매치 기록" />

<img src="https://developer.thebackend.io/static/img/newconsole/match/뒤끝매치--매치-기록.png" />

시즌 단위가 '기간 없음'인 매칭 카드의 **기록일**은 매칭 카드의 **생성일**입니다.  

시즌 단위를 '주간'이나 '월간'으로 설정한 매칭 카드의 **기록일**은 **시즌 시작 날짜**입니다.  
<img src="https://developer.thebackend.io/static/img/newconsole/match/뒤끝매치--매치-기록-내역.png" />
