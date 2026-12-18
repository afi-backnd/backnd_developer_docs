---
sidebar_label: "1:1 룸 게임 예제"
description: "로그인한 두 유저가 뒤끝매치로 달리기 경기를 합니다. 매칭, 캐릭터 생성, 동기화, 채팅, 재접속, 경기 결과 전송과 퇴장까지 구현합니다."
---

# 1:1 룸 게임 예제

두 캐릭터가 나란히 출발해 먼저 결승선에 도착한 쪽이 이기는 게임을 만들어 보겠습니다. 한쪽에서 방향키를 누르면 내 캐릭터가 바로 움직이고, 다른 쪽에서는 같은 캐릭터의 위치와 달리기 동작이 함께 바뀝니다.

## 실행 준비

1. [뒤끝 콘솔](/guide/console-guide/backnd-match/basic)에서 매칭 카드를 만듭니다. 매칭 타입은 **랜덤**, 모드는 **1:1**, 결과 처리 방법은 **슈퍼 게이머**로 선택하고 샌드박스는 끕니다. 매칭 카드의 `inDate`를 복사합니다. [GetMatchList](/sdk-docs/backend/match/get-list)로도 확인할 수 있습니다.
2. Unity 2022.3 프로젝트에 [뒤끝 베이스 SDK](/sdk-docs/backend/base/start-up)를 설정합니다. 두 기기에서 닉네임이 있는 서로 다른 계정으로 [로그인](/sdk-docs/backend/base/user/signup-and-login)해 주세요. 입력은 Unity의 Input Manager를 사용합니다. **Project Settings > Player > Active Input Handling**은 **Input Manager (Old)** 또는 **Both**로 설정합니다.
3. `Assets` 폴더에 [RoomMotion.cs](/sdk-docs/backend/match/note/dead-reckoning), [RoomAnimation.cs](./04-animation-sync.md), [채팅 예제](/03-match/03-note/06-room-chat.md)의 `RoomUi.cs`와 `RoomChat.cs`, 아래의 `RoomRace.cs`를 저장합니다. `RoomChat`은 `RoomUi`로 채팅 창을 만드므로 두 파일을 함께 저장해야 합니다.
4. 씬에 Capsule을 만들고 `RoomMotion`을 추가합니다. `RoomAnimation`도 함께 추가됩니다. Capsule을 Project 창으로 드래그해 프리팹을 만들고 씬에는 원본을 남기지 않습니다. 애니메이션을 확인할 때는 Capsule 대신 [Animator를 설정한 캐릭터](./04-animation-sync.md)를 사용합니다.
5. Main Camera의 Position을 `(0, 12, 0)`, Rotation을 `(90, 0, 0)`으로 설정합니다. 결승선은 Cube의 Position을 `(0, 0, 4)`, Scale을 `(10, 0.1, 0.1)`로 설정해 표시합니다.
6. 빈 게임 오브젝트에 `RoomRace`와 `RoomChat`을 추가하고 **Player Prefab**에 프리팹을, **Card In Date**에 매칭 카드의 `inDate`를, **Chat**에 같은 오브젝트의 `RoomChat`을 지정합니다. 로그인 후 진입하는 씬에 배치하거나, 같은 씬에서 로그인한다면 오브젝트를 비활성화해 두었다가 로그인 성공 후 활성화합니다.

두 기기에서 같은 씬을 실행합니다. 1:1 매칭에서는 두 유저가 서로 다른 대기방에서 같은 카드로 매칭을 신청합니다. 친구를 내 대기방에 초대하지 않습니다.

## 매칭부터 퇴장까지

