#Java版の説明#
ここでは、Customer管理 標準画面を基に説明を行う。  
テーブル定義[Customer.sql](https://gist.github.com/mikeshimura/fddb9369414b0c00c96f)

primary キーは、id（自動生成） で、cus_cdは、Uniqueという制約がある。(論理削除なので、実際のUnique制約はcus_cd,del_flag) [論理削除機能の説明](https://github.com/mikeshimura/dfwebfwdoc/wiki/LogDel)参照。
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

画面毎に、基本的に　"/js/customer.js"、"/js/customerjsx.js"の２つのファイルのみ書き換えれば良い。  

##検索ボタンが押された時##
/ajax/customer にPOSTでJsonが送られる。（[API](https://github.com/mikeshimura/dfwebfwdoc/wiki/API)参照)

[AjaxRouter.java](https://gist.github.com/mikeshimura/d46727c1423a84abe650)の行番号 55-63
```Java
	@POST
	@Path("customer")
	@Produces("application/json;charset=UTF-8")
	public String customer(String str, @Context HttpServletRequest request,
			@Context HttpServletResponse response) throws Exception {
		AjaxUtil ajaxUtil=injector.getInstance(AjaxUtil.class);
		return ajaxUtil.invoke(str, request, response,"execute",
				CustomerService.class);
	}
```
Reflectionを使用し、CustomerService#executeを呼び出す。   
Post MessageのJsonは、HashMapに変換されている。  
CustomerServiceは、自動生成されたものを若干修正・追加して使用する。（[Javaの自動生成](https://github.com/mikeshimura/dfwebfwdoc/wiki/JavaGene)参照）
[CustomerService.java](https://gist.github.com/mikeshimura/a02fa7fbc5489d5ecf8c)の行番号 36-39
```Java
	@Inject
	private LoginService loginService;
	@Inject
	private CustomerBhv customerBhv;
```
loginService、customerBhvはインスタンスがGuiceからDIされています。


[CustomerService.java](https://gist.github.com/mikeshimura/a02fa7fbc5489d5ecf8c)の行番号 41-68
```Java
	public HashMap execute(HashMap params, HttpServletRequest request,
			HttpServletResponse response) throws Exception {
		Session session = loginService.getSessionFromRequestCookie(request);
		if (session == null) {
			throw new ErrorMessageException("セッションがありません。再度ログインして下さい。");
		}
		Login emp = loginService.getLoginFromSession(session);
		loginService.checkLogin(session, params);
		ArrayList transactions = (ArrayList) params.get("transactions");
		if (transactions != null) {
			return transaction(transactions, request, session, emp, params);
		}
 
		String op = (String) params.get("operationType");
		if (op.equals("fetch")) {
			return fetchProc(params, request, session, emp);
		}
		if (op.equals("update")) {
			return updateProc(params, request, session, emp);
		}
		if (op.equals("remove")) {
			return deleteProc(params, request, session, emp);
		}
		if (op.equals("add")) {
			return insertProc(params, request, session, emp);
		}
		throw new ErrorMessageException("operationType notfound :" + op);
	}
```

検索の場合は、fetchProcが呼ばれる。  
`throw new ErrorMessageException("セッションがありません。再度ログインして下さい。");`の様に、エラーの場合は、ErrorMessageExceptionをthrowすれば、自動的に データベースは RollBackして、エラーメッセージ対応のJsonがClientに送られる。  

[CustomerService.java](https://gist.github.com/mikeshimura/a02fa7fbc5489d5ecf8c)の行番号 182-204
```Java
	private HashMap fetchProc(HashMap params, HttpServletRequest request,
			Session session, Login login) {
		DBFluteUtil.setUserProcessToAccessContext(login.getLoginId(),
				"customer:fetch");
		HashMap data = (HashMap) params.get("data");
		int maxRecord = Integer.parseInt((String) data.get("maxRecord"));
		ListResultBean<Customer> res = customerBhv.selectList(cb -> {
			cb.query().setDelFlag_Equal(0);
			cb.query().addOrderBy_CusCd_Asc();
			cb.paging(maxRecord, 1);
	
			try {
				setupQueryCriteria(cb, data);
			} catch (Exception e) {
	
				CommonUtil.putStacktraceToLog(log, e);
				throw new ErrorMessageException(e.getMessage());
			}
		});
		List<Map> ar = res.stream().map(entity -> entityToMap(entity))
				.collect(Collectors.toList());
		return WebUtil.setFetchResult(ar, 0, 0, res.size());
	}
```
`setupQueryCriteria(cb, data);`で、検索条件が、Queryに変換される。
検索された行単位のデータは、entityToMapで、Mapに変換される。

[CustomerService.java](https://gist.github.com/mikeshimura/a02fa7fbc5489d5ecf8c)の行番号 206-212
```Java
	private Map entityToMap(Customer entity) {
		Map map = BeanUtil.copyBeanToNewMap(
				entity,
				include("cusCd", "name", "addr", "bldg", "cusConSec",
						"cusConName", "tel", "salesAmount", "id", "versionNo"));
		return map;
	}
```

なお、日付型、Timestamp型、Time型の場合は、Formatを指定する必要があります。
```Java
		Map map = BeanUtil.copyBeanToNewMap(
				newEntity,
				include("id", "currenceCode", "startDate", "rate", "rateUsd",
						"versionNo").dateConverter("yyyy/MM/dd", "startDate"))
```
dateConverter、timestampConverter、timeConverterがあります。

`return WebUtil.setFetchResult(ar, 0, 0, res.size());`で、Clientに送られるJsonの基になるHashMapが作られます。  
##更新ボタンが押された時（新規追加時）##
"operationType"　に　"add"が設定されて来ますので、検索ボタンが押された時と同様のFlowを通り、insertProcが呼ばれます。

[CustomerService.java](https://gist.github.com/mikeshimura/a02fa7fbc5489d5ecf8c)の行番号 156-172
```Java
	private HashMap insertProc(HashMap params, HttpServletRequest request,
			Session session, Login login) throws Exception {
		DBFluteUtil.setUserProcessToAccessContext(login.getLoginId(),
				"customer:insert");
		Map newLogin = (Map) params.get("data");
		Customer entity = null;
		try {
			entity = BeanUtil.copyMapToNewBean(newLogin, Customer.class);
		} catch (Exception e) {
			DBFluteUtil.mapToNewBeanExceptionAnalyze(e);
		}
		if (dupCheck(entity)) {
			throw new ErrorMessageException("このCustomer Codeは既に使用されています。");
		}
		customerBhv.insert(entity);
		return WebUtil.setSingleFetchResult(entityToMap(entity));
	}
```
dupCheck(entity)で、cusCdが既に存在するかチェックされます。
[CustomerService.java](https://gist.github.com/mikeshimura/a02fa7fbc5489d5ecf8c)の行番号 174-180
```Java
	private boolean dupCheck(Customer entity) {
		ListResultBean<Customer> selectList = customerBhv.selectList(cb -> {
			cb.query().setCusCd_Equal(entity.getCusCd());
			cb.query().setDelFlag_Equal(0);
		});
		return (selectList.size() > 0);
	}
```
なお返されるレコードが１件だけだので、`WebUtil.setSingleFetchResult`が呼ばれます。
##更新ボタンが押された時（更新時）##
"operationType"　に　"update"が設定されて来ますので、検索ボタンが押された時と同様のFlowを通り、updateProcが呼ばれます。

[CustomerService.java](https://gist.github.com/mikeshimura/a02fa7fbc5489d5ecf8c)の行番号 132-154
```Java
	private HashMap updateProc(HashMap params, HttpServletRequest request,
			Session session, Login emp) throws Exception {
		DBFluteUtil.setUserProcessToAccessContext(emp.getLoginId(),
				"customer:update");
		Map updateInput = (Map) params.get("data");
		Customer upd = null;
		try {
			upd = BeanUtil.copyMapToNewBean(updateInput, Customer.class);
		} catch (Exception e) {
			DBFluteUtil.mapToNewBeanExceptionAnalyze(e);
		}
		OptionalEntity<Customer> oldOpt = customerBhv.selectByPK(upd.getId());
		if (!oldOpt.isPresent()) {
			throw new ErrorMessageException("Login id="
					+ String.valueOf(upd.getId()) + " が見つかりません");
		}
		Customer old = oldOpt.get();
		if (!upd.getCusCd().equals(old.getCusCd()) && dupCheck(upd)) {
			throw new ErrorMessageException("この Customer Codeは既に使用されています。");
		}
		customerBhv.update(upd);
		return WebUtil.setSingleFetchResult(entityToMap(upd));
	}
```
`if (!upd.getCusCd().equals(old.getCusCd()) && dupCheck(upd)) `により、CusCdが変更された場合のみ、dupCheckされます。

##削除ボタンが押された時##
"operationType"　に　"update"が設定されて来ますので、検索ボタンが押された時と同様のFlowを通り、deleteProcが呼ばれます。

[CustomerService.java](https://gist.github.com/mikeshimura/a02fa7fbc5489d5ecf8c)の行番号 104-118
```Java
	private HashMap deleteProc(HashMap params, HttpServletRequest request,
			Session session, Login emp) {
		DBFluteUtil.setUserProcessToAccessContext(emp.getLoginId(),
				"customer:delete");
		BigDecimal bid = (BigDecimal) params.get("data");
		Integer id = bid.intValue();
		final OptionalEntity<Customer> del = customerBhv.selectByPK(id);
		if (!del.isPresent()) {
			throw new ErrorMessageException("id=" + String.valueOf(id)
					+ " が見つかりません");
		}
		del.get().setDelFlag(getDelFlagMaxValue(del.get()) + 1);
		customerBhv.update(del.get());
		return WebUtil.setSingleFetchResult(entityToMap(del.get()));
	}
```
getDelFlagMaxValueで、　delFlagの現存の最大値を取得します。

[CustomerService.java](https://gist.github.com/mikeshimura/a02fa7fbc5489d5ecf8c)の行番号 120-130
```Java
	private int getDelFlagMaxValue(Customer customer) {
		ListResultBean<Customer> list = customerBhv.selectList(cb -> {
			cb.query().setCusCd_Equal(customer.getCusCd());
			cb.query().addOrderBy_DelFlag_Desc();
			cb.fetchFirst(1);
		});
		if (list.size() == 0) {
			return 1;
		}
		return list.get(0).getDelFlag();
	}
```