#Go版の説明#
ここでは、Customer管理 標準画面を基に説明を行う。  
テーブル定義[Customer.sql](https://gist.github.com/mikeshimura/fddb9369414b0c00c96f)

primary キーは、id（自動生成） で、cus_cdは、Uniqueという制約がある。(論理削除なので、実際のUnique制約はcus_cd,del_flag) [論理削除機能の説明](https://github.com/mikeshimura/dfwebfwdoc/wiki/LogDel)参照。
##画面OPEN GET Request処理##
メニュー画面で、「Customer管理 標準」ボタンを押すと、/customer のGET　Requestがなされる。
[server.go](https://gist.github.com/mikeshimura/3203418e3a2d47dfa51a)の行番号 30
```Go
	r.GET("/customer", web.CustomerHtml)
```
ここで　web.CustomerHtml　を呼ぶ

[web.go](https://gist.github.com/mikeshimura/209a0e03f1f479f8a54d)の行番号 60-67
```Go
func CustomerHtml(c *gin.Context) {
	title := "CUSTOMER管理"
	js := []string{"/js/$c.js", "/js/$v.js", "/js/customer.js", "/js/_cjsx.js", "/js/customerjsx.js"}
	jslib := []string{"/js/lib/fluxxor.js", "/js/lib/react.js", "/js/lib/react-bootstrap.js",
		"/js/lib/jquery-1.11.1.js", "/js/lib/lodash.js"}
	css := []string{"/css/bootstrap.css", "/css/main.css"}
	GenerateAuthorizedScreen(c, title, js, jslib, css, []string{})
}
```
htmlにImportする　JavaScript/cssを指定しています。  
画面毎に、基本的に　"/js/customer.js"、"/js/customerjsx.js"の２つのファイルのみ書き換えれば良い  
ここで　GenerateAuthorizedScreen を呼んでいます。  
[web.go](https://gist.github.com/mikeshimura/3203418e3a2d47dfa51a)の行番号 85-101
```Go
func GenerateAuthorizedScreen(
	c *gin.Context, title string, js []string, jslib []string, css []string, script []string) {
	defer func() {
		errx := recover()
		if errx != nil {
			c.String(200, errx.(string))
		}
	}()
	screen := GetScreen(c)
	session, login, tx, _ := util.GetSessionLogin(c, "web")
	if util.CheckAuth(screen, session, login, tx) == false {
		panic("この画面は権限がありません。")
	}
	scripts := util.CreateScript(login, script)
	html := createHtml(title, js, jslib, css, scripts)
	c.HTMLString(200, html)
}
```
ここで、htmlにImportする　JavaScript/cssを指定する。  
ScreenSecurityUtil#generateAuthorizedScreen をカスタマイズする事により、例えばユーザーRole毎にアクセス可能な画面を制御出来る。（例えば データベースのsystem_tableで条件を制御出来る）  

この結果作成される、html は、下記の様に Body自体はほとんど無い。
```HTML
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" lang="ja" xml:lang="ja">
<head>
  <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
  <meta http-equiv="Content-Style-Type" content="text/css" />
  <meta http-equiv="Content-Script-Type" content="text/JavaScript" />
  <link rel="shortcut icon" href="http://mikegot1.herokuapp.com/static/img/favicon.png"  />
  <script>$c_contextpath="";</script>
<script>
if (!(window["$c"] != null)) {window["$c"] = {};}
$c.login = {};
$c.login.uid = 3;
$c.login.name = 'Administrator';
</script>

 
<script src=/static/js/lib/fluxxor.js></script>
<script src=/static/js/lib/react.js></script>
<script src=/static/js/lib/react-bootstrap.js></script>
<script src=/static/js/lib/jquery-1.11.1.js></script>
<script src=/static/js/lib/lodash.js></script>
 
<title>CUSTOMER管理</title> 
</head>
<body>
<div id="content"></div>
<script src=/static/js/$c.js></script>
<script src=/static/js/$v.js></script>
<script src=/static/js/customer.js></script>
<script src=/static/js/_cjsx.js></script>
<script src=/static/js/customerjsx.js></script>
 
<LINK rel="stylesheet" href="/static/css/bootstrap.css" >
<LINK rel="stylesheet" href="/static/css/main.css" >
 
</body>
</html>
```
これは、Java版と全く同じ内容となります。
##検索ボタンが押された時##
/ajax/customer にPOSTでJsonが送られる。（[API](https://github.com/mikeshimura/dfwebfwdoc/wiki/API)参照)
[server.go](https://gist.github.com/mikeshimura/3203418e3a2d47dfa51a)の行番号 42
```Go
		ajax.POST("/customer", web.CustomerExec)
```
ここで　web.CustomerExec　を呼ぶ
[customer.go](https://gist.github.com/mikeshimura/a6e0efa328cb13df34e1)の行番号 14-18
```Go
func CustomerExec(c *gin.Context) {
	table := new(Customer)
	table.context = c
	table.Exec()
}
```
Customerインスタンスが作成され、そのExec Methodがよばれる。
[customer.go](https://gist.github.com/mikeshimura/a6e0efa328cb13df34e1)の行番号 28-53
```Go
func (p *Customer) Exec() {
	p.session, p.login, p.tx, p.ctx = util.GetSessionLogin(p.context, "godbfexan")
	defer dfweb.ErrorRecover(p.context, p.tx)
	json := dfweb.GetBodyJson(p.context)
	operationType := (json["operationType"]).(string)
	var data map[string]interface{}
	if df.GetType(json["data"])[0:3] == "map" {
		data = (json["data"]).(map[string]interface{})
	}
	var id float64
	if df.GetType(json["data"]) == "float64" {
		id = (json["data"]).(float64)
	}
	switch operationType {
	case "fetch":
		p.Fetch(data)
	case "add":
		p.Insert(data)
	case "update":
		p.Update(data)
	case "remove":
		p.Delete(id)
	default:
		panic("Customer operationType が無効です。 :" + operationType)
	}
}
```
util.GetSessionLogin呼ぶことで、transactionが開始され、contextの初期設定がされます。  
contextは、テーブルの共通項目設定に使用されます。（作成時刻、User,Program等）  
`defer dfweb.ErrorRecover(p.context, p.tx)` により、エラーの場合は、panic("エラーメッセージ")を実行する事により、transactionが自動的にRollBackし、FrontendにエラーのJsonが返されます。  
また正常終了の場合は、 自動的にCommitします。  
検索の場合は、Fetchが呼ばれる。  
[customer.go](https://gist.github.com/mikeshimura/a6e0efa328cb13df34e1)の行番号 54-65
```Go
func (p *Customer) Fetch(data map[string]interface{}) {
	cbx := cb.CreateCustomerCB()
	cbx.Query().SetDelFlag_Equal(0)
	p.SetupCriteria(cbx, data)
	cbx.Query().AddOrderBy_CusCd_Asc()
	res, err := bhv.CustomerBhv_I.SelectList(cbx, p.tx)
	if err != nil {
		panic(err.Error())
	}
	list := p.ResultToMap(res)
	p.context.JSON(200, dfweb.SetNormalFetchResult(list))
}
```
`p.SetupCriteria(cbx, data)`で、検索条件が、Queryに変換される。  
検索されたデータは、p.ResultToMapで、df.Listに変換される。  
[customer.go](https://gist.github.com/mikeshimura/a6e0efa328cb13df34e1)の行番号 162-170
```Go
func (p *Customer) ResultToMap(res *df.ListResultBean) *df.List {
	reslist := df.CreateList()
	for _, e := range res.List.GetAsArray() {
		entityx := e.(*entity.Customer)
		var entityi df.Entity = entityx
		reslist.Add(p.EntityToMap(&entityi))
	}
	return reslist
}
```
行単位のデータは、p.EntityToMapで、Mapに変換される。  
[customer.go](https://gist.github.com/mikeshimura/a6e0efa328cb13df34e1)の行番号 171-173
```Go
func (p *Customer) EntityToMap(entityi *df.Entity) map[string]interface{} {
	return dfweb.NewEntityToMap(entityi, []string{"cusCd", "name", "addr", "bldg", "cusConSec", "cusConName", "tel", "salesAmount", "id", "versionNo"})
}
```
なおJava版と異なり、日付型、Timestamp型、Time型の場合も自動的に変換される。    
Fetchの`p.context.JSON(200, dfweb.SetNormalFetchResult(list))`で、Clientに送られるJsonが作られます。 
##更新ボタンが押された時（新規追加時）##
"operationType"　に　"add"が設定されて来ますので、検索ボタンが押された時と同様のFlowを通り、Insertが呼ばれます。   
[customer.go](https://gist.github.com/mikeshimura/a6e0efa328cb13df34e1)の行番号 66-81
```Go
func (p *Customer) Insert(data map[string]interface{}) {
	p.ctx.Put("Process", "godbfexan:insert")
	entityx := entity.CreateCustomer()
	var e df.Entity = entityx
	dfweb.MapToEntity(data, &e, "Customer", false)
	if p.DupCheck(entityx) {
		panic("この CustomerCodeは既に使用されています。")
	}
	_, err := bhv.CustomerBhv_I.Insert(entityx, p.tx, p.ctx)
	if err != nil {
		panic("Insert Error:" + err.Error())
	}
	var ee df.Entity = entityx
	rmap := p.EntityToMap(&ee)
        p.context.JSON(200, dfweb.SetSingleFetchResult(rmap))
}
```
p.DupCheck(entityx)で、cusCdが既に存在するかチェックされます。  
[customer.go](https://gist.github.com/mikeshimura/a6e0efa328cb13df34e1)の行番号 66-81
```Go
func (p *Customer) DupCheck(entityx *entity.Customer) bool {
	cbx := cb.CreateCustomerCB()
	cbx.Query().SetDelFlag_Equal(0)
	cbx.Query().SetCusCd_Equal(entityx.GetCusCd())
	res, err := bhv.CustomerBhv_I.SelectList(cbx, p.tx)
	if err != nil {
		panic(err.Error())
	}
	return res.AllRecordCount > 0
}
```
なお返されるレコードが１件だけだので、`dfweb.SetSingleFetchResult`が呼ばれます。  
##更新ボタンが押された時（更新時）##
"operationType"　に　"update"が設定されて来ますので、検索ボタンが押された時と同様のFlowを通り、Updateが呼ばれます。  
[customer.go](https://gist.github.com/mikeshimura/a6e0efa328cb13df34e1)の行番号 82-99    
```Go
func (p *Customer) Update(data map[string]interface{})  {
	p.ctx.Put("Process", "godbfexan:update")
	entityx := entity.CreateCustomer()
	var e df.Entity = entityx
	dfweb.MapToEntity(data, &e, "Customer", true)
	old := p.getOld(entityx.GetId())
	if old.GetCusCd() != entityx.GetCusCd() &&
		p.DupCheck(entityx) {
		panic("この CustomerCodeは既に使用されています。")
	}
	_, err := bhv.CustomerBhv_I.Update(entityx, p.tx, p.ctx)
	if err != nil {
		panic("Update Error:" + err.Error())
	}
	var ee df.Entity = entityx
	rmap := p.EntityToMap(&ee)
	p.context.JSON(200, dfweb.SetSingleFetchResult(rmap))
}
```
`if old.GetCusCd() != entityx.GetCusCd() && p.DupCheck(entityx)`により、CusCdが変更された場合のみ、dupCheckされます  
##削除ボタンが押された時##
"operationType"　に　"update"が設定されて来ますので、検索ボタンが押された時と同様のFlowを通り、Deleteが呼ばれます。  
[customer.go](https://gist.github.com/mikeshimura/a6e0efa328cb13df34e1)の行番号 100-111    
```Go
func (p *Customer) Delete(id float64) {
	p.ctx.Put("Process", "godbfexan:delete")
	entityx := p.getOld(int64(id))
	entityx.SetDelFlag(p.getDelFlagMaxValue(entityx) + 1)
	_, err := bhv.CustomerBhv_I.Update(entityx, p.tx, p.ctx)
	if err != nil {
		panic("Delete Error:" + err.Error())
	}
	var ee df.Entity = entityx
	rmap := p.EntityToMap(&ee)
	p.context.JSON(200, dfweb.SetSingleFetchResult(rmap))
}
```
p.getDelFlagMaxValueで、　delFlagの現存の最大値を取得します。  
[customer.go](https://gist.github.com/mikeshimura/a6e0efa328cb13df34e1)の行番号 112-126    
```Go
func (p *Customer) getDelFlagMaxValue(entityx *entity.Customer) int64 {
	cbx := cb.CreateCustomerCB()
	cbx.Query().SetCusCd_Equal(entityx.GetCusCd())
	cbx.Query().AddOrderBy_DelFlag_Desc()
	cbx.FetchFirst(1)
	res, err := bhv.CustomerBhv_I.SelectList(cbx, p.tx)
	if err != nil {
		panic(err.Error())
	}
	if res.AllRecordCount == 1 {
		return (res.List.Get(0)).(*entity.Customer).GetDelFlag()
	}
	panic("DelFlag Max not found")
	return 1
}
```