| 순서 | 실행할 작업 | 다음 단계로 넘어가는 조건 |
| :--- | :--- | :--- |
| 1 | 콜백을 등록하고 [진행 중인 게임을 조회](/sdk-docs/backend/match/ingame-server/reconnect-game-server/is-game-active)합니다. | 같은 카드의 게임이 있으면 재접속합니다. `404`이면 [매칭 서버에 접속](/sdk-docs/backend/match/server/join-match-making-sever/join-server)하고 [OnJoinMatchMakingServer](/sdk-docs/backend/match/server/join-match-making-sever/join-server-event)에서 성공을 확인합니다. |
| 2 | [대기방을 만듭니다.](/sdk-docs/backend/match/server/create-match-room/create-room) | [OnMatchMakingRoomCreate](/sdk-docs/backend/match/server/create-match-room/create-room-event)가 성공합니다. |
| 3 | [매칭을 신청](/sdk-docs/backend/match/server/request-match/request-match)합니다. | [OnMatchMakingResponse](/sdk-docs/backend/match/server/request-match/responses)가 `Match_InProgress`이고 `Reason`이 비어 있을 때만 기다립니다. `Already match making in progress.`이면 진행 중인 게임이 있어 신청이 거절된 것입니다. `Success`이면 인게임 서버 주소, 포트와 게임방 토큰을 보관합니다. |
| 4 | [매칭 서버에서 나가고](/sdk-docs/backend/match/server/left-match-making-sever/left-server) [인게임 서버에 접속](/sdk-docs/backend/match/ingame-server/join-game-server/join-server)합니다. | [OnSessionJoinInServer](/sdk-docs/backend/match/ingame-server/join-game-server/join-server-event)에서 접속 완료를 확인합니다. |
| 5 | [게임방에 입장](/sdk-docs/backend/match/ingame-server/join-session/join-room)합니다. | [기존 유저 목록](/sdk-docs/backend/match/ingame-server/join-session/session-list)과 [이후 입장한 유저](/sdk-docs/backend/match/ingame-server/join-session/join-room-event)로 내 세션 ID와 상대 세션 ID를 구분합니다. |
| 6 | [OnMatchInGameStart](/sdk-docs/backend/match/ingame-server/match-in-game-start)에서 두 캐릭터를 만듭니다. | 내 상태를 [송신](/sdk-docs/backend/match/ingame-server/send-data/send-data-to-game-room)하고 상대 상태를 [수신](/sdk-docs/backend/match/ingame-server/send-data/recieve-data-from-game-room)합니다. |
| 7 | 결승선에 도착하면 현재 [슈퍼 게이머](/sdk-docs/backend/match/supervisor-and-superuser)가 [MatchEnd](/sdk-docs/backend/match/ingame-server/result/match-result)로 결과를 보냅니다. | 두 유저 모두 [OnMatchResult](/sdk-docs/backend/match/ingame-server/result/match-game-result)로 처리 결과를 받고 [OnLeaveInGameServer](/sdk-docs/backend/match/ingame-server/leave-game-server/leave-server-event)에서 퇴장을 확인합니다. |

이벤트를 받으려면 [메시지 송수신 함수](/sdk-docs/backend/match/pingpong)를 주기적으로 호출해야 합니다. 예제에서는 `RoomRace.Update`에서 `Backend.Match.Poll()`을 매 프레임 호출합니다. 다른 스크립트에서 별도로 호출하지 않아도 됩니다.

## RoomRace.cs

