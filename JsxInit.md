#customerjsx.jsの初期化処理の概要#
##各種定数の定義##
行1-5

    var b = ReactBootstrap;
    $w.width=900;
    $w.height=800;
    $w.tableHeight=340;
    $w.tableColW={c1:60,c2:150,c3:180,c4:100,c5:80,c6:100,c7:100,c8:80,c9:50,c10:50}

$w.width、$w.heightは、画面のサイズを設定。$w.tableHeightは、一覧表示の高さ設定。  
$w.tableColWは、一覧表示の各Columnの幅を設定しています。
##Applicationの定義,StoreWatchMixinの定義、Blank Recordの定義##
行51－66

    $w.Application = React.createClass({
      mixins: [$w.FluxMixin, $w.StoreWatchMixin("PAGE","COMMON","RCD")],
      getInitialState: function() {
      $w.app = this;
      customer_blank={
          cusCd:"",
          name:"",
          addr:"",
          bldg:"",
          cusConSec:"",
          cusConName:"",
          tel:"",
          salesAmount:"",
          id:"",
          versionNo:"",
      };

使用するStoreのStoreWatchMixinを定義することで、`@emit "change"`を各Storeが実行された時点で自動的に　getStateFromFlux（185行）が呼ばれ、各Storeのdataが stateに反映される。  
`$w.app = this;` で　$w.appに$w.Applicationインスタンスを代入している。  
`customer_blank=` で、customer データの初期値を設定している。これを必要により、cloneDeepして使用する。  

##stateの定義##
行67-88

    return {
              user:$c.login.name,
              customer_search:{
                maxRecord:"300",

                cusCd:"starts with",
                cusCd_s:"",
                cusCd_e:"",
                name:"starts with",
                name_s:"",
                name_e:"",
              },
              customer:{
                url:"/ajax/customer",
                cw:$w.tableColW,
                totalW:$c.totalW($w.tableColW)+2,
                rcds:[],
                blank:_.cloneDeep(customer_blank),
                selRow:-1
              },
              customer_form:_.cloneDeep(customer_blank)
            };

customer_search　は、検索Formのデータ保存用  
customer　は、customer レコードに関するデータ保存用  
customer_form　は、customer の表示・入力Formのデータ保存用  
##Storeからchangeイベントで反映されるstete##
行90-99

    getStateFromFlux: function() {

      var pageStore = $w.flux.stores.PAGE;
      var commonStore = $w.flux.stores.COMMON;
      var rcdStore = $w.flux.stores.RCD;
      return {
        page: _.cloneDeep(pageStore.data),
        common:_.cloneDeep(commonStore.data),
        rcd:_.cloneDeep(rcdStore.data)
        };
    },

`@emit "change"`を各Storeが実行された時点で自動的に getStateFromFlux関数がよばれる。  
state の page,common,rcdに各Storeの dataの内容がCopyされる。  

##Applicationの描画処理##
行100-313
一部説明

行105-117

    <div className="container-fixed"
        style={{fontSize:12,border:1,borderStyle:"solid",
          width:$w.width,height:$w.height,backgroundColor: "#F0F0F0"}}>
    <b.Row className="darkBgLarge"
        style={{margin:0,height:40,lineHeight:"40px",verticalAlign: "middle"}}>
      <b.Col xs={5} style={{textAlign: "center"}}>CUSTOMER管理
      </b.Col>
      <b.Col xs={5} className="darkBgMid" style={{textAlign: "center"}}>
      {this.state.user}
      </b.Col>
      <b.Col xs={1} className="darkBgMid" >
      </b.Col>
       <b.Col xs={1} >
      <$c.Loader src="../static/img/ajax-loader.gif" isLoading={this.state.common.loading}/>
      </b.Col>
    </b.Row>
    <b.Row style={{margin:5}}>
    <b.Button bsSize="xsmall" bsStyle="primary" onClick={$w.handleClick}
      name="btncustomer_Search" style={{width:60,marginLeft:10}}>検索</b.Button>
    </b.Row>

jsxの表記で、javascriptの内容は　{} 内に記載する事で、評価・反映される。  
例えば、`{this.state.user}`で stateの内容を取得する。  
'<$c.Loader'  以降は、$c.Loader　コンポーネントの呼び出し(Serverに問い合わせ中 回転イメージを表示)。  
`isLoading=` により、$c.Loaderに、isLoading　Propとしてデータが連動される。  

行119-120

    <b.Button bsSize="xsmall" bsStyle="primary" onClick={$w.handleClick}
      name="btncustomer_Search" style={{width:60,marginLeft:10}}>検索</b.Button>

検索ボタンの定義。  
`onClick={$w.handleClick}`により、クリックされたら、$w.handleClick関数が呼ばれる。  

行127-129

    <$c.SelectOption options={$c.stringOption} style={{height:24,  fontSize:12}}
         name={"customer_search#cusCd"}
        defaultValue={this.state.customer_search.cusCd} onChange={$w.handleChange} />

ドロップダウンリストの定義。  
`options={$c.stringOption}`で、表示内容をPropに定義。  
`name={"customer_search#cusCd"}` で、Changeイベント発生時のstateの反映先を設定.  
`defaultValue={this.state.customer_search.cusCd}`で表示内容を設定。  

行174-193

    <div ref="customer_tableHead"
        style={{width:$w.width-20,height:20,overflowX:"hidden",overflowY:"hidden"}}>
    <b.Table bordered condensed className="wscrolltable" >
     <thead style={{width:this.state.customer.totalW,overflowX:"hidden",overflowY:"hidden"}}>
      <tr >
        <th style={{width:this.state.customer.cw.c1}}>cusCd</th>
        <th style={{width:this.state.customer.cw.c2}}>name</th>
        <th style={{width:this.state.customer.cw.c3}}>addr</th>
        <th style={{width:this.state.customer.cw.c4}}>bldg</th>
        <th style={{width:this.state.customer.cw.c5}}>cusConSec</th>
        <th style={{width:this.state.customer.cw.c6}}>cusConName</th>
        <th style={{width:this.state.customer.cw.c7}}>tel</th>
        <th style={{width:this.state.customer.cw.c8}}>salesAmount</th>
        <th style={{width:this.state.customer.cw.c9}}>id</th>
        <th style={{width:this.state.customer.cw.c10}}>versionNo</th>

      </tr>
    </thead>
    </b.Table>
    </div>


一覧表示テーブルのHeader行の定義  

行194-202

    <div ref="customer_tableBody"
      style={{width:$w.width-4,height:$w.tableHeight-22,overflowX:"scroll",overflowY:"scroll"}}>
    <div style={{width:this.state.customer.totalW,overflowX:"hidden",overflowY:"hidden"}}>
    <b.Table bordered condensed className="wscrolltable"
     onClick={$w.handleClick}>
    <$w.customerRows rcds={this.state.customer.rcds} cw={this.state.customer.cw}
        selRow={this.state.customer.selRow}/>
    </b.Table>
    </div>

一覧表示テーブルのBodyの定義
`<$w.customerRows` で、行単位のコンポーネントを呼び出している。
`selRow=`で、選択された行番号をPropに設定。  

行6-21

    $w.customerRows = React.createClass({

        render: function() {
            var rows = this.props.rcds.map(function(rcd, i){
            var bgcolor="";
            if (i==this.props.selRow)
              bgcolor="#d9edf7";
            else
              if (i%2 == 1)
                bgcolor="#F8F8F8";
              else
                bgcolor="#FFFFFF";
            return (
              <tr key={i} >
     <td id={"customer_row#cusCd#"+i}
                style={{width:this.props.cw.c1,backgroundColor:bgcolor,textAlign:"left"}}>{rcd.cusCd}</td>>

$w.customerRowsコンポーネントの定義の一部
`var rows = `で、描画した内容は、rows変数に入れられる。
bgcolorを選択行かそれ以外　および　偶数行か奇数行で予め設定して置く。  
`id={"customer_row#cusCd#"+i}` で各Columnにidを設定しておく事で、クリックされたらどこでクリックされたか判る。  

行44-48

    return (
      <tbody>
          {rows}
      </tbody>
    );

rows変数に入れられた、描画結果を反映する。

##一覧テーブルのHeader部分とBody部分の左右スクロール同期の為の設定##
行314-316

    componentDidMount: function() {
      $w.customer_onscroll();
    }

componentDidMountは、DOMが生成されると呼ばれる。  
