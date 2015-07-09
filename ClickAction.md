#ボタンクリック処理の概要#

##検索ボタンが押された時##
customerjsx.js　行番号 119-120

    <b.Button bsSize="xsmall" bsStyle="primary" onClick={$w.handleClick}
      name="btncustomer_Search" style={{width:60,marginLeft:10}}>検索</b.Button>

変更されると、onClickイベントが発生するので、$w.handleClickが呼ばれる。

customer.coffee 行番号　6-18

    $w.handleClick = (e) ->
      name=e.target.name
      この間省略
      if name == "btncustomer_Search"
        $w.customer_formSearch()

$w.customer_formSearchが呼ばれる。

customer.coffee 行番号　32-35

    $w.customer_formSearch = () ->
      criteria=$c.createCriteria($w.app.state.customer_search,["cusCd","name"])
      maxRecord=$w.app.state.customer_search.maxRecord
      $w.flux.actions.$c_rcd_fetch($w.app.state.customer,$w.app.state.customer_form,"customer",criteria,maxRecord)

criteriaに検索条件が設定される。  
maxRecordに、最大検索行が設定される。  
これらを、Parameterに $w.flux.actions.$c_rcd_fetch　actionが呼ばれる。
例えば 検索条件に「先頭」「C1」だと、下記データがServerに送られる。


    {
    	"operationType":"fetch",
    	"data":{
    		"criteria":[
    			{"fieldName":"cusCd","operator":"starts with","start":"C1","end":""},
    			{"fieldName":"name","operator":"starts with","start":"","end":""}
    		],
    		"maxRecord":"300"
    	}
    }

ServerのURLは、　stateのcustomer url `url:"/ajax/customer"`で、設定されている。  
なお、ChromeのDeveloper Toolsで見るのがお勧めです。 React用拡張もあります。  

検索結果は、下記の様なデータでServerから送られて来ます。（正常処理の場合）  

    {
    	"response":{
    		"startRow":0,
    		"data":[
    			{"name":"志村商事（株）","id":9,"cusCd":"C12111","versionNo":17,"cusConSec":"営業部","cusConName":"志村啓","salesAmount":1250000,"addr":"三鷹市下連雀５－５－１","bldg":"志村ビル","tel":"0422-44-2233"},
    			{"name":"本村建設工業有限会社","id":10,"cusCd":"C12222","versionNo":17,"cusConSec":"購買部","cusConName":"本村様","salesAmount":20000000,"addr":"杉並区天沼５-３-８","bldg":"本村ビル","tel":"03-5555-2121"},
    		],
    		"endRow":6,
    		"totalRows":7,
    		"status":0
      }
    }

statusがマイナスはエラーを表す。
