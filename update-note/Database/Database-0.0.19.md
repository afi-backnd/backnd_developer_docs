---
title: Database-0.0.19
date: 2026-12-01T10:00
slug: database-0-0-19
---

:::info 업데이트 요약
요청이 사용한 읽기(Read)·쓰기(Write) 사용량을 SDK에서 확인할 수 있습니다.  
테이블과 인덱스를 변경하는 함수에 사용 중단 경고가 추가되었습니다.
:::

:::caution 테이블·인덱스 변경 함수 사용 중단 안내
서버가 게임 클라이언트에서 보낸 테이블·인덱스 변경 요청을 거부합니다. `CreateTable`, `DropTable`, `AlterTable`, `CreateIndex`, `DropIndex`를 호출하면 `permission denied: <작업> requires super access` 오류와 함께 `DatabaseException`이 발생합니다.  
테이블과 인덱스는 뒤끝 콘솔의 [테이블 에디터](/guide/console-guide/database/table-editor/)에서 관리해 주세요.
:::

<!--truncate-->

## 설치 및 업데이트
Unity 편집기에서 **Window → Package Manager**를 열고, 드롭다운 메뉴에서 **My Registries**를 선택합니다. 목록에서 **BACKND Database**를 선택한 뒤 **Update** 버튼(설치하지 않았다면 **Install** 버튼)을 클릭합니다.  
처음 설치한다면 [시작하기](/sdk-docs/database/intro)의 Registry 설정부터 진행해 주세요.  
`com.backnd.database` 0.0.19를 설치하면 `com.backnd.tools` 0.0.6이 함께 설치됩니다.

## 0.0.19 Update
**[Updates]**
- 요청 사용량 확인 추가
	 - `InsertResult`, `MutationResult`, `TransactionResult`에 `ReadBandwidthMB`, `WriteBandwidthMB`가 추가되었습니다. 해당 요청이 사용한 읽기(Read)·쓰기(Write) 사용량이며, 단위는 MiB입니다. 서버 응답에 값이 없으면 `0`입니다.
	 - `Client.LastReadBandwidthMB`, `Client.LastWriteBandwidthMB`로 마지막으로 끝난 요청의 사용량을 확인할 수 있습니다. `ToList()`, `First()`, `FirstOrDefault()`, `Count()`, `Any()`처럼 결과 객체가 없는 조회의 사용량도 확인할 수 있습니다. 자세한 내용은 [요청 사용량 확인](/sdk-docs/database/query#요청-사용량-확인)을 참고해 주세요.
- 테이블·인덱스 변경 함수 사용 중단
	 - `CreateTable`, `DropTable`, `AlterTable`, `CreateIndex`, `DropIndex`에 사용 중단(`[Obsolete]`) 경고가 추가되었습니다. 서버가 게임 클라이언트의 테이블·인덱스 변경 요청을 거부하기 때문입니다. 함수를 호출하는 코드는 컴파일 경고가 나지만 그대로 빌드되며, 테이블과 인덱스는 뒤끝 콘솔에서 관리해 주세요.
