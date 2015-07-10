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

[web.go](https://gist.github.com/mikeshimura/3203418e3a2d47dfa51a)の行番号 60-67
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
