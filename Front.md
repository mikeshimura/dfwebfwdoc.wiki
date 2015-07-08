#Frontendの説明#
React.JSについては、Naoya Itoさんの、[React 概論](https://speakerdeck.com/player/5d360e2897764c7c8042d757ab2ee84f#) が分かり易いので、是非見て下さい。

Jqueryなどの様に、DOMを操作するのでなく、一番Top LevelのStateで状態をすべて管理し、子コンポーネントに必要な属性をPropとして渡す事により、非常にシンプルになります。

React自体は、View層のみで、Facebookでは[Flux](https://github.com/facebook/flux)という概念で情報が一方向のみ流れる様にして、副作用なくシンプルに伝達出来る様にしています。

今回は、この部分はFluxxorというライブラリを使用しました。

View層は、actionを発生するか、あるいは SetStateで、状態の変更が出来ます。
actionからは、複数の　dispatchは可能ですが、dispatchの中でdispatchは呼べません。

例えば、Ajaxの処理中に、Loadingの表示をする場合は、Loading状態にするDispatchをして、Ajaxを呼び出します。

Dispatch 引数の最初はConstantになっていますので、書き間違えを防止しています。
２つめ以降の引数が実際の引数として渡されます。

各画面は下記５つのFile（除くライブラリ）から出来ています。（Customer画面の例）リンクしてありますので、クリックして見て下さい。

[customerjsx.js](https://github.com/mikeshimura/go-dbflute-example/blob/master/static/jsx/customerinjsx.js) Reactのコンポーネントの作成すなわち画面作成とState、Propの管理

[customer.Coffee](https://github.com/mikeshimura/go-dbflute-example/blob/master/static/js/customer.coffee) Fluxxerコンポーネントの定義（Store）とViewからのAction（OnClick,OnChageイベント等）に基づく処理、その画面固有のdispatch処理等。

[_cjsx.js](https://github.com/mikeshimura/go-dbflute-example/blob/master/static/jsx/_cjsx.js) 共通画面コンポーネント

[$c.coffee](https://github.com/mikeshimura/go-dbflute-example/blob/master/static/js/%24c.coffee) 共通Store処理。共用Function等。

[$v.coffee](https://github.com/mikeshimura/go-dbflute-example/blob/master/static/js/%24v.coffee) 画面のValidation用 Function。（[Really Simple Validation](http://www.benjaminkeen.com/open-source-projects/smaller-projects/really-simple-validation-js/really-simple-validation-standalone-version/)を一部変更して使用）