```csharp
using System;
using System.Collections.Generic;
using BackEnd;
using BackEnd.Tcp;
using UnityEngine;

public sealed class RoomRace : MonoBehaviour
{
    [SerializeField] private RoomMotion playerPrefab;
    [SerializeField] private string cardInDate;
    [SerializeField] private RoomChat chat;

    private const float FINISH_Z = 4f;
    private MatchInGameRoomInfo mRoom;
    private SessionId mMyId;
    private SessionId mPeerId;
    private RoomMotion mMine;
    private RoomMotion mPeer;
    private Vector3 mStart;
    private bool mOnline;
    private bool mPeerOffline;
    private bool mRestoreMine;
    private bool mRetryJoin;
    private MatchGameResult mPendingResult;
    private bool mSubmitted;
    private bool mEnded;
    private uint mWaitForSequence;

    private void Start()
    {
        Backend.Match.OnJoinMatchMakingServer += JoinedLobby;
        Backend.Match.OnMatchMakingRoomCreate += CreatedRoom;
        Backend.Match.OnMatchMakingResponse += Matched;
        Backend.Match.OnLeaveMatchMakingServer += LeftLobby;
        Backend.Match.OnSessionJoinInServer += JoinedServer;
        Backend.Match.OnSessionListInServer += Listed;
        Backend.Match.OnMatchInGameAccess += Entered;
        Backend.Match.OnMatchInGameStart += BeginRace;
        Backend.Match.OnSessionOffline += Offline;
        Backend.Match.OnSessionOnline += Online;
        Backend.Match.OnMatchRelay += Relay;
        Backend.Match.OnMatchResult += Result;
        Backend.Match.OnLeaveInGameServer += LeftGame;
        Backend.Match.OnException += Debug.LogException;

        FindGame(true);
    }

    private void FindGame(bool allowNewGame)
    {
        var result = Backend.Match.IsGameRoomActivate();

        if (allowNewGame && result.GetStatusCode() == "404")
        {
            if (!Backend.Match.JoinMatchMakingServer(out ErrorInfo error))
            {
                StopRace("매칭 서버 접속 요청 실패: " + error);
            }

            return;
        }

        if (result.GetStatusCode() != "200")
        {
            StopRace("진행 중인 게임 조회 실패: " + result.GetStatusCode());
            return;
        }

        var room = result.GetReturnValuetoJSON();

        if (room["match_card_inDate"].ToString() != cardInDate)
        {
            StopRace("진행 중인 게임의 매칭 카드가 다릅니다.");
            return;
        }

        mRestoreMine = mMine == null;
        Connect(room["serverPublicHostName"].ToString(), Convert.ToUInt16(room["serverPort"].ToString()), true);
    }

    private void JoinedLobby(JoinChannelEventArgs args)
    {
        if (args.ErrInfo.Category != ErrorCode.Success)
        {
            StopRace("매칭 서버 접속 실패: " + args.ErrInfo);
            return;
        }

        Backend.Match.CreateMatchRoom();
    }

    private void CreatedRoom(MatchMakingInteractionEventArgs args)
    {
        if (args.ErrInfo != ErrorCode.Success)
        {
            StopRace("대기방 생성 실패: " + args.Reason);
            return;
        }

        Backend.Match.RequestMatchMaking(MatchType.Random, MatchModeType.OneOnOne, cardInDate);
    }

    private void Matched(MatchMakingResponseEventArgs args)
    {
        if (args.ErrInfo == ErrorCode.Match_InProgress && string.IsNullOrEmpty(args.Reason))
        {
            Debug.Log("상대를 찾고 있습니다.");
            return;
        }

        if (args.ErrInfo != ErrorCode.Success)
        {
            StopRace("매칭 실패: " + args.Reason);
            return;
        }

        mRoom = args.RoomInfo;
        Backend.Match.LeaveMatchMakingServer();
    }

    private void LeftLobby(LeaveChannelEventArgs args)
    {
        if (mEnded)
        {
            return;
        }

        if (mRoom == null || args.ErrInfo.Category != ErrorCode.Success)
        {
            StopRace("매칭 서버 접속 종료: " + args.ErrInfo);
            return;
        }

        var endpoint = mRoom.m_inGameServerEndPoint;
        Connect(endpoint.m_address, endpoint.m_port, false);
    }

    private void Connect(string address, ushort port, bool resume)
    {
        if (!Backend.Match.JoinGameServer(address, port, resume, out ErrorInfo error))
        {
            StopRace("인게임 서버 접속 요청 실패: " + error);
        }
    }

    private void JoinedServer(JoinChannelEventArgs args)
    {
        if (args.ErrInfo.Category != ErrorCode.Success)
        {
            StopRace("인게임 서버 접속 실패: " + args.ErrInfo);
            return;
        }

        mOnline = true;
        mMyId = Backend.Match.GetMySessionId();

        if (args.ErrInfo.Detail == ErrorCode.NetworkOnline)
        {
            mSubmitted = false;

            if (mMine != null && !mRestoreMine)
            {
                mWaitForSequence = mPeerOffline ? 0 : mMine.Sequence + 1;
                mMine.RequestSnapshot();
            }

            return;
        }

        Backend.Match.JoinGameRoom(mRoom.m_inGameRoomToken);
    }

    private void Listed(MatchInGameSessionListEventArgs args)
    {
        if (args.ErrInfo != ErrorCode.Success)
        {
            StopRace("게임방 목록 수신 실패: " + args.Reason);
            return;
        }

        mMyId = Backend.Match.GetMySessionId();
        mPeerId = SessionId.None;

        foreach (var member in args.GameRecords)
        {
            if (member.m_sessionId != mMyId)
            {
                mPeerId = member.m_sessionId;
            }
        }
    }

    private void Entered(MatchInGameSessionEventArgs args)
    {
        if (args.ErrInfo != ErrorCode.Success)
        {
            StopRace("게임방 입장 실패: " + args.Reason);
            return;
        }

        if (args.GameRecord.m_sessionId != mMyId)
        {
            mPeerId = args.GameRecord.m_sessionId;
        }
    }

    private void BeginRace()
    {
        if (mEnded || mMine != null)
        {
            return;
        }

        if (mPeerId == SessionId.None)
        {
            StopRace("1:1 매칭 카드와 샌드박스 설정을 확인해 주세요.");
            return;
        }

        float x = (uint)mMyId < (uint)mPeerId ? -2f : 2f;
        mStart = new Vector3(x, 1, -4);
        mMine = Instantiate(playerPrefab, mStart, Quaternion.identity);
        mPeer = Instantiate(playerPrefab, new Vector3(-x, 1, -4), Quaternion.identity);
        Debug.Log(x < 0 ? "왼쪽이 내 캐릭터입니다." : "오른쪽이 내 캐릭터입니다.");
    }

    private void PeerDisconnected()
    {
        mPeerOffline = true;
        mWaitForSequence = 0;
    }

    private void Offline(MatchInGameSessionEventArgs args)
    {
        if (args.GameRecord.m_sessionId == mPeerId)
        {
            PeerDisconnected();
        }
        else if (args.GameRecord.m_sessionId == mMyId)
        {
            mOnline = false;

            if (mMine != null)
            {
                mMine.Animation.SetInput(0, false, false, false);
            }
        }
    }

    private void Online(MatchInGameSessionEventArgs args)
    {
        if (args.ErrInfo == ErrorCode.Success && args.GameRecord.m_sessionId == mPeerId)
        {
            mPeerOffline = false;
            mMine?.RequestSnapshot();
        }
    }

    private void Relay(MatchRelayEventArgs args)
    {
        if (!mOnline || mPeer == null || mEnded || args.ErrInfo != ErrorCode.Success || args.From.SessionId != mPeerId)
        {
            return;
        }

        if (mPeer.Receive(args.BinaryUserData, Time.unscaledTimeAsDouble, mMine, mWaitForSequence, mRestoreMine))
        {
            mPeerOffline = false;
            mWaitForSequence = 0;
            mRestoreMine = false;
        }
    }

    private void Update()
    {
        Backend.Match.Poll();

        if (mRetryJoin && !mEnded)
        {
            mRetryJoin = false;
            FindGame(false);
        }

        if (!mOnline || mMine == null || mEnded || mRestoreMine || !Backend.Match.IsInGameServerConnect())
        {
            return;
        }

        double now = Time.unscaledTimeAsDouble;
        Vector3 velocity = Move();

        if (mWaitForSequence == 0)
        {
            mPeer.Render(now);
        }

        try
        {
            if (mMine.TryBuild(now, velocity, mPeer, out var packet))
            {
                Backend.Match.SendDataToInGameRoom(packet.Array, packet.Offset, packet.Count);
            }

            if (!mSubmitted && Backend.Match.IsSuperGamer())
            {
                if (mPendingResult == null)
                {
                    CheckFinish();
                }

                if (mPendingResult != null)
                {
                    Backend.Match.MatchEnd(mPendingResult);
                    mSubmitted = true;
                }
            }
        }
        catch (Exception error)
        {
            Debug.LogWarning("게임 데이터 전송 실패: " + error.Message);
            mMine.RequestSnapshot();
        }
    }

    private Vector3 Move()
    {
        if (chat != null && chat.IsTyping)
        {
            mMine.Animation.SetInput(0, false, false, false);
            return Vector3.zero;
        }

        Transform player = mMine.transform;
        Vector3 velocity = Vector3.zero;

        if (player.position.z < FINISH_Z)
        {
            if (Input.GetKeyDown(KeyCode.T))
            {
                mMine.Teleport(mStart);
            }
            else
            {
                Vector3 input = new Vector3(Input.GetAxisRaw("Horizontal"), 0, Input.GetAxisRaw("Vertical"));
                velocity = Vector3.ClampMagnitude(input, 1) * 4f;
                player.position += velocity * Time.unscaledDeltaTime;

                if (velocity.sqrMagnitude > 0)
                {
                    player.forward = velocity;
                }
            }
        }

        mMine.Animation.SetInput(velocity.magnitude, Input.GetKey(KeyCode.LeftShift), Input.GetKeyDown(KeyCode.Q), Input.GetKeyDown(KeyCode.Space));
        return velocity;
    }

    private void CheckFinish()
    {
        bool mine = mMine.LatestZ >= FINISH_Z;
        bool peer = mWaitForSequence == 0 && mPeer.LatestZ >= FINISH_Z;

        if (!mine && !peer)
        {
            return;
        }

        var result = new MatchGameResult
        {
            m_winners = new List<SessionId>(),
            m_losers = new List<SessionId>(),
            m_draws = new List<SessionId>()
        };

        if (mine && peer)
        {
            result.m_draws.Add(mMyId);
            result.m_draws.Add(mPeerId);
        }
        else
        {
            result.m_winners.Add(mine ? mMyId : mPeerId);
            result.m_losers.Add(mine ? mPeerId : mMyId);
        }

        mPendingResult = result;
    }

    private void Result(MatchResultEventArgs args)
    {
        if (args.ErrInfo == ErrorCode.InvalidOperation)
        {
            StopRace("경기 결과 거절: " + args.Reason);
            return;
        }

        mEnded = true;
        Debug.Log(args.ErrInfo == ErrorCode.Success ? "경기 결과 저장 완료" : "경기 결과 처리 실패: " + args.Reason);
    }

    private void LeftGame(MatchInGameSessionEventArgs args)
    {
        if (args.GameRecord.m_sessionId == mPeerId)
        {
            PeerDisconnected();
            return;
        }

        mOnline = false;

        if (!mEnded && args.Reason == "Fail To Reconnect")
        {
            mRetryJoin = true;
            return;
        }

        mEnded = true;
        DestroyPlayers();
        Debug.Log("게임방 퇴장: " + args.ErrInfo);
    }

    private void StopRace(string reason)
    {
        Debug.LogError(reason);
        mEnded = true;
        Backend.Match.LeaveMatchMakingServer();
        Backend.Match.LeaveGameServer();
    }

    private void DestroyPlayers()
    {
        if (mMine != null)
        {
            Destroy(mMine.gameObject);
            Destroy(mPeer.gameObject);
        }
    }

    private void OnDestroy()
    {
        Backend.Match.OnJoinMatchMakingServer -= JoinedLobby;
        Backend.Match.OnMatchMakingRoomCreate -= CreatedRoom;
        Backend.Match.OnMatchMakingResponse -= Matched;
        Backend.Match.OnLeaveMatchMakingServer -= LeftLobby;
        Backend.Match.OnSessionJoinInServer -= JoinedServer;
        Backend.Match.OnSessionListInServer -= Listed;
        Backend.Match.OnMatchInGameAccess -= Entered;
        Backend.Match.OnMatchInGameStart -= BeginRace;
        Backend.Match.OnSessionOffline -= Offline;
        Backend.Match.OnSessionOnline -= Online;
        Backend.Match.OnMatchRelay -= Relay;
        Backend.Match.OnMatchResult -= Result;
        Backend.Match.OnLeaveInGameServer -= LeftGame;
        Backend.Match.OnException -= Debug.LogException;
        Backend.Match.LeaveMatchMakingServer();
        Backend.Match.LeaveGameServer();
        DestroyPlayers();
    }
}
```

