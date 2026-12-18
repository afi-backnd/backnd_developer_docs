---
sidebar_label: "채팅 예제"
description: "대기방 채팅과 게임방 채팅을 UGUI 채팅 창 하나로 주고받습니다. 1:1 룸 게임에 채팅을 붙이고, 친구를 대기방에 초대해 매칭 전에 채팅합니다."
---

# 채팅 예제

뒤끝매치에서는 대기방과 게임방에서 채팅 메시지를 주고받을 수 있습니다. 보내는 함수와 받는 이벤트는 위치에 따라 다릅니다.

| 위치 | 보내는 함수 | 받는 이벤트 | 메시지를 받는 유저 |
| :--- | :--- | :--- | :--- |
| 대기방 | [ChatToMatchRoom](/03-match/09-server/10-chat-match-room/01-chat-to-match-room.md) | [OnMatchMakingRoomChat](/03-match/09-server/10-chat-match-room/02-chat-event.md) | 대기방의 모든 유저 |
| 게임방 | [ChatToGameRoom](/03-match/10-ingame-server/06-send-data/03-chat-to-game-room.md) | [OnMatchChat](/03-match/10-ingame-server/06-send-data/04-recieve-from-game-room.md) | 게임방의 모든 유저. 팀 메시지는 같은 팀 유저만 받습니다. |

두 곳 모두 메시지를 보낸 유저도 자신이 보낸 메시지를 받습니다. 메시지 하나는 UTF-8로 1,024바이트(한글 341자)까지 보낼 수 있습니다.

이 문서에서는 가로형 모바일 게임 화면에 맞춘 UGUI 채팅 창을 만듭니다. `RoomChat`은 지금 접속한 서버에 맞는 함수로 메시지를 보내고, 받은 메시지를 화면 왼쪽 아래 채팅 창에 표시합니다. [1:1 룸 게임 예제](/03-match/03-note/05-room-game-example.md)에 추가하면 경기 중에 상대와 채팅할 수 있고, `PartyRoom`과 함께 쓰면 친구를 대기방에 초대해 매칭 전에 채팅할 수 있습니다.

![가로형 카드 대전 게임의 경기 화면. 가운데보다 약간 위에 두 캐릭터, 아래에 카드 5장, 왼쪽에 채팅 창이 있고 채팅 창에 두 유저가 주고받은 전체 메시지가 표시됩니다.](/img/docs/guide/match/example-game/room-chat-battle.jpg)

위 화면은 가로형 카드 대전 게임에 `RoomChat`을 붙인 예시입니다. 배경, 캐릭터, 카드 이미지는 화면 구성을 보여 주기 위한 것이며 예제 코드에는 포함되지 않습니다. 채팅 메시지는 두 기기가 실제로 주고받은 내용입니다.

## 준비하기

- 세 스크립트는 모두 UGUI(`com.unity.ugui`)를 사용합니다. Unity 2022.3 프로젝트에는 기본으로 설치되어 있습니다.
- PC에서 Enter로 채팅 창을 열려면 **Project Settings > Player > Active Input Handling**을 **Input Manager (Old)** 또는 **Both**로 설정합니다. [1:1 룸 게임 예제](/03-match/03-note/05-room-game-example.md)와 같은 설정입니다.
- 모바일 기기에서는 **Project Settings > Player > Resolution and Presentation > Default Orientation**을 **Landscape Left**로 설정합니다.
- 씬에 Canvas나 EventSystem을 미리 만들지 않아도 됩니다. `RoomUi`가 실행할 때 화면 전체를 덮는 Canvas와 EventSystem을 만듭니다. 씬에 EventSystem이 이미 있으면 그것을 사용합니다.

## RoomUi.cs

`RoomChat`과 `PartyRoom`이 함께 쓰는 UI 생성 코드입니다. 둥근 모서리 이미지를 실행할 때 만들어 패널, 버튼, 입력창에 사용하므로 따로 이미지를 가져오지 않아도 됩니다. 1920×1080 화면을 기준으로 배치하고, 화면 크기가 달라지면 높이에 맞춰 크기를 조절합니다.

