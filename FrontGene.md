#Frontendプログラムの自動生成#
それでは、下記 Sqlで新たにtest_tableを作成しましょう。
```Sql
CREATE TABLE test_table
(
  id serial NOT NULL,
  test_id character varying(30) NOT NULL,
  test_date date,
  test_timestamp timestamp without time zone,
  test_nbr integer,
  version_no integer NOT NULL,
  del_flag integer NOT NULL DEFAULT 0,
  register_datetime timestamp without time zone NOT NULL,
  register_user character varying(30) NOT NULL,
  register_process character varying(30) NOT NULL,
  update_datetime timestamp without time zone NOT NULL,
  update_user character varying(30) NOT NULL,
  update_process character varying(30) NOT NULL,
  CONSTRAINT test_table_pkey PRIMARY KEY (id),
  CONSTRAINT test_table_test_id_del_flag_key UNIQUE (test_id, del_flag)
)
```
作成後、DBFluteのプログラム自動生成機能でtest_table関連の設定を追加します。
コマンドプロンプトで、Goの場合は、dbflute_godbfexam, Javaの場合は、dbflute_postgresフォルダを開ます。  
jdbc.bat を実行すると、データベースの最新定義が取り込まれます。  
generate.batを実行すると、プログラムの自動生成が行われます。  
doc.bat を実行するとoutput フォルダに、データベースの内容とHistoryがHTMLで作成されます。  

これで、データベースの最新定義がschemaフォルダのproject-schema-postgresql.xmlに生成されました。  
それでは、http://df-tool.herokuapp.com/　にAccessして下さい。  
下記画面が開きます。

