2022年11月4日投稿
# DOMとは
HTMLなどを木のような構造にしたもの


# 仮想DOM
JSのオブジェクトで仮想的に作られたDOMです。

https://zenn.dev/furum/articles/4adf46d19d3051

# モジュールパンドラーとトランスパイラー
```モジュールパンドラー```は***複数のjs(css/image)ファイルを１つにまとめた***ものです。
```トランスパイラー```は***新しいJSの書き方を新しい書き方に変えてくれます***。

# SPA
Single Page ApplicationのことでモダンJSはSPAが基本で、HTMLは1つのみで、
JSで画面を書き換えます。

# JS動かす

下のコードがあればJSとHTMLで連携ができています。
```index.html
<script src="src/index.js"></script>
```
まずが```var```を使っていきます。
```js
var var1 = "Var変数";
console.log(var1);
```
var変数の上書き
```js
var var1 = "Var変数";
console.log(var1);

//var変数上書き
var1 = "var変数変更";
console.log(var1);
```
var変数は再生宣言できます。
```js
var var1 = "Var変数";
console.log(var1);

//var変数上書き
var1 = "var変数変更";
console.log(var1);

//var変数際宣言
var var1 = "var変数際宣言";
console.log(var1);
```

何回も再宣言していると開発でごちゃごちゃになるのでlet,constができました。

### const
***constは上書きも再宣言もできません***。
下記はエラーが出ます！

```js
const var2 = "const変数";
console.log(var2);

const var2 = "const上書き";
console.log(var2);
```
この時点で***SyntaxError***が出ます。


### let
let構文を見ていきます。
```letは再宣言はできず```、上書きされそうな場合はletを使います。

```js
let var3 = "letを使う";
console.log(var3);

var3 = "let上書き";
console.log(var3);
```

オブジェクトの定義です。***constで定義したオブジェクトはプロパティで変える***ことができます。

```js
const var4 = {
  name: "メッシ",
  score: 30
};

console.log(var4);

//{name: "メッシ", score: 30}
//name: "メッシ"
//score: 30
```


```js
const var4 = {
  name: "メッシ",
  score: 30
};

var4.name = "ロナウド";
console.log(var4);

//{name: "ロナウド", score: 30}
//name: "ロナウド"
//score: 30
```
constでは配列はプロパティの変更ができます。

```js
const var5 = ["犬", "猫"];
var5[0] = "猿";
var5.push("ゴリラ");
console.log(var5);

//["猿", "猫", "ゴリラ"]
//0: "猿"
//1: "猫"
//2: "ゴリラ"
```
Reactなどはconstを使っていきます。


以上です。
基本中の基本ですので抑えてください。

# 資料

https://www.udemy.com/course/modern_javascipt_react_beginner/