```csharp
using UnityEngine;
using UnityEngine.EventSystems;
using UnityEngine.UI;

public static class RoomUi
{
    public static readonly Color PANEL = new Color(0.06f, 0.09f, 0.16f, 0.84f);
    public static readonly Color EDGE = new Color(1f, 1f, 1f, 0.18f);
    public static readonly Color FIELD = new Color(1f, 1f, 1f, 0.12f);
    public static readonly Color PRIMARY = new Color(0.29f, 0.48f, 1f, 1f);
    public static readonly Color SECONDARY = new Color(1f, 1f, 1f, 0.16f);
    public static readonly Color TEXT = Color.white;
    public static readonly Color MUTED = new Color(1f, 1f, 1f, 0.68f);

    private const int SPRITE_SIZE = 64;
    private const int CORNER = 22;
    private const int FONT_SIZE = 32;
    private const float CONTROL_HEIGHT = 72;

    private static Font sFont;
    private static Sprite sRounded;

    public static RectTransform Root()
    {
        GameObject existing = GameObject.Find("RoomUI");

        if (existing != null)
        {
            return (RectTransform)existing.transform;
        }

        var root = new GameObject("RoomUI", typeof(Canvas), typeof(CanvasScaler), typeof(GraphicRaycaster));
        var canvas = root.GetComponent<Canvas>();
        canvas.renderMode = RenderMode.ScreenSpaceOverlay;
        canvas.sortingOrder = 10;
        var scaler = root.GetComponent<CanvasScaler>();
        scaler.uiScaleMode = CanvasScaler.ScaleMode.ScaleWithScreenSize;
        scaler.referenceResolution = new Vector2(1920, 1080);
        scaler.matchWidthOrHeight = 1f;

        if (Object.FindObjectOfType<EventSystem>() == null)
        {
            new GameObject("EventSystem", typeof(EventSystem), typeof(StandaloneInputModule));
        }

        return (RectTransform)root.transform;
    }

    public static RectTransform AddPanel(Transform parent, string name, Vector2 anchor, Vector2 position, Vector2 size)
    {
        Image edge = AddBox(parent, name, EDGE);
        RectTransform panel = edge.rectTransform;
        panel.anchorMin = anchor;
        panel.anchorMax = anchor;
        panel.pivot = anchor;
        panel.anchoredPosition = position;
        panel.sizeDelta = size;

        Image fill = AddBox(panel, "Fill", PANEL);
        Stretch(fill.rectTransform, 3, 3);
        fill.raycastTarget = false;
        fill.gameObject.AddComponent<LayoutElement>().ignoreLayout = true;

        var layout = panel.gameObject.AddComponent<VerticalLayoutGroup>();
        layout.padding = new RectOffset(26, 26, 24, 24);
        layout.spacing = 14;
        layout.childControlWidth = true;
        layout.childControlHeight = true;
        layout.childForceExpandWidth = true;
        layout.childForceExpandHeight = false;
        return panel;
    }

    public static RectTransform AddRow(Transform parent)
    {
        RectTransform row = Create("Row", parent);
        var layout = row.gameObject.AddComponent<HorizontalLayoutGroup>();
        layout.spacing = 12;
        layout.childControlWidth = true;
        layout.childControlHeight = true;
        layout.childForceExpandWidth = false;
        layout.childForceExpandHeight = false;
        row.gameObject.AddComponent<LayoutElement>().preferredHeight = CONTROL_HEIGHT;
        return row;
    }

    public static Text AddLabel(Transform parent, string text, int size, Color color, TextAnchor alignment)
    {
        var label = Create("Text", parent).gameObject.AddComponent<Text>();
        label.font = Font();
        label.fontSize = size;
        label.color = color;
        label.alignment = alignment;
        label.supportRichText = false;
        label.raycastTarget = false;
        label.text = text;
        return label;
    }

    public static Button AddButton(Transform parent, string text, Color color, float width)
    {
        Image image = AddBox(parent, text, color);
        var button = image.gameObject.AddComponent<Button>();
        button.targetGraphic = image;
        button.navigation = new Navigation { mode = Navigation.Mode.None };

        Text label = AddLabel(image.transform, text, FONT_SIZE, TEXT, TextAnchor.MiddleCenter);
        label.fontStyle = FontStyle.Bold;
        Stretch(label.rectTransform, 0, 0);
        SetSize(image.gameObject, width);
        return button;
    }

    public static InputField AddField(Transform parent, string placeholder)
    {
        Image image = AddBox(parent, "Input", FIELD);
        Text text = AddLabel(image.transform, string.Empty, FONT_SIZE, TEXT, TextAnchor.MiddleLeft);
        Stretch(text.rectTransform, 24, 0);
        Text hint = AddLabel(image.transform, placeholder, FONT_SIZE, MUTED, TextAnchor.MiddleLeft);
        Stretch(hint.rectTransform, 24, 0);

        var field = image.gameObject.AddComponent<InputField>();
        field.textComponent = text;
        field.placeholder = hint;
        field.targetGraphic = image;
        field.lineType = InputField.LineType.SingleLine;
        field.navigation = new Navigation { mode = Navigation.Mode.None };
        SetSize(image.gameObject, 0);
        return field;
    }

    public static Toggle AddChip(Transform parent, string text, float width)
    {
        Image background = AddBox(parent, text, SECONDARY);
        Image on = AddBox(background.transform, "On", PRIMARY);
        Stretch(on.rectTransform, 0, 0);
        Text label = AddLabel(background.transform, text, FONT_SIZE, TEXT, TextAnchor.MiddleCenter);
        label.fontStyle = FontStyle.Bold;
        Stretch(label.rectTransform, 0, 0);

        var toggle = background.gameObject.AddComponent<Toggle>();
        toggle.targetGraphic = background;
        toggle.graphic = on;
        toggle.isOn = false;
        toggle.navigation = new Navigation { mode = Navigation.Mode.None };
        SetSize(background.gameObject, width);
        return toggle;
    }

    public static RectTransform AddLog(Transform parent, out ScrollRect scroll)
    {
        RectTransform area = Create("Messages", parent);
        area.gameObject.AddComponent<LayoutElement>().flexibleHeight = 1;
        area.gameObject.AddComponent<Image>().color = Color.clear;
        scroll = area.gameObject.AddComponent<ScrollRect>();

        RectTransform viewport = Create("Viewport", area);
        Stretch(viewport, 0, 0);
        viewport.gameObject.AddComponent<RectMask2D>();

        RectTransform content = Create("Content", viewport);
        content.anchorMin = Vector2.zero;
        content.anchorMax = new Vector2(1, 0);
        content.pivot = new Vector2(0.5f, 0);
        content.sizeDelta = Vector2.zero;
        var layout = content.gameObject.AddComponent<VerticalLayoutGroup>();
        layout.spacing = 6;
        layout.childAlignment = TextAnchor.LowerLeft;
        layout.childControlWidth = true;
        layout.childControlHeight = true;
        layout.childForceExpandWidth = true;
        layout.childForceExpandHeight = false;
        content.gameObject.AddComponent<ContentSizeFitter>().verticalFit = ContentSizeFitter.FitMode.PreferredSize;

        scroll.viewport = viewport;
        scroll.content = content;
        scroll.horizontal = false;
        scroll.movementType = ScrollRect.MovementType.Clamped;
        scroll.scrollSensitivity = 30;
        return content;
    }

    public static Image AddBox(Transform parent, string name, Color color)
    {
        var image = Create(name, parent).gameObject.AddComponent<Image>();
        image.sprite = Rounded();
        image.type = Image.Type.Sliced;
        image.color = color;
        return image;
    }

    public static RectTransform Create(string name, Transform parent)
    {
        var item = new GameObject(name, typeof(RectTransform));
        item.transform.SetParent(parent, false);
        return (RectTransform)item.transform;
    }

    public static void Stretch(RectTransform rect, float horizontal, float vertical)
    {
        rect.anchorMin = Vector2.zero;
        rect.anchorMax = Vector2.one;
        rect.offsetMin = new Vector2(horizontal, vertical);
        rect.offsetMax = new Vector2(-horizontal, -vertical);
    }

    private static void SetSize(GameObject target, float width)
    {
        var element = target.AddComponent<LayoutElement>();
        element.minHeight = CONTROL_HEIGHT;
        element.preferredHeight = CONTROL_HEIGHT;

        if (width > 0)
        {
            element.minWidth = width;
            element.preferredWidth = width;
        }
        else
        {
            element.flexibleWidth = 1;
        }
    }

    private static Font Font()
    {
        if (sFont == null)
        {
            sFont = Resources.GetBuiltinResource<Font>("LegacyRuntime.ttf");
        }

        return sFont;
    }

    private static Sprite Rounded()
    {
        if (sRounded != null)
        {
            return sRounded;
        }

        var texture = new Texture2D(SPRITE_SIZE, SPRITE_SIZE, TextureFormat.RGBA32, false);
        texture.wrapMode = TextureWrapMode.Clamp;
        var pixels = new Color32[SPRITE_SIZE * SPRITE_SIZE];

        for (int y = 0; y < SPRITE_SIZE; y++)
        {
            for (int x = 0; x < SPRITE_SIZE; x++)
            {
                float dx = Mathf.Max(CORNER - x - 0.5f, x + 0.5f - (SPRITE_SIZE - CORNER), 0f);
                float dy = Mathf.Max(CORNER - y - 0.5f, y + 0.5f - (SPRITE_SIZE - CORNER), 0f);
                float alpha = Mathf.Clamp01(CORNER - Mathf.Sqrt(dx * dx + dy * dy) + 0.5f);
                pixels[y * SPRITE_SIZE + x] = new Color32(255, 255, 255, (byte)(alpha * 255));
            }
        }

        texture.SetPixels32(pixels);
        texture.Apply(false, true);
        sRounded = Sprite.Create(texture, new Rect(0, 0, SPRITE_SIZE, SPRITE_SIZE), new Vector2(0.5f, 0.5f), 100, 0, SpriteMeshType.FullRect, new Vector4(CORNER, CORNER, CORNER, CORNER));
        return sRounded;
    }
}
```

