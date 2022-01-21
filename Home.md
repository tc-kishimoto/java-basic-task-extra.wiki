[[ 基本課題 ]]

[[ 発展課題 ]]

[[ クラス仕様書(jp.co.axiz.pet) ]]

[[クラス仕様書(jp.co.axiz.servlet) ]]

[[ クラス仕様書(jp.co.axiz.util) ]]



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