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
