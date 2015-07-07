#Herokuサンプルシステムの使い方#

##JAVA版サンプル##
http://java-dbflute-example.herokuapp.com/　をクリック

##GO版サンプル##
http://go-dbflute-example.herokuapp.com/　をクリック

##メニュー画面##
どちらもほぼ同じ画面が表示されます。（画面タイトルのみ相違）
![](https://github.com/mikeshimura/dfwebfwdoc/wiki/img/example1.jpg)

右上の「LOGIN」ボタンを押すとダイアログが表示されます。  
![](https://github.com/mikeshimura/dfwebfwdoc/wiki/img/example2.jpg)

Login IDに「admin」 Passwordに「admin」をいれて「Login」ボタンを押します。  
下記画面が表示されます。  
![](https://github.com/mikeshimura/dfwebfwdoc/wiki/img/example3.jpg)
ここで「Customer管理標準」ボタンを押すと、下記画面が表示されます。

![](https://github.com/mikeshimura/dfwebfwdoc/wiki/img/example4.jpg)

このまま左上の「検索」ボタンを押すと、全件検索になります。  
なおMaxRecordが300となっていますので、もし300件以上ある場合は、先頭の300件が表示されます。
MaxRecordを変えれば、例えば1000件でも表示可能です。

![](https://github.com/mikeshimura/dfwebfwdoc/wiki/img/example5.jpg)
##検索機能##
検索ボタンの下の２行が検索条件設定行となります。  
三角ボタンを押すと、検索条件が変えられます。
![](https://github.com/mikeshimura/dfwebfwdoc/wiki/img/example8.jpg)
なお検索条件が空白の場合は、その条件は無視されます。  
間（Between）の場合は、From/Toの２つの条件を入力しますがそれ以外は左の１つのみ入力します。
##新規追加・更新・削除方法##
新規追加する場合は、「新規」ボタンを押すと、もし下のFormに表示があれば（上のテーブルをクリックするとその行が表示されます。）これが消えて空白のFormになります。  
この状態で、Formに入力し、「更新」ボタンを押します。  
更新する場合は、テーブルで該当行をクリックすると、下のFormに表示されるので、内容を変更し、「更新」ボタンを押すと更新されます。  
削除する場合は、テーブルで該当行をクリックすると、下のFormに表示されるので、確認のダイアログが表示されるので、「YES」ボタンを押すと、削除されます。    
尚削除は、論理削除ですので、データのdel_flagが正の数になるだけで、データ自体はこの時点では消えません。

##タブ画面##
メニュー画面で「Customer管理タブ」ボタンを押すと、下記画面が表示されます。
![](https://github.com/mikeshimura/dfwebfwdoc/wiki/img/example6.jpg)
これは、一覧画面と個別Formが別のタブ Formになっています。
使い方は、標準画面と全く同じです。

##インライン画面##
メニュー画面で「Customer管理インライン」ボタンを押すと、下記画面が表示されます。
![](https://github.com/mikeshimura/dfwebfwdoc/wiki/img/example7.jpg)
これは、Excelの様に選んだ行内にそのまま入力出来ます。  
最下行で下向き矢印キーを押せば、新規行が表示されますので、そこで入力すれば新規追加も出来ます。  
各行で修正・新規追加を行い「更新」ボタンを押すと、変更分が一括処理されます。