## 두 기기에서 확인하기

- **출발:** `OnMatchInGameStart`를 받으면 Unity Console 창에 내 캐릭터가 어느 쪽인지 표시됩니다. 세션 ID가 작은 유저를 왼쪽에 배치하므로 두 화면에서 출발 위치가 같습니다. 먼저 입장한 유저는 상대의 입장 이벤트로, 나중에 입장한 유저는 게임방 목록에서 상대를 확인합니다.
- **이동과 동작:** 방향키로 움직이다가 멈춰 보세요. 왼쪽 Shift는 방어, Q는 무기 교체, 스페이스바는 공격입니다. 세 동작은 연출만 바꾸며 경기 결과에는 영향을 주지 않습니다. T를 누르면 출발 위치로 순간이동합니다.
- **채팅:** Enter를 눌러 메시지를 입력하고 Enter를 다시 누르면 보냅니다. 두 화면의 왼쪽 아래에 `[전체]` 메시지가 표시됩니다. 입력하는 동안에는 캐릭터가 움직이지 않습니다. 자세한 내용은 [채팅 예제](/03-match/03-note/06-room-chat.md)를 참고해 주세요.
- **종료:** 위쪽 방향키를 눌러 Z 좌표가 4인 결승선을 통과합니다. 슈퍼 게이머는 자신이 전송한 위치와 마지막으로 받은 상대 위치를 비교합니다. 한 프레임에서 두 캐릭터의 도착을 함께 확인하면 무승부로 처리합니다. 상대의 위치는 네트워크를 거쳐 오므로 실제 도착 시각과 확인 시각에는 차이가 있습니다.
- **퇴장:** `MatchEnd`는 결과 전송 요청입니다. 바로 [LeaveGameServer](/sdk-docs/backend/match/ingame-server/leave-game-server/leave-server)를 호출하지 말고 `OnMatchResult`와 퇴장 이벤트까지 `Poll`을 계속 호출합니다. `OnMatchResult`로는 결과 저장 여부를 확인할 수 있으며 승자의 세션 ID가 전달되지는 않습니다.
- **결과 거절:** `InvalidOperation`은 게임이 종료됐다는 의미가 아닙니다. 예제에서는 같은 결과를 반복해서 보내지 않도록 오류를 출력하고 접속을 종료합니다. 실제 게임에서는 [거절 사유](/sdk-docs/backend/match/ingame-server/result/match-game-result)를 확인하고 올바른 세션 ID로 결과를 다시 보내 주세요.

