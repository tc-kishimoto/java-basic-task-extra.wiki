## クラス仕様
本課題に必要なクラス、インターフェースを記載しています。(発展課題のものを含む)  
* アクセス修飾子は省略しているため、必要に応じて設定すること。
* privateフィールドは省略しているため、必要に応じて追加すること。
* 記載のないメソッドを定義しても構わない。

パッケージ名：jp.co.axiz.pet  
* Petインターフェース  
Pet用の共通メソッドを持ったインターフェース。名前、年齢といった共通的な情報のgetter、setterの抽象メソッドを定義。  
メソッド一覧  

|アクセス修飾子以外のキーワード|戻り値の型|メソッド名|引数|処理内容|
|-----------------------------|---------|----------|----|-------|
|-|String|getName|-|名前のgetter|
|-|void|setName|String|名前のsetter|
|-|int|getAge|-|年齢のgetter|
|-|void|setAge|int|年齢のsetter|
|-|int|getHeight|-|身長のgetter|
|-|void|setHeight|int|身長のsetter|
|-|int|getWeight|-|体重のgetter|
|-|void|setWeight|int|体重のsetter|

* Animal抽象クラス  
動物を表す抽象クラス。Petインターフェースを実装した上で、動物固有のメソッドを追加。
メソッド一覧  

<table>
  <tr>
    <th>アクセス修飾子以外のキーワード</th>
    <th>戻り値の型</th>
    <th>メソッド名</th>
    <th>引数</th>
    <th>処理内容</th>
  </tr>
  <tr>
    <td>abstract</td>
    <td>boolean</td>
    <td>isFat</td>
    <td>-</td>
    <td>動物が太り気味かどうかを判断するメソッド (trueなら太り気味)。<br>サブクラス側でオーバーライドする。</td>
  </tr>
  <tr>
    <td>-</td>
    <td>String</td>
    <td>getType</td>
    <td>-</td>
    <td>種別を表す文字列に対するgetter<br>(例：犬なら"柴犬"、猫なら"アメリカンショートヘア"など)</td>
  </tr>
  <tr>
    <td>-</td>
    <td>void</td>
    <td>setType</td>
    <td>String</td>
    <td>種別を表す文字列に対するsetter</td>
  </tr>
  <tr>
    <td>-</td>
    <td colspan="3">Petインターフェースの各メソッド</td>
    <td>Petインターフェースの各メソッドをオーバーライドする。<br>処理は、privateフィールドに対しての単純なgetter、setterで良い。</td>
  </tr>
</table>

* Dogクラス  
犬を表すクラス。Animalクラスを継承する。  
メソッド一覧  

|アクセス修飾子以外のキーワード|戻り値の型|メソッド名|引数|処理内容|
|-----------------------------|---------|----------|----|-------|
|-|boolean|isFat|-|親クラスのメソッドをオーバーライド。<br>weightが15より大きければtrueを返す。|
|-|String|getWalkingPlace|-|Dogクラス固有のメソッド<br>「散歩場所」を表す文字列に対するgetter<br>(例："代々木公園"など)|
|-|void|setWalkingPlace|String|Dogクラス固有のメソッド<br>「散歩場所」を表す文字列に対するsetter|
|-|コンストラクタ|-|-|処理なし(定義するだけ)|
|-|コンストラクタ|-|String<br>int<br>int<br>int<br>String<br>String|左記引数の記載順に下記情報を初期化する。<br>・名前<br>・年齢<br>・身長<br>体重<br>種別<br>散歩場所|

* Catクラス  
猫を表すクラス。Animalクラスを継承する。  
メソッド一覧  

|アクセス修飾子以外のキーワード|戻り値の型|メソッド名|引数|処理内容|
|-----------------------------|---------|----------|----|-------|
|-|boolean|isFat|-|親クラスのメソッドをオーバーライド。<br>weightが5より大きければtrueを返す。|
|-|String|getFavoriteItem|-|Catクラス固有のメソッド<br>「お気に入り遊具」を表す文字列に対するgetter<br>(例："猫じゃらし"など)|
|-|void|setFavoriteItem|String|Catクラス固有のメソッド<br>「お気に入り遊具」を表す文字列に対するsetter|
|-|コンストラクタ|-|-|処理なし(定義するだけ)|
|-|コンストラクタ|-|String<br>int<br>int<br>int<br>String<br>String|左記引数の記載順に下記情報を初期化する。<br>・名前<br>・年齢<br>・身長<br>体重<br>種別<br>お気に入り遊具|

**※以下は発展課題用**  

* Reptileクラス  
爬虫類を表す抽象クラス。Petインターフェースを実装した上で、爬虫類固有のメソッドを追加。  
メソッド一覧  

<table>
  <tr>
    <th>アクセス修飾子以外のキーワード</th>
    <th>戻り値の型</th>
    <th>メソッド名</th>
    <th>引数</th>
    <th>処理内容</th>
  </tr>
  <tr>
    <td>abstract</td>
    <td>boolean</td>
    <td>isDangerous</td>
    <td>-</td>
    <td>爬虫類が危険かどうかを判断するメソッド (trueなら危険)。<br>サブクラス側でオーバーライドする。</td>
  </tr>
  <tr>
    <td>-</td>
    <td colspan="3">Petインターフェースの各メソッド</td>
    <td>Petインターフェースの各メソッドをオーバーライド。<br>処理は、privateフィールドに対しての単純なgetter、setterで良い。</td>
  </tr>
</table>

* Lizardクラス  
トカゲを表すクラス。Reptileクラスを継承する。  
メソッド一覧  

|アクセス修飾子以外のキーワード|戻り値の型|メソッド名|引数|処理内容|
|-----------------------------|---------|----------|----|-------|
|-|boolean|isDangerous|-|親クラスのメソッドをオーバーライド。<br>trueを返す (「トカゲは常に危険」という想定)。|
|-|コンストラクタ|-|-|処理なし(定義するだけ)|
|-|コンストラクタ|-|String<br>int<br>int<br>int<br>int|左記引数の記載順に下記情報を初期化する。<br>・名前<br>・年齢<br>・身長<br>・体重|