글꼴은 Unity 기본 글꼴(`LegacyRuntime.ttf`)을 사용합니다. 한글은 기기에 설치된 글꼴로 표시됩니다. TextMeshPro로 바꿀 때는 한글이 들어 있는 글꼴 에셋을 따로 만들어야 합니다.

## RoomChat.cs

```csharp
using System;
using System.Collections.Generic;
using System.Text;
using BackEnd;
using BackEnd.Tcp;
using UnityEngine;
using UnityEngine.UI;

public sealed class RoomChat : MonoBehaviour
{
    private const int MAX_MESSAGE_BYTES = 1024;
    private const int MAX_LINES = 50;
    private const int LINE_FONT_SIZE = 32;

    private static readonly Color ROOM_COLOR = new Color(0.56f, 0.89f, 0.69f);
    private static readonly Color ALL_COLOR = Color.white;
    private static readonly Color TEAM_COLOR = new Color(1f, 0.79f, 0.42f);
    private static readonly Color NOTICE_COLOR = new Color(1f, 0.62f, 0.5f);

    private readonly List<string> mLines = new List<string>();
    private RectTransform mPanel;
    private RectTransform mContent;
    private ScrollRect mScroll;
    private InputField mInput;
    private Toggle mTeam;
    private int mSubmitFrame = -1;

    public bool IsTyping => mInput != null && mInput.isFocused;

    public IReadOnlyList<string> Lines => mLines;

    private void Awake()
    {
        mPanel = RoomUi.AddPanel(RoomUi.Root(), "RoomChat", Vector2.zero, new Vector2(24, 24), new Vector2(780, 440));
        mContent = RoomUi.AddLog(mPanel, out mScroll);
        RectTransform row = RoomUi.AddRow(mPanel);
        mTeam = RoomUi.AddChip(row, "팀", 80);
        mInput = RoomUi.AddField(row, "메시지 입력");
        Button send = RoomUi.AddButton(row, "전송", RoomUi.PRIMARY, 110);
        mInput.onSubmit.AddListener(Submit);
        send.onClick.AddListener(() => Submit(mInput.text));
        mTeam.gameObject.SetActive(false);
    }

    private void OnEnable()
    {
        Backend.Match.OnMatchMakingRoomChat += ReceiveRoomChat;
        Backend.Match.OnMatchChat += ReceiveGameChat;
    }

    private void OnDisable()
    {
        Backend.Match.OnMatchMakingRoomChat -= ReceiveRoomChat;
        Backend.Match.OnMatchChat -= ReceiveGameChat;
    }

    private void OnDestroy()
    {
        if (mPanel != null)
        {
            Destroy(mPanel.gameObject);
        }
    }

    public void Place(Vector2 anchor, Vector2 position, Vector2 size)
    {
        mPanel.anchorMin = anchor;
        mPanel.anchorMax = anchor;
        mPanel.pivot = anchor;
        mPanel.anchoredPosition = position;
        mPanel.sizeDelta = size;
    }

    public bool Send(string message, bool teamOnly)
    {
        if (string.IsNullOrWhiteSpace(message))
        {
            return false;
        }

        string text = message.Trim();

        if (Encoding.UTF8.GetByteCount(text) > MAX_MESSAGE_BYTES)
        {
            AddNotice("메시지가 너무 깁니다. UTF-8로 1,024바이트(한글 341자)까지 보낼 수 있습니다.");
            return false;
        }

        try
        {
            if (Backend.Match.IsInGameServerConnect())
            {
                Backend.Match.ChatToGameRoom(teamOnly ? MatchChatModeType.Team : MatchChatModeType.All, text);
                return true;
            }

            if (Backend.Match.IsMatchServerConnect())
            {
                Backend.Match.ChatToMatchRoom(text);
                return true;
            }
        }
        catch (Exception error)
        {
            AddNotice("보내지 못했습니다: " + error.Message);
            return false;
        }

        AddNotice("서버에 연결되어 있지 않아 보내지 못했습니다.");
        return false;
    }

    private void Update()
    {
        bool inGame = Backend.Match.IsInGameServerConnect();

        if (mTeam.gameObject.activeSelf != inGame)
        {
            mTeam.gameObject.SetActive(inGame);
        }

        bool enter = Input.GetKeyDown(KeyCode.Return) || Input.GetKeyDown(KeyCode.KeypadEnter);

        if (enter && !mInput.isFocused && mSubmitFrame != Time.frameCount)
        {
            mInput.Select();
            mInput.ActivateInputField();
        }
    }

    private void Submit(string text)
    {
        mSubmitFrame = Time.frameCount;

        if (string.IsNullOrWhiteSpace(text) || Send(text, mTeam.isOn && mTeam.gameObject.activeSelf))
        {
            mInput.text = string.Empty;
        }
    }

    private void ReceiveRoomChat(MatchChatEventArgs args)
    {
        if (args.ErrInfo != ErrorCode.Success)
        {
            AddNotice("대기방에 들어간 뒤에 보낼 수 있습니다.");
            return;
        }

        AddLine("[대기방] " + SenderName(args.From) + " : " + args.Message, ROOM_COLOR);
    }

    private void ReceiveGameChat(MatchChatEventArgs args)
    {
        if (args.ErrInfo != ErrorCode.Success)
        {
            AddNotice("게임방에 입장한 뒤에 보낼 수 있습니다.");
            return;
        }

        bool team = args.ChatModeType == MatchChatModeType.Team;
        AddLine((team ? "[팀] " : "[전체] ") + SenderName(args.From) + " : " + args.Message, team ? TEAM_COLOR : ALL_COLOR);
    }

    private static string SenderName(SessionInfo from)
    {
        return from.IsRemote ? from.NickName : "나";
    }

    private void AddNotice(string notice)
    {
        AddLine("[안내] " + notice, NOTICE_COLOR);
    }

    private void AddLine(string line, Color color)
    {
        mLines.Add(line);
        Text label;

        if (mLines.Count > MAX_LINES)
        {
            mLines.RemoveAt(0);
            label = mContent.GetChild(0).GetComponent<Text>();
            label.transform.SetAsLastSibling();
        }
        else
        {
            label = RoomUi.AddLabel(mContent, string.Empty, LINE_FONT_SIZE, color, TextAnchor.UpperLeft);
        }

        label.text = line;
        label.color = color;
        Canvas.ForceUpdateCanvases();
        mScroll.verticalNormalizedPosition = 0;
    }
}
```