![](https://github.com/mikeshimura/dfwebfwdoc/wiki/img/df-tool1.jpg)
「LOGIN」ボタンを押すと下記ダイアログが開きます。
![](https://github.com/mikeshimura/dfwebfwdoc/wiki/img/df-tool2.jpg)
Login ID「admin」 Password「admin」 で　「Login」ボタンを押します。  
「XML Upload」ボタンを押すと下記画面が開きます。
![](https://github.com/mikeshimura/dfwebfwdoc/wiki/img/df-tool-up1.jpg)
DB欄で「PostgreSQL」を選び、Databaseに「dftest」を入力し、Textareaに、project-schema-postgresql.xmlを貼り付けます。
![](https://github.com/mikeshimura/dfwebfwdoc/wiki/img/df-tool-up2.jpg)
「Upload」ボタンを押しますと、このデータが取り込まれます。  
なおこのサイトは、共用でデータベース容量の制限がありますので、こちらで消去する事があります。  
メニュー画面で、「Column Select」を押すと下記画面が開きます。
![](https://github.com/mikeshimura/dfwebfwdoc/wiki/img/df-tool-col.jpg)
DB欄で「PostgreSQL」を選び、Database「dftest」,Table「testTable」を選ぶと、画面の状況になります。  
ALL ITEMがデータベースのテーブル定義のすべての項目。  
SELECT ITEMが上記から共通更新項目とdelFlagを抜いたものになります。  
通常は、SELECT ITEMが画面表示に必要十分と思いますが、必要により、Editorで画面表示項目を編集する事が出来ます。  
また自動生成の検索項目もここで選ぶと楽になります。
##jsxファイルの自動生成##
メニュー画面で、「自動生成」を押すと下記画面が開きます。
![](https://github.com/mikeshimura/dfwebfwdoc/wiki/img/df-tool-tem1.jpg)
先ず検索ボタンを押します、検索条件に従い Templateが検索されDropdown Listに設定されます。  
ここでは、標準のjsx自動生成ですので、「jsxcrud1」を選びます。  
なお、「jsxcrudt」を選ぶとタブ機能画面、「jsxcrudin」を選ぶとインライン機能画面となります。
Parameter欄に、入力が必要なParameterが表示されます。  
DB欄で「PostgreSQL」を選び、Database「dftest」,Table「testTable」を選びます。  
P1に、testtableと入力します。 これが画面表示 URL Pathになります。 Ajaxも同じです。  
P2に画面タイトルを入力します。  
L1に検索項目のリストを入力します。ここでは、「:testId:testDate:testTimestamp:testNbr:」と入力します。  
![](https://github.com/mikeshimura/dfwebfwdoc/wiki/img/df-tool-tem2.jpg)
「実行」ボタンを押しますと、自動生成されたものが、実行結果に表示されます。
![](https://github.com/mikeshimura/dfwebfwdoc/wiki/img/df-tool-tem3.jpg)
[自動生成されたtesttablejsx.js](https://gist.github.com/mikeshimura/6d57c272c359e25819f7)  
これを修正した[出来上がりtesttablejsx.js](https://gist.github.com/mikeshimura/c6b1d351600d15377889)  
Diffをとると、下記の通り9行の修正のみです。  
```Diff
@@ -4,7 +4,7 @@
 $w.width=900;
 $w.height=800;
 $w.tableHeight=340;
-$w.tableColW={c1:50,c2:50,c3:50,c4:50,c5:50,c6:50}
+$w.tableColW={c1:50,c2:90,c3:120,c4:50,c5:50,c6:50}
 $w.testtableRows = React.createClass({
 
     render: function() {
 @@ -63,13 +63,13 @@ $w.Application = React.createClass({
                   testId:"starts with",
                   testId_s:"",
                   testId_e:"",
-                  testDate:"starts with",
+                  testDate:"=",
                   testDate_s:"",
                   testDate_e:"",
-                  testTimestamp:"starts with",
+                  testTimestamp:"=",
                   testTimestamp_s:"",
                   testTimestamp_e:"",
-                  testNbr:"starts with",
+                  testNbr:"=",
                   testNbr_s:"",
                   testNbr_e:"",
                 },
 @@ -150,7 +150,7 @@ $w.Application = React.createClass({
          <b.Col xs={1} style={{textAlign: "right"}}>testDate
           </b.Col>
           <b.Col xs={2} >
-          <$c.SelectOption options={$c.stringOption} style={{height:24,  fontSize:12}}
+          <$c.SelectOption options={$c.numberOption} style={{height:24,  fontSize:12}}
                name={"testtable_search#testDate"}
               defaultValue={this.state.testtable_search.testDate} onChange={$w.handleChange} />
           </b.Col>
 @@ -171,7 +171,7 @@ $w.Application = React.createClass({
          <b.Col xs={1} style={{textAlign: "right"}}>testTimestamp
           </b.Col>
           <b.Col xs={2} >
-          <$c.SelectOption options={$c.stringOption} style={{height:24,  fontSize:12}}
+          <$c.SelectOption options={$c.numberOption} style={{height:24,  fontSize:12}}
                name={"testtable_search#testTimestamp"}
               defaultValue={this.state.testtable_search.testTimestamp} onChange={$w.handleChange} />
           </b.Col>
 @@ -192,7 +192,7 @@ $w.Application = React.createClass({
          <b.Col xs={1} style={{textAlign: "right"}}>testNbr
           </b.Col>
           <b.Col xs={2} >
-          <$c.SelectOption options={$c.stringOption} style={{height:24,  fontSize:12}}
+          <$c.SelectOption options={$c.numberOption} style={{height:24,  fontSize:12}}
                name={"testtable_search#testNbr"}
               defaultValue={this.state.testtable_search.testNbr} onChange={$w.handleChange} />
           </b.Col>
 @@ -289,6 +289,7 @@ $w.Application = React.createClass({
           <b.Col xs={3}>
           <b.Input type="text" value={this.state.testtable_form.id}
             name="testtable_form#id" onChange={$w.handleChange}
+            disabled
             style={{height:24,fontSize:12,width:"100%"}}/>
           </b.Col>
       </b.Row>
 @@ -298,6 +299,7 @@ $w.Application = React.createClass({
           <b.Col xs={3}>
           <b.Input type="text" value={this.state.testtable_form.versionNo}
             name="testtable_form#versionNo" onChange={$w.handleChange}
+            disabled
             style={{height:24,fontSize:12,width:"100%"}}/>
           </b.Col>
       </b.Row>
```
`$w.tableColW={c1:50,c2:90,c3:120,c4:50,c5:50,c6:50}`の修正は、一覧表示幅の最適化。  
`testDate:"=",`の修正は、検索が文字列でないので、Defaultを「先頭」から「=」に修正。  
`options={$c.numberOption}`の修正は、検索が文字列でないので、Dropdownリストの表示内容の修正。  
`disabled`は、入力不可項目の設定です。
検索がすべて文字列であれば、一覧表示幅の最適化と入力不可項目の設定の３行だけです。
static/js/jsxcomp.batを実行すると  static/jsx/配下のjsx Programは、JavascriptにCompile（変換）されて、static/js/配下の同じ名前のProgramになります。

勿論、種々の追加機能が必要な場合は、これをベースに修正していく事になります。
##coffeeファイルの自動生成##
次に標準のFrontend自動生成ですので、「coffeecrud1」を選びます。  
なおタブ機能画面の場合は「coffeecrudt」、インライン機能画面の場合は、「coffeecrudin」を選びます。  
Parameter欄に、入力が必要なParameterが表示されます。  
DB欄からTableは、そのまま変更なしです。  
P1、L1もそのままでOKです。  
実行を押すと、coffee ファイルが自動生成されます。  
[自動生成されたtesttable.coffee](https://gist.github.com/mikeshimura/ece991b841eee752a12a)  
こちらは、全く修正が不要です。  
static/js/coffeecomp.battを実行すると　.coffee ProgramはCompileされて　.js ファイルになります。   
Eclipseの External Toolに登録して置くと、使い勝手が良いです。（jsxのCompileも含めて)
勿論、種々の追加機能が必要な場合は、これをベースに修正していく事になります。

出来上がった画面は、下記の通りです。 
これが僅か９行の修正で出来ます。  
![](https://github.com/mikeshimura/dfwebfwdoc/wiki/img/testtable-front.jpg)
