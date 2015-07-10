#Validation処理の概要#

[Really Simple Validation　Available Validation Rules](http://www.benjaminkeen.com/open-source-projects/smaller-projects/really-simple-validation-js/really-simple-validation-standalone-version/#available_validation_rules)を参考にして下さい。

##必須指定の例##

[index.coffee](https://gist.github.com/mikeshimura/8f2066adced0f904bea7) の行番号 66-77
```CoffeeScript
rules = []
rules.push("required,loginId,loginIdは必須項目です");  
rules.push("required,password,psswordは必須項目です");  
$w.actions = {
  loginClick:(loginForm) ->
    res = $v.validate(loginForm,rules)
    if res.length > 0
      this.dispatch($c.constants.$C_ALERT_SHOW,res)
      return
    this.dispatch($c.constants.$C_LOADING)
    $c.ajaxPostJson("/ajax/loginauth",loginForm,"application/json",
      $c.ajaxCallback.bind(this,loginForm,$w.constants.$W_LOGIN_SUCCESS))
```
上記の様に、rulesを先ず定義し、`res = $v.validate(loginForm,rules)`と呼びます。
エラーの場合は、resにエラーメッセージがかえされますので、`this.dispatch($c.constants.$C_ALERT_SHOW,res)`　で、すべてのエラーをダイアログに表示します。  

##パスワードなどの複数項目の一致検出および固有のFunctionの例##
[user.coffee](https://gist.github.com/mikeshimura/254e96b656d1df9cc8e0)の行番号 41-57
```CoffeeScript
  if form.id==""
    rules = []
    rules.push("required,loginId,Login IDは必須項目です"); 
    rules.push("required,name,氏名は必須項目です"); 
    rules.push("required,password,パスワードは必須項目です");  
    rules.push("required,passwordcfm,パスワード（確認）は必須項目です");  
    rules.push("same_as,password,passwordcfm,パスワードとパスワード（確認）が一致しません");  
    res = $v.validate(form,rules)
  else
    rules = []
    rules.push("required,loginId,Login IDは必須項目です"); 
    rules.push("required,name,氏名は必須項目です"); 
    rules.push("function,$w.formUpdateCheck")
    res = $v.validate(form,rules)
  if res.length > 0
    $w.flux.actions.$c_alertShow(res)
    return
```
[user.coffee](https://gist.github.com/mikeshimura/254e96b656d1df9cc8e0)の行番号 66-70
```CoffeeScript
$w.formUpdateCheck = (form) ->
  if form.password>"" || form.passwordcfm>""
    if form.password != form.passwordcfm
      return [["", "パスワードとパスワード（確認）が一致しません"]]
  return ""
```