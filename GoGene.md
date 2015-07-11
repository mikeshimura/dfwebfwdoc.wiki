#Goの自動生成#

##画面表示設定##
この部分は自動生成では無く、下記の様に　Copyして一部修正となります。  
[server.go](https://gist.github.com/mikeshimura/3203418e3a2d47dfa51a)
```Go
	r.GET("/testtable", web.TestTableHtml)
```
これを３２行目の下当たりに追加します。  
[web.go](https://gist.github.com/mikeshimura/209a0e03f1f479f8a54d)
```Go
func TestTableHtml(c *gin.Context) {
	title := "TEST TABLE 管理"
	js := []string{"/js/$c.js", "/js/$v.js", "/js/testtable.js", "/js/_cjsx.js", "/js/testtablerjsx.js"}
	jslib := []string{"/js/lib/fluxxor.js", "/js/lib/react.js", "/js/lib/react-bootstrap.js",
		"/js/lib/jquery-1.11.1.js", "/js/lib/lodash.js"}
	css := []string{"/css/bootstrap.css", "/css/main.css"}
	GenerateAuthorizedScreen(c, title, js, jslib, css, []string{})
}
```
これを８４行目の下当たりに追加します。
なおTESTするのであれば、Menuがlocalhost:8080 であれば、LOGIN後　localhost:8080/testtableにアクセスすれば、閲覧可能です。

##Ajax処理##
[server.go](https://gist.github.com/mikeshimura/3203418e3a2d47dfa51a)
```Go
		ajax.POST("/testtable", web.TestTableExec)
```
これを４２行目の下当たりに追加します。

##testtable.go自動生成##
Frontendプログラムの自動生成を参考に、Template「gocrud1」を選びます。  
タブ機能画面は同じ「gocrud1」、「gocrudin」を選ぶとインライン機能画面となります。    
DB欄からTableは、そのまま変更なしです。  
必要なParameterは、P1 Packageなので、 P1にPackageここでは「godbfexam」を入力します。   
実行を押すと、testtable.goが自動生成されます。  
[自動生成されたtesttable.go](https://gist.github.com/mikeshimura/c6b43c07d0d8db800874)  
これを修正した[出来上がりtesttable.go](https://gist.github.com/mikeshimura/2fb79cd0c5afefc93c32)  
Diffをとると、下記の通り６行の修正のみです
```Diff
@@ -56,6 +56,7 @@ func (p *TestTable) Fetch(data map[string]interface{}) {
 	cbx.Query().SetDelFlag_Equal(0)
 	p.SetupCriteria(cbx, data)
 	//add Order By
+	cbx.Query().AddOrderBy_TestId_Asc()
 	res, err := bhv.TestTableBhv_I.SelectList(cbx, p.tx)
 	if err != nil {
 		panic(err.Error())
 @@ -70,7 +71,7 @@ func (p *TestTable) Insert(data map[string]interface{}) {
 	dfweb.MapToEntity(data, &e, "TestTable", false)
 	//DupCheck
 	if p.DupCheck(entityx) {
-		panic("この XXXXは既に使用されています。")
+		panic("この TestIdは既に使用されています。")
 	}
 	_, err := bhv.TestTableBhv_I.Insert(entityx, p.tx, p.ctx)
 	if err != nil {
 @@ -88,9 +89,9 @@ func (p *TestTable) Update(data map[string]interface{}) {
 	//DupCheck
 	old := p.getOld(entityx.GetId())
 	old=old
-	if (true &&
+	if (entityx.GetTestId() != old.GetTestId() &&
 		p.DupCheck(entityx)) {
-		panic("この XXXXは既に使用されています。")
+		panic("この TestIdは既に使用されています。")
 	}
 	_, err := bhv.TestTableBhv_I.Update(entityx, p.tx, p.ctx)
 	if err != nil {
 @@ -115,6 +116,7 @@ func (p *TestTable) Delete(id float64) {
 func (p *TestTable) getDelFlagMaxValue(entityx *entity.TestTable) int64 {
 	cbx := cb.CreateTestTableCB()
 	//Unique SetXXX
+	cbx.Query().SetTestId_Equal(entityx.GetTestId())
 	cbx.Query().AddOrderBy_DelFlag_Desc()
 	cbx.FetchFirst(1)
 	res, err := bhv.TestTableBhv_I.SelectList(cbx, p.tx)
 @@ -178,6 +180,7 @@ func (p *TestTable) DupCheck(entityx *entity.TestTable) bool {
 	cbx := cb.CreateTestTableCB()
 	cbx.Query().SetDelFlag_Equal(0)
 	//Unique SetXXX
+	cbx.Query().SetTestId_Equal(entityx.GetTestId())
 	res, err := bhv.TestTableBhv_I.SelectList(cbx, p.tx)
 	if err != nil {
 		panic(err.Error())
```
