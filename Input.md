InputSystemを利用したスクリプトがまとめられています

## ローカルマルチの実装方法

必要なクラス
- `IInputHandlerOwner<T>` プレイヤークラスから入力ハンドラを取得するためのインターフェース
- `LocalMultiplayManager<T>` コントローラー接続・プレイヤー参加管理
- `MultiPlayInputHandlerBase` 各プレイヤー専用の入力処理

手順
1. `MultiPlayInputHandlerBase`を継承し、入力ハンドラを作る
2. 入力ハンドラで`SetUpAction()`と`ReleaseAction()`をoverrideし、入力を取りたいInputActionの作成とイベント解除を実装する
3. プレイヤークラスで`IInputHandlerOwner<T>`を実装。また、入力ハンドラの生成もこのクラスで行う
4. ゲームの管理クラスで`LocalMultiplayManager<T>`を生成し、初期化と入力デバイスの登録を行う

例
```csharp
public class InputHandler : MultiPlayInputHandlerBase
{
    public event Action<Vector2> OnMove;

    protected override void SetUpAction()
    {
        //Actionの追加
        var moveAction = _map.AddAction("Move",InputActionType.Value,);

        //各ActionにBindingを追加する
        moveAction.AddBinding("<Gamepad>/leftStick", groups: "Gamepad");
        moveAction.AddCompositeBinding("Dpad")
            .With("Up", "<Keyboard>/w", groups: "Keyboard")
            .With("Down", "<Keyboard>/s", groups: "Keyboard")
            .With("Left", "<Keyboard>/a", groups: "Keyboard")
            .With("Right", "<Keyboard>/d", groups: "Keyboard");
        
        //イベントの登録
        moveAction.performed += context => OnMove?.Invoke(context.ReadValue<Vector2>());
        moveAction.canceled += context => OnMove?.Invoke(new Vector2(0, 0));
    }

    protected override void ReleaseAction()
    {
       OnMove = null;
    }
}
```

```csharp
public class Player : MonoBehaviour, IInputHandlerOwner<PlayerInputHandler>
{
    private PlayerInputHandler _handler = null;

    private void Awake()
    {
        _inputHandler = new();

        _inputHandler.OnMove += HandleMove;
    }

    public PlayerInputHandler GetInputHandler()
    {
        return _handler;
    }

    private void HandleMove(Vector2 moveDirection)
    {
        ...
    }
}
```

```csharp
using SchwesteriumLibrary.Input;
using UnityEngine;

public class GameManager : MonoBehaviour
{
    LocalMultiplayManager<PlayerInputHandler> _manager = null;


    [SerializeField]
    GameObject[] _playerObjects = new GameObject[2];


    void Start()
    {
        _manager = new LocalMultiplayManager<PlayerInputHandler>(
            2,                //最大人数
            _playerObjects ,  //プレイヤーPrefab
            false,            //キーボード許可
            true              //接続済みデバイスのInit時登録
        );

        _manager .Init();
    }


    void OnDestroy()
    {
        _manager .Dispose();
    }
}
```

## ControlPathのユーティリティクラス

InputActionを作成するために、毎回コントロールパスを手打ちするのは面倒なため、これらをまとめたクラスが`SchwesteriumLibrary/Input/ControlPath`に格納されています。
```csharp
//<Keyboard>/wとか<Gamepad>/buttonSouthとか書きたくない！！！
//パスなんて覚えてないし～
moveAction.AddCompositeBinding("Dpad")
    .With("Up", "<Keyboard>/w", groups: "Keyboard")
    .With("Down", "<Keyboard>/s", groups: "Keyboard")
    .With("Left", "<Keyboard>/a", groups: "Keyboard")
    .With("Right", "<Keyboard>/d", groups: "Keyboard");
```

このユーティリティクラスを使うことで、上記のコードが下記のように書けます。
```csharp
//インテリセンスに出るから指定が楽 :)
moveAction.AddCompositeBinding("Dpad")
    .With("Up", KeyboadPaths.W, groups: "Keyboard")
    .With("Down", KeyboadPaths.S, groups: "Keyboard")
    .With("Left", KeyboadPaths.A, groups: "Keyboard")
    .With("Right", KeyboadPaths.D, groups: "Keyboard");
```

## PlayerInputHandlerBaseの利用方法

ローカルマルチの実装方法に記載されている、例 InputHandlerクラスと同様で、`PlayerInputHandlerBase`を継承し、InputActionの作成とイベント解除を実装します。
それをプレイヤークラスで生成してください。