## 재접속 후 위치 다시 맞추기

연결이 끊겨 있는 동안 상대가 보낸 메시지는 받지 못합니다. 자동 재접속 직후에는 끊기기 직전에 오가던 패킷이 내 재접속 성공 이벤트보다 먼저 또는 나중에 도착할 수 있습니다. 내가 보낸 패킷도 포함됩니다. 예제에서는 콜백이 호출된 순서 대신 **보낸 유저의 세션 ID와 패킷 순번**을 확인합니다.

### 네트워크가 끊겼다가 돌아오는 경우

1. 내 [OnSessionOffline](/sdk-docs/backend/match/ingame-server/session-offline)을 받으면 입력과 전송을 멈춥니다. [자동 재접속](/sdk-docs/backend/match/ingame-server/reconnect-game-server/architecture) 중에도 `Poll`은 계속 호출합니다.
2. 남은 유저는 상대의 [OnSessionOnline](/sdk-docs/backend/match/ingame-server/reconnect-game-server/reconnect-success)을 받으면 다음 송신 때 두 캐릭터의 전체 상태를 보냅니다. `OnSessionOffline`을 받지 않고 `OnSessionOnline`만 받아도 똑같이 처리합니다. 각자 자기 캐릭터를 움직이는 방식이므로 슈퍼 게이머를 포함한 두 유저 모두 상대의 마지막 상태를 보관합니다.
3. 내 `OnSessionJoinInServer`의 `ErrInfo.Detail`이 `NetworkOnline`이면 이미 게임방에 들어온 상태입니다. `JoinGameRoom`을 다시 호출하지 않고 내 위치를 전송합니다. 마지막으로 보낸 순번이 80이면 `mWaitForSequence`는 81입니다.
4. 상대가 보내는 전체 상태에는 상대의 순번과 상대가 받은 내 순번이 모두 들어 있습니다. 상대가 내 81번 이상을 받은 뒤 보낸 전체 상태에서 상대 캐릭터의 표시를 재개합니다. 먼저 도착한 이동 패킷은 최신 상태만 보관해 두었다가 새 스냅샷으로 교체합니다. 상대가 내 81번을 받기 전에 전체 상태를 보냈더라도 다음 정기 전송 때 다시 확인할 수 있습니다.
5. 상대가 오프라인이거나 퇴장했다면 스냅샷을 기다리지 않습니다. 두 기기의 연결이 동시에 끊겨 상대 상태를 알 수 없더라도 내 캐릭터는 이동할 수 있습니다. 내가 슈퍼 게이머이면 상대의 새 위치를 기다리는 동안에도 내 결승선 통과를 판정합니다.

