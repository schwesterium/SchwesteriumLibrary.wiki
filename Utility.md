## EasingUtility
###### 継承 : なし
イージング関数を提供するクラス。[easings.net](https://easings.net/ja#) で定義されている各種イージングカーブを `float` の正規化された時間 `x`(0~1)から算出する

### 列挙型
**EaseType**
```
Linear, 
InSine, OutSine, InOutSine, 
InQuad, OutQuad, InOutQuad, 
InCubic, OutCubic, InOutCubic, 
InQuart, OutQuart, InOutQuart, 
InQuint, OutQuint, InOutQuint, 
InExpo, OutExpo, InOutExpo, 
InCirc, OutCirc, InOutCirc, 
InBack, OutBack, InOutBack, 
InElastic, OutElastic, InOutElastic, 
InBounce, OutBounce, InOutBounce
```

### Static関数
|定義|メソッドの説明|戻り値の説明|
|---|---|---|
|float Evaluate(float x, EaseType type)|指定した `EaseType` に対応するイージング関数を実行する|イージング適用後の値|
|float EaseInSine(float x)|Sine系 Ease-In|イージング適用後の値|
|float EaseOutSine(float x)|Sine系 Ease-Out|イージング適用後の値|
|float EaseInOutSine(float x)|Sine系 Ease-InOut|イージング適用後の値|
|float EaseInQuad(float x)|Quad系 Ease-In (x^2)|イージング適用後の値|
|float EaseOutQuad(float x)|Quad系 Ease-Out|イージング適用後の値|
|float EaseInOutQuad(float x)|Quad系 Ease-InOut|イージング適用後の値|
|float EaseInCubic(float x)|Cubic系 Ease-In (x^3)|イージング適用後の値|
|float EaseOutCubic(float x)|Cubic系 Ease-Out|イージング適用後の値|
|float EaseInOutCubic(float x)|Cubic系 Ease-InOut|イージング適用後の値|
|float EaseInQuart(float x)|Quart系 Ease-In (x^4)|イージング適用後の値|
|float EaseOutQuart(float x)|Quart系 Ease-Out|イージング適用後の値|
|float EaseInOutQuart(float x)|Quart系 Ease-InOut|イージング適用後の値|
|float EaseInQuint(float x)|Quint系 Ease-In (x^5)|イージング適用後の値|
|float EaseOutQuint(float x)|Quint系 Ease-Out|イージング適用後の値|
|float EaseInOutQuint(float x)|Quint系 Ease-InOut|イージング適用後の値|
|float EaseInExpo(float x)|指数関数的 Ease-In<br>x=0のとき0を返す特殊処理あり|イージング適用後の値|
|float EaseOutExpo(float x)|指数関数的 Ease-Out<br>x=1のとき1を返す特殊処理あり|イージング適用後の値|
|float EaseInOutExpo(float x)|指数関数的 Ease-InOut<br>x=0,1で特殊処理あり|イージング適用後の値|
|float EaseInCirc(float x)|円弧を用いた Ease-In|イージング適用後の値|
|float EaseOutCirc(float x)|円弧を用いた Ease-Out|イージング適用後の値|
|float EaseInOutCirc(float x)|円弧を用いた Ease-InOut|イージング適用後の値|
|float EaseInBack(float x)|一度オーバーシュートしてから戻る Ease-In|イージング適用後の値|
|float EaseOutBack(float x)|一度オーバーシュートしてから戻る Ease-Out|イージング適用後の値|
|float EaseInOutBack(float x)|一度オーバーシュートしてから戻る Ease-InOut|イージング適用後の値|
|float EaseInElastic(float x)|バネのように弾む Ease-In<br>x=0,1で特殊処理あり|イージング適用後の値|
|float EaseOutElastic(float x)|バネのように弾む Ease-Out<br>x=0,1で特殊処理あり|イージング適用後の値|
|float EaseInOutElastic(float x)|バネのように弾む Ease-InOut<br>x=0,1で特殊処理あり|イージング適用後の値|
|float EaseInBounce(float x)|バウンドする Ease-In<br>内部でEaseOutBounceを反転して利用|イージング適用後の値|
|float EaseOutBounce(float x)|バウンドする Ease-Out|イージング適用後の値|
|float EaseInOutBounce(float x)|バウンドする Ease-InOut<br>内部でEaseOutBounceを利用|イージング適用後の値|

***

## MathUtility
数学的計算のためのヘルパー

### 変数
|名前|型|説明|
|---|---|---|
|PI2|const float|円周率の2倍（2π ≒ 6.28318530）|
|HALF_PI|const float|円周率の半分（π/2 ≒ 1.57079632）|
|INV_PI|const float|円周率の逆数（1/π ≒ 0.31830989）|
|INV_SQRT_PI|const float|πの平方根の逆数（1/√π ≒ 0.56418958）|
|INV_SQRT_PI2|const float|2πの平方根の逆数（1/√2π ≒ 0.39894228）|
|INV2|const float|2の逆数（1/2 = 0.5）|
|INV3|const float|3の逆数（1/3 ≒ 0.33333333）|
|INV4|const float|4の逆数（1/4 = 0.25）|
|INV5|const float|5の逆数（1/5 = 0.2）|
|INV6|const float|6の逆数（1/6 ≒ 0.16666667）|
|INV7|const float|7の逆数（1/7 ≒ 0.14285714）|
|INV8|const float|8の逆数（1/8 = 0.125）|
|INV9|const float|9の逆数（1/9 ≒ 0.11111111）|
|INV_SQRT2|const float|2の平方根の逆数（1/√2 ≒ 0.70710678）|
|INV_SQRT3|const float|3の平方根の逆数（1/√3 ≒ 0.57735027）|
|INV_SQRT5|const float|5の平方根の逆数（1/√5 ≒ 0.44721360）|

### Static関数
|定義|メソッドの説明|戻り値の説明|
|---|---|---|
|bool IsEven(int value)|与えられた整数が偶数かどうかを判定する<br>AggressiveInliningが指定されている|偶数であればtrue、奇数であればfalse|
|float SineWave(float a, float f, float t, float phi)|正弦波（サイン波）の値を計算する<br>a: 振幅, f: 周波数, t: 時間, phi: 初期位相|指定した時刻tにおける正弦波の値|
|float SquareWave(float a, float f, float t, float phi)|矩形波（方形波）の値を計算する<br>a: 振幅, f: 周波数, t: 時間, phi: 初期位相|指定した時刻tにおける矩形波の値（±a）|
|float PyramidalWave(float a, float f, float t, float phi)|三角波の値を計算する<br>a: 振幅, f: 周波数, t: 時間, phi: 初期位相|指定した時刻tにおける三角波の値|
|float SawtoothWave(float a, float f, float t)|のこぎり波の値を計算する<br>a: 振幅, f: 周波数, t: 時間|指定した時刻tにおけるのこぎり波の値|

***