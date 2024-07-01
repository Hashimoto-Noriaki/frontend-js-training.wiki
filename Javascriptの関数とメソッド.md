# 関数とは

関数はデータを受け取ったりして一連の処理をまとめたものです。
引数とは関数実行時に渡す値のことです。
英語で`function`と呼びます。

# 関数の使い方

１番上の行のcount_plus100が関数名、numberが引数名です。

```

//関数を定義
function count_plus100(number) {
  const result = number + 100;　#処理の記述
  return result;
}

//関数を実行
const number = 900;
const result = count_plus100(number);
console.log(result);　　//1000と出力

```

numberという引数900に100が足されて1000です。

# 関数の戻り値

ポイントはreturnをしないとundefined(未定義)と出てきてしまうことです。
returnして呼び出し元に戻します。

```
function count_plus100(number) {
  return  number + 100; //returnがないと未定義と出てきてしまう
}
const number = 900;
const result = count_plus100(number);
console.log(result);  //1000と出力

```

# 関数に引数がない場合は？

Javascriptで引数がない時はどうなるのでしょうか。
check_messasgeという引数がない状態です。
その場合ポイントは`()が必要`ということです。
***check_messasge()のように（）をつけます。***
functionの後にcheck_messasge()で関数を定義して
その後にcheck_messasge();で関数を実行します。

```
function check_messasge() {
  const check = 'チェック';
  alert(check);
}

check_messasge();

```

check_messasge();で関数を実行後、devtoolsでチェックと出てくるはずです。

# 参考資料

https://www.javadrive.jp/javascript/function/index2.html

https://wp-p.info/tpl_rep.php?cat=js-biginner&fl=r14

投稿日 2021年11月24日