## RoomChat 사용 방법

- **보내기:** 입력창을 누르거나 PC에서 Enter를 누르면 입력창이 열립니다. Enter, **전송** 버튼, 모바일 키보드의 완료 버튼으로 보냅니다. PC에서 Esc를 누르면 보내지 않고 닫습니다.
- **보내는 함수:** 인게임 서버에 연결되어 있으면 `ChatToGameRoom`, 매칭 서버에만 연결되어 있으면 `ChatToMatchRoom`으로 보냅니다. 두 서버 모두 연결되어 있지 않으면 보내지 않고 안내 문구를 표시합니다.
- **팀 메시지:** 게임방에서는 입력창 왼쪽에 **팀** 버튼이 표시됩니다. 버튼을 켜고 보내면 같은 팀 유저만 받습니다. 1:1 경기에서는 팀이 한 명이므로 팀 메시지는 나만 받습니다.
- **표시:** 보낸 메시지를 화면에 바로 쓰지 않고, 서버를 거쳐 돌아온 메시지만 표시합니다. 그래서 전달되지 않은 메시지는 화면에 남지 않습니다. 내가 보낸 메시지는 `args.From.IsRemote`가 `false`이므로 닉네임 대신 "나"로 표시합니다. 대기방 메시지는 초록색, 팀 메시지는 노란색, 안내 문구는 붉은색입니다.
- **메시지 내용:** 각 줄의 서식 태그(rich text)를 꺼 두었으므로, 다른 유저가 `<color>` 같은 태그를 보내도 글자 그대로 표시됩니다.
- **길이 제한:** 1,024바이트를 넘는 메시지는 서버로 보내지 않고 안내 문구를 표시합니다. 입력한 내용은 지우지 않으므로 줄여서 다시 보낼 수 있습니다.
- **연결이 끊긴 동안:** 자동 재접속 중에는 보내지 않고 안내 문구를 표시합니다. 연결이 끊겨 있던 동안 다른 유저가 보낸 메시지는 재접속한 뒤에도 받을 수 없습니다. 자세한 내용은 [재접속할 때의 메시지 처리](/03-match/10-ingame-server/09-reconnect-game-server/01-architecture.md#재접속할-때의-메시지-처리)를 참고해 주세요.
- **이벤트 처리:** `RoomChat`은 [메시지 송수신 함수](/03-match/08-pingpong.md)를 호출하지 않습니다. 같은 씬의 `RoomRace`나 `PartyRoom`이 `Update`에서 `Backend.Match.Poll()`을 호출합니다.

## 채팅 창 위치 바꾸기

채팅 창은 처음에 화면 왼쪽 아래에 열립니다. 화면마다 위치를 바꾸려면 `Place`에 기준점, 기준점에서 떨어진 거리, 크기를 넣습니다. 값은 1920×1080 화면 기준입니다. 아래는 이 문서의 예시 화면에서 쓴 값입니다.

```csharp
// 대기 화면: 아래쪽 가운데
chat.Place(new Vector2(0.5f, 0), new Vector2(0, 24), new Vector2(1240, 300));

// 경기 화면: 왼쪽
chat.Place(new Vector2(0, 0), new Vector2(24, 24), new Vector2(486, 336));
```

아래는 1:1 매칭이 성사되어 두 유저가 게임방에 들어온 뒤, 경기 화면으로 넘어가기 전의 대기 화면입니다. 1:1 매칭에서는 두 유저가 각자의 대기방에서 매칭을 신청하므로, 상대와는 게임방에 들어온 뒤부터 채팅할 수 있습니다. 그래서 이 화면의 메시지는 `ChatToGameRoom`으로 보낸 `[전체]` 메시지입니다.

![매치 준비 중 화면. 위쪽에 매치 준비 중 문구, 가운데에 남자 캐릭터와 여자 캐릭터가 VS로 마주 보고, 아래쪽 채팅 창에 두 유저가 주고받은 전체 메시지가 표시됩니다.](/img/docs/guide/match/example-game/room-chat-lobby.jpg)

`RoomUi`의 Canvas는 Sort Order가 10이라, 씬에 만든 배경이나 다른 UI보다 앞에 그려집니다.

채팅 창을 직접 디자인한 UI로 바꿀 때는 입력창에서 `Send`를 호출하고, 받은 메시지는 `Lines`에서 읽어 표시합니다.

## 1:1 룸 게임에 채팅 붙이기

[1:1 룸 게임 예제](/03-match/03-note/05-room-game-example.md)의 `RoomRace`는 방향키와 WASD로 캐릭터를 움직이고, 스페이스바와 Q, T에도 동작을 연결합니다. 채팅을 입력하는 동안 이 키가 캐릭터를 움직이지 않도록 `RoomRace`는 `RoomChat.IsTyping`을 확인합니다.

1. `Assets` 폴더에 위의 `RoomUi.cs`와 `RoomChat.cs`를 저장합니다.
2. `RoomRace`를 추가한 게임 오브젝트에 `RoomChat`도 추가합니다.
3. `RoomRace` 인스펙터의 **Chat**에 같은 오브젝트의 `RoomChat`을 지정합니다.

`RoomRace.Move`는 맨 앞에서 아래와 같이 입력을 막습니다. **Chat**을 비워 두면 채팅 없이 동작합니다.

```csharp
if (chat != null && chat.IsTyping)
{
    mMine.Animation.SetInput(0, false, false, false);
    return Vector3.zero;
}
```

`RoomRace`는 매칭이 성사되면 매칭 서버에서 나간 뒤 인게임 서버에 접속하므로, 경기 전에는 대기방 채팅, 경기 중에는 게임방 채팅으로 보냅니다. 1:1 매칭에서는 대기방에 나 혼자 있으므로 대기방 채팅은 나만 받습니다.

## 대기방에서 친구와 채팅하기

친구와 함께 매칭을 신청하려면 친구를 내 대기방에 초대합니다. 대기방에 모이면 매칭을 신청하기 전에 채팅으로 이야기를 나눌 수 있습니다. 아래 `PartyRoom`은 매칭 서버에 접속하고, 대기방을 만들어 친구를 초대하거나 친구의 초대를 수락합니다. 초대를 받으면 화면 가운데에 수락과 거절 버튼이 있는 창이 열립니다.

```csharp
using System.Collections.Generic;
using BackEnd;
using BackEnd.Tcp;
using UnityEngine;
using UnityEngine.UI;

public sealed class PartyRoom : MonoBehaviour
{
    private readonly List<string> mMembers = new List<string>();
    private MatchMakingInvitedRoomEventArgs mInvitation;
    private string mStatus = "매칭 서버에 접속하는 중입니다.";
    private RectTransform mPanel;
    private Text mStatusText;
    private Text mMemberText;
    private InputField mFriend;
    private GameObject mInviteRow;
    private GameObject mCreate;
    private GameObject mLeave;
    private GameObject mPopup;
    private Text mPopupText;

    public bool IsConnected { get; private set; }

    public bool IsInRoom { get; private set; }

    public bool HasInvitation => mInvitation != null;

    public IReadOnlyList<string> Members => mMembers;

    private void Awake()
    {
        RectTransform root = RoomUi.Root();
        mPanel = RoomUi.AddPanel(root, "PartyRoom", new Vector2(0, 1), new Vector2(24, -24), new Vector2(660, 0));
        mPanel.gameObject.AddComponent<ContentSizeFitter>().verticalFit = ContentSizeFitter.FitMode.PreferredSize;
        Text title = RoomUi.AddLabel(mPanel, "대기방", 40, RoomUi.TEXT, TextAnchor.MiddleLeft);
        title.fontStyle = FontStyle.Bold;
        mStatusText = RoomUi.AddLabel(mPanel, mStatus, 28, RoomUi.MUTED, TextAnchor.MiddleLeft);
        mMemberText = RoomUi.AddLabel(mPanel, string.Empty, 30, RoomUi.TEXT, TextAnchor.UpperLeft);

        RectTransform inviteRow = RoomUi.AddRow(mPanel);
        mFriend = RoomUi.AddField(inviteRow, "친구 닉네임");
        RoomUi.AddButton(inviteRow, "초대", RoomUi.PRIMARY, 140).onClick.AddListener(InviteFriend);
        mInviteRow = inviteRow.gameObject;

        Button create = RoomUi.AddButton(mPanel, "대기방 만들기", RoomUi.PRIMARY, 0);
        create.onClick.AddListener(CreateRoom);
        mCreate = create.gameObject;
        Button leave = RoomUi.AddButton(mPanel, "대기방 나가기", RoomUi.SECONDARY, 0);
        leave.onClick.AddListener(LeaveRoom);
        mLeave = leave.gameObject;

        RectTransform popup = RoomUi.AddPanel(root, "Invitation", new Vector2(0.5f, 0.5f), Vector2.zero, new Vector2(680, 300));
        mPopupText = RoomUi.AddLabel(popup, string.Empty, 32, RoomUi.TEXT, TextAnchor.MiddleCenter);
        mPopupText.gameObject.AddComponent<LayoutElement>().flexibleHeight = 1;
        RectTransform answerRow = RoomUi.AddRow(popup);
        RoomUi.AddButton(answerRow, "수락", RoomUi.PRIMARY, 0).onClick.AddListener(AcceptInvitation);
        RoomUi.AddButton(answerRow, "거절", RoomUi.SECONDARY, 0).onClick.AddListener(DeclineInvitation);
        mPopup = popup.gameObject;
        Refresh();
    }

    private void Start()
    {
        Backend.Match.OnJoinMatchMakingServer += JoinedServer;
        Backend.Match.OnLeaveMatchMakingServer += LeftServer;
        Backend.Match.OnMatchMakingRoomCreate += CreatedRoom;
        Backend.Match.OnMatchMakingRoomInvite += SentInvitation;
        Backend.Match.OnMatchMakingRoomSomeoneInvited += ReceivedInvitation;
        Backend.Match.OnMatchMakingRoomInviteResponse += AnsweredInvitation;
        Backend.Match.OnMatchMakingRoomUserList += ListedMembers;
        Backend.Match.OnMatchMakingRoomJoin += MemberJoined;
        Backend.Match.OnMatchMakingRoomLeave += MemberLeft;
        Backend.Match.OnMatchMakingRoomDestory += RoomDestroyed;
        Backend.Match.OnException += Debug.LogException;

        if (!Backend.Match.JoinMatchMakingServer(out ErrorInfo error))
        {
            mStatus = "매칭 서버 접속 요청 실패: " + error;
            Refresh();
        }
    }

    public void CreateRoom()
    {
        Backend.Match.CreateMatchRoom();
    }

    public void Invite(string nickname)
    {
        Backend.Match.InviteUser(nickname);
    }

    public void AcceptInvitation()
    {
        Backend.Match.AcceptInvitation(mInvitation.RoomId, mInvitation.RoomToken);
        mInvitation = null;
        Refresh();
    }

    public void DeclineInvitation()
    {
        Backend.Match.DeclineInvitation(mInvitation.RoomId, mInvitation.RoomToken);
        mInvitation = null;
        Refresh();
    }

    public void LeaveRoom()
    {
        Backend.Match.LeaveMatchRoom();
    }

    private void InviteFriend()
    {
        string nickname = mFriend.text.Trim();

        if (nickname.Length > 0)
        {
            Invite(nickname);
        }
    }

    private void JoinedServer(JoinChannelEventArgs args)
    {
        IsConnected = args.ErrInfo.Category == ErrorCode.Success;
        mStatus = IsConnected ? "대기방을 만들거나 친구의 초대를 기다립니다." : "매칭 서버 접속 실패: " + args.ErrInfo;
        Refresh();
    }

    private void LeftServer(LeaveChannelEventArgs args)
    {
        IsConnected = false;
        IsInRoom = false;
        mMembers.Clear();
        mInvitation = null;
        mStatus = "매칭 서버 접속이 끊겼습니다: " + args.ErrInfo;
        Refresh();
    }

    private void CreatedRoom(MatchMakingInteractionEventArgs args)
    {
        if (args.ErrInfo != ErrorCode.Success)
        {
            mStatus = "대기방 생성 실패: " + args.Reason;
            Refresh();
            return;
        }

        IsInRoom = true;
        mMembers.Clear();
        mMembers.Add(Backend.UserNickName);
        mStatus = "친구의 닉네임을 입력해 초대합니다.";
        Refresh();
    }

    private void SentInvitation(MatchMakingInteractionEventArgs args)
    {
        mStatus = args.ErrInfo == ErrorCode.Success ? "초대를 보냈습니다." : "초대 실패: " + args.Reason;
        Refresh();
    }

    private void ReceivedInvitation(MatchMakingInvitedRoomEventArgs args)
    {
        if (args.ErrInfo != ErrorCode.Success)
        {
            return;
        }

        mInvitation = args;
        Refresh();
    }

    private void AnsweredInvitation(MatchMakingInteractionEventArgs args)
    {
        if (args.ErrInfo != ErrorCode.Success)
        {
            mStatus = "초대 응답 실패: " + args.Reason;
            Refresh();
        }
    }

    private void ListedMembers(MatchMakingGamerInfoListInRoomEventArgs args)
    {
        if (args.ErrInfo != ErrorCode.Success)
        {
            return;
        }

        IsInRoom = true;
        mMembers.Clear();

        foreach (MatchMakingUserInfo user in args.UserInfos)
        {
            mMembers.Add(user.m_nickName);
        }

        mStatus = "대기방에 입장했습니다.";
        Refresh();
    }

    private void MemberJoined(MatchMakingGamerInfoInRoomEventArgs args)
    {
        if (args.ErrInfo != ErrorCode.Success || mMembers.Contains(args.UserInfo.m_nickName))
        {
            return;
        }

        mMembers.Add(args.UserInfo.m_nickName);
        mStatus = args.UserInfo.m_nickName + "님이 입장했습니다.";
        Refresh();
    }

    private void MemberLeft(MatchMakingGamerInfoInRoomEventArgs args)
    {
        if (args.UserInfo == null)
        {
            return;
        }

        if (args.UserInfo.m_nickName == Backend.UserNickName)
        {
            IsInRoom = false;
            mMembers.Clear();
            mStatus = args.ErrInfo == ErrorCode.Match_Making_KickedByOwner ? "대기방에서 강퇴되었습니다." : "대기방에서 나왔습니다.";
        }
        else
        {
            mMembers.Remove(args.UserInfo.m_nickName);
            mStatus = args.UserInfo.m_nickName + "님이 나갔습니다.";
        }

        Refresh();
    }

    private void RoomDestroyed(MatchMakingInteractionEventArgs args)
    {
        IsInRoom = false;
        mMembers.Clear();
        mStatus = "방장이 나가 대기방이 삭제되었습니다.";
        Refresh();
    }

    private void Refresh()
    {
        mStatusText.text = mStatus;
        mMemberText.text = "대기방 인원 " + mMembers.Count + "명 : " + string.Join(", ", mMembers);
        mMemberText.gameObject.SetActive(IsInRoom);
        mInviteRow.SetActive(IsInRoom);
        mCreate.SetActive(IsConnected && !IsInRoom);
        mLeave.SetActive(IsInRoom);
        mPopup.SetActive(IsConnected && HasInvitation);

        if (HasInvitation)
        {
            mPopupText.text = mInvitation.InviteUserInfo.m_nickName + "님이\n대기방에 초대했습니다.";
        }
    }

    private void Update()
    {
        Backend.Match.Poll();
    }

    private void OnDestroy()
    {
        Backend.Match.OnJoinMatchMakingServer -= JoinedServer;
        Backend.Match.OnLeaveMatchMakingServer -= LeftServer;
        Backend.Match.OnMatchMakingRoomCreate -= CreatedRoom;
        Backend.Match.OnMatchMakingRoomInvite -= SentInvitation;
        Backend.Match.OnMatchMakingRoomSomeoneInvited -= ReceivedInvitation;
        Backend.Match.OnMatchMakingRoomInviteResponse -= AnsweredInvitation;
        Backend.Match.OnMatchMakingRoomUserList -= ListedMembers;
        Backend.Match.OnMatchMakingRoomJoin -= MemberJoined;
        Backend.Match.OnMatchMakingRoomLeave -= MemberLeft;
        Backend.Match.OnMatchMakingRoomDestory -= RoomDestroyed;
        Backend.Match.OnException -= Debug.LogException;
        Backend.Match.LeaveMatchMakingServer();

        if (mPanel != null)
        {
            Destroy(mPanel.gameObject);
            Destroy(mPopup);
        }
    }
}
```

1. `Assets` 폴더에 `RoomUi.cs`, `RoomChat.cs`, `PartyRoom.cs`를 저장합니다.
2. 로그인한 뒤 진입하는 새 씬에 빈 게임 오브젝트를 만들고 `PartyRoom`과 `RoomChat`을 추가합니다. `PartyRoom`도 매칭 서버에 접속하므로 `RoomRace`와 같은 씬에 두지 않습니다.
3. 두 기기에서 닉네임이 있는 서로 다른 계정으로 로그인해 씬을 실행합니다.
4. 한쪽에서 **대기방 만들기**를 누르고, 입력창에 친구의 닉네임을 넣어 **초대**를 누릅니다.
5. 다른 쪽 화면 가운데에 초대 창이 열리면 **수락**을 누릅니다. 두 화면의 대기방 인원에 두 닉네임이 표시됩니다.
6. 채팅 창에 메시지를 입력해 보냅니다. 두 화면에 초록색 `[대기방]` 메시지가 표시됩니다.

방장이 **대기방 나가기**를 누르면 대기방이 삭제되고, 남아 있던 친구의 화면에도 대기방이 삭제되었다고 표시됩니다. 대기방에 모인 친구와 함께 매칭을 신청할 때는 팀전 매칭 카드를 사용합니다. 신청 조건은 [매칭 서버 구조의 유저 초대하기](/03-match/09-server/01-architecture.md#유저-초대하기)를 참고해 주세요.

## 두 기기에서 확인하기

| 확인할 것 | 화면에 표시되는 내용 |
| :--- | :--- |
| 대기방에 들어가기 전에 보내기 | `[안내] 대기방에 들어간 뒤에 보낼 수 있습니다.` |
| 대기방에서 보내기 | 보낸 쪽은 `[대기방] 나 : 메시지`, 받은 쪽은 `[대기방] 보낸 유저의 닉네임 : 메시지` |
| 경기 중 전체 메시지 | 두 화면 모두 `[전체]`로 시작하는 메시지 |
| 경기 중 팀 메시지(1:1) | 보낸 쪽에만 `[팀] 나 : 메시지` |
| 한글 342자 이상 보내기 | `[안내] 메시지가 너무 깁니다. ...`, 입력한 내용은 그대로 남습니다. |
| 서버에 연결되어 있지 않을 때 보내기 | `[안내] 서버에 연결되어 있지 않아 보내지 못했습니다.` |
