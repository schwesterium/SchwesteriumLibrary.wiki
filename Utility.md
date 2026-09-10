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