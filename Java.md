#Java版の説明#

##画面OPEN GET Request処理##
メニュー画面で、「Customer管理 標準」ボタンを押すと、/customer のGET　Requestがなされる。

[IndexRouter.java](https://gist.github.com/mikeshimura/bd318c24c2904cdca952)の行番号 35-45
```Java
	@GET
	@Path("customer")
	@Produces("text/html;charset=UTF-8")
	public String customer(@Context HttpServletRequest request, @Context HttpServletResponse response)
			throws Exception {
		return screenSecurityUtil.generateAuthorizedScreen(request, response, "CUSTOMER管理",
				new String[] { "/js/$c.js", "/js/$v.js", "/js/customer.js", "/js/_cjsx.js", "/js/customerjsx.js" },
				new String[] { "/js/lib/fluxxor.js", "/js/lib/react.js", "/js/lib/react-bootstrap.js",
						"/js/lib/jquery-1.11.1.js", "/js/lib/lodash.js" },
				new String[] { "/css/bootstrap.css", "/css/main.css" }, new String[] {});
	}
```

ここで、htmlにImportする　JavaScript/cssを指定する。  
ScreenSecurityUtil#generateAuthorizedScreen をカスタマイズする事により、例えばユーザーRole毎にアクセス可能な画面を制御出来る。（例えば データベースのsystem_tableで条件を制御出来る）  

この結果作成される、html は、下記の様に Body自体はほとんど無い。
```HTML
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" lang="ja" xml:lang="ja">
<head>
  <meta http-equiv="Content-Type" content="text/html; charset=utf-8"/>
  <meta http-equiv="Content-Style-Type" content="text/css"/>
  <meta http-equiv="Content-Script-Type" content="text/JavaScript"/>
  <link rel="shortcut icon" href="http://mikegot1.herokuapp.com/static/img/favicon.png"/>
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
<LINK rel="stylesheet" href="/static/css/bootstrap.css">
<LINK rel="stylesheet" href="/static/css/main.css">
</body>
</html>
```