자동 재접속 후 이미 시작한 경기는 `OnMatchInGameStart`를 다시 기다리지 않습니다. [슈퍼 게이머 변경 이벤트](/sdk-docs/backend/match/ingame-server/change-super-gamer)에서 이전 유저와 새 유저가 모두 자신이면 현재 역할을 다시 알려 주는 것입니다. 예제에서는 역할 변경 때 캐릭터를 다시 만들지 않고, 판정할 때마다 `IsSuperGamer()`를 확인합니다.

결과를 보낸 직후에 연결이 끊기면 요청이 서버에 도착하지 않았을 수 있습니다. 결과를 보관해 두고, 재접속에 성공한 뒤에도 아직 경기 중이고 내가 슈퍼 게이머일 때만 같은 결과를 다시 보냅니다. 이미 접수된 결과와 같으면 서버는 중복 처리하지 않습니다.

자동 재접속을 175초 동안 시도해도 실패하면 `OnLeaveInGameServer`의 `Reason`이 `Fail To Reconnect`입니다. 예제에서는 이때도 진행 중인 게임을 다시 조회해 수동으로 재접속합니다. 경기 상태가 남아 있으므로 내 위치는 유지하며, 게임이 없으면 새 경기를 신청하지 않고 종료합니다.

### 앱을 다시 실행하는 경우

