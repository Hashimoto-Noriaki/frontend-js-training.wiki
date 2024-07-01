# コールバック関数

JavaScriptでは頻繁に使われ、
違う関数を呼び出してもらい引数として渡される関数です。

```
function threetimes(fn) {  //3回関数をする処理
  fn(); //引数の処理を実行
  fn();
  fn();
}

threetimes(function () {
  console.log('コールバック関数');
});

```

「コールバック関数」が３つdevtoolsのconsoleの中に表示されます。

書き方を変えてみましょう

```
function threetimes(fn) {
  //3回関数をする処理
  fn(); //引数の処理を実行
  fn();
  fn();
}

const callfunction = function () { //constでcallfunction を定義
  console.log('コールバック関数');
};

threetimes(callfunction); //コールバック関数で呼びだす　　　　　　//threetimesの引数は関数

```

これでも同じように「コールバック関数」が３つdevtoolsのconsoleの中に表示されます。

# もう少し解説

callbackという引数に他の関数が渡ってきます。

```
function print(callBack) {
  const result = callBack(); //();は関数として実行
  console.log(result);
}

function fn(number) {
  return number * 5;
}

print(fn); //コールバック関数

//NaN

```

`print() メソッド`は、画面に文字列を表示させる現在のWebページを印刷するためのダイアログを表示するメソッドです。

```
function print(callBack) {
  const result = callBack(); //();は関数として実行
  console.log(result);
}

function fn(number = 3) {
  return number * 5;
}

print(fn); //コールバック関数
//15

```

consoleを使ってcallBackの中身を確認していきます。

```
function print(callBack) {
  console.log(callBack);
  const result = callBack(); //();は関数として実行
  console.log(result);
}

function fn(number = 3) {
  return number * 5;
}

print(fn); //コールバック関数

//ƒ fn(number = 3) {
//  return number * 5;
//}

//15

```

```
function print(callBack) {
  const result = callBack(4); //();は関数として実行
  //const result = 4; //=4のイメージ
  console.log(result);
}

function fn(number = 3) {
  return number * 5;
}

print(fn); //コールバック関数
//20

```

# debuggerを使う

`debugger`を使ってコードの中身を見たり、エラーを特定する時に使います。
Rubyならbinding.pry,PHPならddですね。
今回はコールバック関数の記事なので軽くにしておきます。

```
function print(fn) {
  //const result = callBack(4); //();は関数として実行
  const result = 4; //=4のイメージ
  console.log(result);
}

function fn(number = 3) {
  return number * 5;
}

debugger; //この辺に入れる
print(fn); //コールバック関数

```

# 資料

https://www.udemy.com/course/react-complete-guide/

https://magazine.techacademy.jp/magazine/34882#1

投稿日 2021年12月01日