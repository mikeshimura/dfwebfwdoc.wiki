#Javaの自動生成#


##画面表示設定##
この部分は自動生成では無く、下記の様に　Copyして一部修正となります。

[IndexRouter.java](https://gist.github.com/mikeshimura/bd318c24c2904cdca952)
```Java
	@GET
	@Path("testtable")
	@Produces("text/html;charset=UTF-8")
	public String testtable(@Context HttpServletRequest request, @Context HttpServletResponse response)
			throws Exception {
		return screenSecurityUtil.generateAuthorizedScreen(request, response, "TEST TABLE 管理",
				new String[] { "/js/$c.js", "/js/$v.js", "/js/testtable.js", "/js/_cjsx.js", "/js/testtablejsx.js" },
				new String[] { "/js/lib/fluxxor.js", "/js/lib/react.js", "/js/lib/react-bootstrap.js",
						"/js/lib/jquery-1.11.1.js", "/js/lib/lodash.js" },
				new String[] { "/css/bootstrap.css", "/css/main.css" }, new String[] {});
	}
```
これを９１行目の下当たりに追加します。
なおTESTするのであれば、Menuがlocalhost:8080 であれば、LOGIN後　localhost:8080/testtableにアクセスすれば、閲覧可能です。
##Ajax処理##
[AjaxRouter.java](https://gist.github.com/mikeshimura/d46727c1423a84abe650)
```Java
	@POST
	@Path("testtable")
	@Produces("application/json;charset=UTF-8")
	public String testtable(String str, @Context HttpServletRequest request,
			@Context HttpServletResponse response) throws Exception {
		AjaxUtil ajaxUtil=injector.getInstance(AjaxUtil.class);
		return ajaxUtil.invoke(str, request, response,"execute",
				TestTableService.class);
	}
```
これを７４行目の下当たりに追加します。
##TestTableService.javaの自動生成##
Frontendプログラムの自動生成を参考に、Template「javacrud1」を選びます。  
タブ機能画面は同じ「javacrud1」、「javacrudin」を選ぶとインライン機能画面となります。  
DB欄からTableは、そのまま変更なしです。  
必要なParameterは、P1 Packageなので、 P1にPackageここでは「godbfexam」を入力します。   
実行を押すと、TestTableService.javaが自動生成されます。  
[自動生成されたTestTableService.java](https://gist.github.com/mikeshimura/377a9d0bda14e8a96705)  
これを修正した[出来上がりTestTableService.java](https://gist.github.com/mikeshimura/60dd10865f0117432dfa)  
Diffをとると、下記の通り９行の修正のみです
```Diff
@@ -17,6 +17,7 @@
 import com.google.inject.Inject;
 import com.mssoftech.web.exception.ErrorMessageException;
 import com.mssoftech.web.util.CommonUtil;
+import com.mssoftech.web.util.ConvUtil;
 import com.mssoftech.web.util.DBFluteUtil;
 import com.mssoftech.web.util.WebUtil;
 import dbfexample.dbflute.cbean.TestTableCB;
 @@ -76,6 +77,7 @@ private HashMap deleteProc(HashMap params, HttpServletRequest request,
 	private int getDelFlagMaxValue(TestTable testTable) {
 		ListResultBean<TestTable> list = testTableBhv.selectList(cb -> {
 			//Unique Condition
+			cb.query().setTestId_Equal(testTable.getTestId());
 			cb.query().addOrderBy_DelFlag_Desc();
 			cb.fetchFirst(1);
 		});
 @@ -103,8 +105,8 @@ private HashMap updateProc(HashMap params, HttpServletRequest request,
 		}
 		TestTable old = oldOpt.get();
 		//Replace true to check key change
-		if ( true && dupCheck(upd)) {
-			throw new ErrorMessageException("この XXXXは既に使用されています。");
+		if (!upd.getTestId().equals(old.getTestId()) && dupCheck(upd)) {
+			throw new ErrorMessageException("この TestIdは既に使用されています。");
 		}
 		testTableBhv.update(upd);
 		return WebUtil.setSingleFetchResult(entityToMap(upd));
 @@ -122,7 +124,7 @@ private HashMap insertProc(HashMap params, HttpServletRequest request,
 			DBFluteUtil.mapToNewBeanExceptionAnalyze(e);
 		}
 		if (dupCheck(entity)) {
-			throw new ErrorMessageException("このXXXXは既に使用されています。");
+			throw new ErrorMessageException("このTestIdは既に使用されています。");
 		}
 		testTableBhv.insert(entity);
 		return WebUtil.setSingleFetchResult(entityToMap(entity));
 @@ -131,6 +133,7 @@ private HashMap insertProc(HashMap params, HttpServletRequest request,
 	private boolean dupCheck(TestTable entity) {
 		ListResultBean<TestTable> selectList = testTableBhv.selectList(cb -> {
 			//Unique Condition
+			cb.query().setTestId_Equal(entity.getTestId());
 			cb.query().setDelFlag_Equal(0);
 		});
 		return (selectList.size() > 0);
 @@ -145,6 +148,7 @@ private HashMap fetchProc(HashMap params, HttpServletRequest request,
 		ListResultBean<TestTable> res = testTableBhv.selectList(cb -> {
 			cb.query().setDelFlag_Equal(0);
 			//addOrderBy
+			cb.query().addOrderBy_TestId_Asc();
 			cb.paging(maxRecord, 1);
 
 			try {
 @@ -164,6 +168,8 @@ private Map entityToMap(TestTable entity) {
 		Map map = BeanUtil.copyBeanToNewMap(
 				entity,
 				include("testId","testDate","testTimestamp","testNbr","id","versionNo"));
+		ConvUtil.dateConverter(map,"yyyy/MM/dd","testDate");
+		ConvUtil.datetimeConverter(map,"yyyy/MM/dd hh:mm:ss","testTimestamp");
 		return map;
 	}
```