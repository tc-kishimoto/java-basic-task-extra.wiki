[[ 基本課題 ]]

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

# 発展課題
* 基本課題で作成したアプリケーションの機能拡張です
* トカゲ追加とペット情報変更に関する画面仕様を記載します。  
※表示に関する変更点を記載している  
※Servlet等その他のクラスも必要に応じて変更すること  

## トカゲ追加
### petList.jsp
Lizard用のボタンを追加する。  
![image](https://user-images.githubusercontent.com/88996090/150486104-bea5a9cf-7ca1-4798-a209-4fd56c9a1558.png)  

<詳細>  
* Dog、Catと同様に、セッションスコープに保存されているnameフィールドの値を、ボタンの文言として表示する。

### petInfo.jsp
Dog、Cat、Lizardそれぞれ、表示/非表示の制御を行う。  
![image](https://user-images.githubusercontent.com/88996090/150486340-4ca5b251-8ab7-4a19-8dcd-890171c3b750.png)  

<詳細>  
* 画面イメージを参考に、表示/非表示の制御を行う。

## ペット情報変更
### petInfo.jsp
ペット情報の一部をできるようにする。  
![image](https://user-images.githubusercontent.com/88996090/150486627-b58878cb-960c-4334-8f14-dc892a256a68.png)

<詳細>  
* ペット情報変更エリアに、変更用の入力項目を表示する。  
  入力項目は、下記の通り表示/非表示を切り替える。
  * DogかCatオブジェクト(Animalを継承している型)の場合、名前、体重を表示。
  * Lizardオブジェクト(Riptileを継承している型)の場合、名前を表示。
* 変更用の各テキストボックスには、初期値として現在の値を表示する。
* 「変更する」ボタンを押すと、各テキストボックスの入力値でペット情報を更新し、petList.jspへ戻る。
* テキストボックスの値が未入力の場合、体重が数値に変換できない場合は該当する項目は更新しない。

### その他の画面について
![image](https://user-images.githubusercontent.com/88996090/150486909-06d7e43b-7700-4c78-b7d6-5c96809cd382.png)

## 