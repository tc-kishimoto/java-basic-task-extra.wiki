# 基本課題
* 課題は、ペット情報を表示するWebサイト作成です
* 配布されたプロジェクトを基に、別途資料にまとまっている仕様を満たしたプログラムを制作してください
* 講師へのみ質問可とし、研修生同士の質問は不可とします
* テキスト、書籍、インターネットによる検索は問題ありません

## 概要
* ペット情報を表示するWebサイトを作成します。
* 今回の課題では、犬、猫を1匹ずつ飼っている前提とします。
* 暗証番号の入力を設けて、簡易的な認証を行います。
![image](https://user-images.githubusercontent.com/88996090/150482727-78d83d9c-161e-4d9e-8786-c88f50792275.png)

## 画面仕様
### index.jsp
本サイトのトップページ。暗証番号を入力し、StartServletへ遷移する。  
![image](https://user-images.githubusercontent.com/88996090/150485583-2e45122c-0de4-4057-b42c-1fdd56be247f.png)
* パスワードボックスで暗証番号を入力できるようにする。　　
* 「始める」ボタンを押すと、StartServletへ遷移する。
* StartServletの認証処理の結果、index.jspへ戻された場合は、パスワードボックスの上にエラーメッセージを表示する。  

### StartServlet
暗証番号のチェックを行い、petList.jspへ遷移する。  

<詳細>  
* パスワードボックスの入力値を取得  
* 入力値が数値でなかった場合、  
  リクエストスコープにエラーメッセージ「※暗証番号には数値を入力してください。」を保存してindex.jspへ戻る。  
* 入力値が数値かつ、"1234"だった場合、  
  * PetSessionInfoオブジェクトを生成し、セッションスコープに保存する。  
  * PetSessionInfoオブジェクトのpetListフィールド(HashMap)から、Dob、Catオブジェクトを取り出し、それぞれのnameフィールドセッションスコープに保存する。
  (petList.jspのボタン名の表示に使用する)  
  ※petInfo.jsp、petList.jspを行き来することを考慮し、セッションスコープへ保存する。
* petList.jspへ遷移する。

### petList.jsp
勝っているペットの一覧を表示するページ。  
ボタンを押すと、PetListServletへ遷移する。  
![image](https://user-images.githubusercontent.com/88996090/150484780-4df599a4-85d1-491f-ac0f-b6a0dc4d5d85.png)

* セッションスコープに保存されているペットの名前(Dog、Catオブジェクトのnameフィールドの値)を取り出し、ボタンの文言として表示する。
* それぞれのボタンを押すと、PetListServletへ遷移する。
* 「先頭に戻る」ボタンを押すと、index.jspへ戻る。

### PetListServlet
前画面(petList.jsp)で選択したペット情報を取り出し、petInfo.jspへ遷移する。

<詳細>  
* 前画面(petList.jsp)で押したボタンを判別する。  
  request.getParameter("btn")で、buttonタグのvalue属性の値を取得できるため、その値により判別が可能。  
  ※ "★1"とする。
* セッションスコープからPetSessionInfoオブジェクトを取り出す。  
* PetSessionInfoオブジェクトのpetListフィールドから"★1"に対応するPet情報(Dog、Catオブジェクト)を取り出す。  
※"★1"で取得したvalueが、petListフィールド(HashMap)のKeyとして使える。(Keyに対応するValueを取得すればよい)
* 取得したPet情報から、次画面(petInfo.jsp)に必要な情報をリクエストスコープに保存する。
* petInfo.jspへ遷移する。

### petInfo.jsp
petList.jspで選択したペット情報を表示するページ  
![image](https://user-images.githubusercontent.com/88996090/150485291-fc004209-e1bd-49f3-9288-d0564a71e34d.png)

<詳細>  
* リクエストスコープに保存されている情報を取り出し、画面に表示する。
* 体重については、画面イメージにある通り「※太り気味です」の表示/非表示を切り替える。  
※表示/非表示に必要な情報も、PetListServletでリクエストスコープに保存しておく。  
(isFatといった情報(boolean型)をリクエストスコープから取り出し、表示/非表示の判断に使う)
* 種別の次に表示する項目は、画面イメージにある通り、DogかCatにより「散歩場所」か「お気に入り道具」を表示する。
* 「戻る」ボタンを押すと、petList.jspへ戻る。
* 「先頭に戻る」ボタンを押すと、index.jspへ戻る。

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