상대가 게임방에 남아 있는 상태에서 앱을 다시 실행해 같은 계정으로 로그인합니다. `RoomRace`는 실행할 때마다 [진행 중인 게임을 조회](/sdk-docs/backend/match/ingame-server/reconnect-game-server/is-game-active)합니다. `200`이고 매칭 카드가 같으면 받은 주소와 포트로 [수동 재접속](/sdk-docs/backend/match/ingame-server/reconnect-game-server/reconnect)을 요청합니다. 진행 중인 게임이 없는 `404`일 때만 새 매칭을 신청합니다.

이미 시작한 게임에 수동으로 재접속하면 `OnMatchInGameStart`를 받습니다. 캐릭터는 한 번만 만들고, 출발 위치를 보내기 전에 상대의 스냅샷부터 기다립니다. 상대가 마지막으로 받았던 내 위치, 방향, 애니메이션과 순번을 복원하고 그다음 순번부터 보냅니다. 이후에는 내 입력으로 다시 움직입니다.

이 예제는 **적어도 한 기기에 경기 상태가 남아 있는 경우**를 다룹니다. 두 유저가 모두 앱을 종료해 상태가 사라지면 인게임 서버의 세션 목록만으로는 캐릭터 위치를 복원할 수 없습니다. 두 기기를 모두 다시 시작해도 경기를 이어가려면 게임에서 별도로 저장한 경기 상태가 필요합니다.
