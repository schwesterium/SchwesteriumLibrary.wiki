## Pair<T1,T2>
2つの値を保持するデータ構造
これらのデータはシリアライズできるため、Inspector上から値の変更ができる

### コンストラクタ
`Pair(T1 first, T2 second)`

### 変数
|名前|型|説明|
|---|---|---|
|First|T1|1つ目の要素|
|Second|T2|2つ目の要素|

***

## SerializableDictionary<Tkey, Tvalue>
Dictionaryの内容をInspector上で表示するクラス

ランタイムで編集すると中身が壊れるため注意

### メソッド
|定義|メソッドの説明|戻り値の説明|
|---|---|---|
|bool TryCreateDictionary()|Dictionaryがnullでない場合は作成する|Dictionaryが作成できたかどうか|
|void AddElement(Tkey key, Tvalue value)|要素を追加する<br>#defineディレクティブ UNITY_EDITORが有効な場合はInspectorの更新も行う|void|
|void UpdateElementValue(Tkey key, Tvalue value)|keyの値をvalueに設定する|void|
|Tvalue GetElement(Tkey key)|keyの値を取得する|keyの値 Tvalue|
|bool ContainsKey(Tkey key)|Dictionaryに指定したキーが含まれているかどうか|指定したキーが含まれているかどうか|
|void UpdateList()|Editor専用<br>Inspectorの更新を行う|void|
