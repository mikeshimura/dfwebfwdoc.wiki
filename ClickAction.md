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
正常に処理された場合は、RCD　Storeは、自分のrcd.customerに必要なデータを保存して、change イベントを発行する。  
これが、Mixinにより、state.rcd.customerにCopyされる。 
RCD　Storeは、rcdComplete_customerイベントを発行するので、下記 Codeで、state.customerに更新されたデータを設定する。


customer.coffee 行番号　83-92

	$w.rcdStore.on("rcdComplete_customer", ->
	  rcdTemp=_.cloneDeep($w.app.state.rcd.customer)
	  temp={
	    customer:$w.app.state.customer
	  }
	  temp.customer.rcds=rcdTemp.rcds
	  temp.customer_form=rcdTemp.rcd
	  temp.customer.selRow=rcdTemp.selRow
	  $w.app.setState(temp) 
	)

更新結果により、画面が再描画され検索結果が表示される。  
##更新ボタンが押された時##
検索ボタンと同様のメカニズムで$w.customer_formUpadteが呼ばれる。  

customer.coffee 行番号　36-37

	$w.customer_formUpdate = () ->
	  $w.flux.actions.$c_rcd_update($w.app.state.customer,$w.app.state.customer_form,"customer")

$w.flux.actions.$c_rcd_update　actionが呼ばれる。
例えば 下記データがServerに送られる。



もし、処理でエラーが検出された場合は下記データが、Serverから戻って来る。  
status　がマイナスなので、データの内容が、COMMON Store経由でダイアログに自動表示される。

正常に処理された場合は下記の様なデータが Serverから戻って来る。


