#画面データ入力処理処理の概要#

##Formにデータ入力・変更された例##
customer_formのcusCdが変更された場合　　

customerjsx.js　行番号　218-220
```JavaScript
<b.Input type="text" value={this.state.customer_form.cusCd}
  name="customer_form#cusCd" onChange={$w.handleChange}
  style={{height:24,fontSize:12,width:"100%"}}/>
```
変更されると、onChageイベントが発生するので、$w.handleChangeが呼ばれる。  

customer.coffee 行番号　3-4
```JavaScript
$w.handleChange = (e) ->
  $c.handleChange($w.app,e.target.name,e.target.value);
```
実際の処理は、$c.handleChangeに委譲されている。  
name属性の　customer_form#cusCd　により、stateのcustomer_form:cusCdに変更後のデータが入れられる。  
SetStateで設定するので、データ変更後、すべての画面が再描画（実際は、Virtual Dom機能で変更があったもののみですが、概念的にはすべて再描画)される。  
再描画時、`value={this.state.customer_form.cusCd}`となっているので、変更後のデータが設定される。  
