#Eclipse設定方法#
下記順番に実行して下さい。
なおOSは、Windowsを想定しています。
##JAVAダウンロード##
[OracleUSサイト](http://www.oracle.com/technetwork/java/javase/downloads/index.html)からJava SE ８のJDKをダウンロードして、インストールして下さい。　
##GITダウンロード##
[WindowsにおけるGit利用環境は整った： Git for Windows と SourceTree for Windows](http://d.hatena.ne.jp/m-hiyama/touch/20140203/1391381365)が良くまとまっていますので、これを参考にGit for WindowsとSourceTreeをインストールして下さい。  
[Managing Your SSH Keys](https://devcenter.heroku.com/articles/keys)を参考に ssh-keygenでSSH Keyを作成して下さい。  
##Eclipseダウンロード##
[ECLIPSE DOWNLOADS](https://eclipse.org/downloads/?osType=win32)から、Eclipse IDE for Java DevelopersをDownloadし、解凍して下さい。　　
eclipse.exeをクリックすれば起動します。
##Eclipse Pluginダウンロード##
CoffeeScript,JavascriptのEditorとして使用するため、  
Aptana Studio 3　http://download.aptana.com/studio3/plugin/install  
を追加します。  
「Help」メニューの「Install New Software」をクリックし、work withに上記URLを入力し、Enterキーを押します。　


最初Pendingと表示されますが、少し待つと表示されますので、Selectし、Nextを押します。その後は指示に従います。


DBFluteのPlugin 「Emecha」http://eclipse.seasar.org/updates/3.3 もインストールしておくと便利です。


GOを使用する場合は、「goclipse」 http://www.eclipse.org/downloads/ をインストールします。
##GO使用時の設定方法##
GOを https://golang.org/dl/ からダウンロードしてインストールします。go1.4.2.windows-amd64.msi など。


環境変数 GOROOTにGOのInstall先を設定します。


環境変数 GOPATHは、GO ProjectのRootになりますので、設定します。なおgoclipseの設定でOverride出来ます。
またコマンド Promptを開いて、一時的に変更する事もできます。  
GOPATHは、go get godep等のコマンドを使用する場合の基点になりますので、注意が必要です。


Qiitaに[golang-goclipseの環境設定メモ](http://qiita.com/mikeshimura/items/d2d8efdfeffab3d50f74)を投稿してありますので、参考にして下さい。
gcc,gdbのInstall方法が書いてあります。またテストの実行方法も書いてあります。


それでは、goclipseの設定を行います。


Eclipseを開いて、メニューの「Windows」「Preferences」で左のツリーからGoをSelectします。


GOROOTにGOのInstall先を設定します。


go tool は、go.exe, gofmtはgofmt.exe, godocは godoc.exeのフルパス名を設定します。
GOの下位メニューのToolsを開きます。


Download gocodeをクリックして、最新のgocodeのソースを取得します。　　
GOPATHのbin Directoryにgocode.exeがコンパイルして生成されるので、それをgocodeに設定します。
##Node.js jsx および CoffeeScript Compilerのダウンロード##
nodeds.orgのhttps://nodejs.org/download/ から　Windows Installer (.msi)をDownloadしInstallします。


Node.js と npm のインストール方法(Windows編)  
https://sites.google.com/site/nodejyuku/how_to_install_for_windows を参考にnpmをインストールして下さい。


npm install -g jsx　でjsxコンパイラをインストールします。　　
npm install -g coffee-script　でCoffeeScriptコンパイラをインストールします。
##java-dbflute-exampleの取得##
SourceTreeを開いて、新規・クローンを作成するをクリックする。


元のパス/URL に　git@github.com:mikeshimura/java-dbflute-example.git  
保存先のパス　に 適切なパスを入力し、クローンを押す。  


Eclipseを開いて、「File」メニュー、「Import」「Existing Projects into Workspace」で、先程の保存先フォルダを指定して、ProjectをImportする。  


Importした、dbfexample Projectを右クリックし、「Maven」「Update Project」でPOMファイルから依存Jarを読み込む。  


DBFluteのサイト　http://dbflute.seasar.org/ja/environment/newest.html#java8newest から最新の JAVA８のDBFluteエンジンをProjectのmydbfluteフォルダにDownloadし、mydbfluteの　dbflute-1.1.xxxx フォルダに解凍する。


dbflute_postgresqlフォルダの _project.batファイルをエディタでひらき、  
set DBFLUTE_HOME=..\mydbflute\dbflute-1.1.xxxx の所を先程解凍したフォルダに変更する。


dbflute_postgresqlフォルダのdfpropフォルダ にある databaseInfoMap.dfpropをPostgresql設定値に書き換える。


なお実行時に下記をDebug/Run Configurations の Envoironment タブに設定する必要があります。  
PORT=8080 (必ずしも8080でなく任意の値で良い)
DATABASE_URL=postgres://USERID:PASSWORD@localhost:5432/DATABASE名　（USERID、PASSWORD、DATABASE名は、Postgresql設定値）
##go-dbflute-exampleの取得##
EclipseのGO Perspectiveを開き、New go-projectで適切な名前でProjectを作成する。  


projectのsrc フォルダに、godbexam フォルダを作成する。  


SourceTreeを開いて、新規・クローンを作成するをクリックする。  


元のパス/URL に　git@github.com:mikeshimura/go-dbflute-example.git  
保存先のパス　に godbexam フォルダのフルパスを入力し、クローンを押す。  


godbexam フォルダのGodeps/_workspace/srcの内容を Project　のSrcフォルダにコピーする。（依存ソースの復元）  

godbexam フォルダのdbflute_godbfexam.zip をProjectのRootに解凍する。(dbflute_godbfexamフォルダが作成される)

Go-DBFluteのサイト　https://github.com/mikeshimura/dbflute/wiki/Download から最新の Go DBFluteエンジンをProjectのmydbfluteフォルダにDownloadし、mydbfluteの　dbflute-go.xxxx フォルダに解凍する。


dbflute_godbfexamフォルダの _project.batファイルをエディタでひらき、  
set DBFLUTE_HOME=..\mydbflute\dbflute-go.xxxx の所を先程解凍したフォルダに変更する。

dbflute_godbfexamフォルダのdfpropフォルダ にある databaseInfoMap.dfpropをPostgresql設定値に書き換える。

実行時には下記をDebug/Run Configurations の Envoironment タブに設定する必要があります。
PORT=8080 (必ずしも8080でなく任意の値で良い)
DATABASE_URL=postgres://USERID:PASSWORD@localhost:5432/DATABASE名　（USERID、PASSWORD、DATABASE名は、Postgresql設定値）
##Postgresql データベースの作成##
PostgresqlがInstallしていなければ、  
http://www.enterprisedb.com/downloads/postgres-postgresql-downloads からDownloadしインストールして下さい。


pgAdminIIIを開いて、データベースを作成して下さい。  


https://s3.amazonaws.com/herokudb/godbfexam.dump をDownloadします。  


コマンドプロンプトを開いて、Downloadした場所で　pg_restore -Fc --no-acl --no-owner -h localhost -U ユーザー名 -d データベース名 godbfexam.dump　を実行すると、データベースが復元出来ます。
