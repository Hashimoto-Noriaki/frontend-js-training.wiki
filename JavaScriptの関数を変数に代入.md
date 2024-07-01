# # 関数を変数に代入

JavaScriptは関数を変数に代入することができます。

```
const count_plus = function (number) {   //無名関数
  const result = number + 100; //constでresultを定義して100をnumberに足す
  return result;
};

const result = count_plus(200); //resultにcount_plus(200)を定義して100をたす
console.log(result);  //実行

```

devtoolで300と出力されます。

```
const count_plus = function (number) {
  const result = number + 100;
  return result;
};

const count_plus_func = count_plus;//変数名を変える
console.log(count_plus_func);//実行

const result = count_plus_func(200);　//resultにcount_plus_funcを代入
console.log(result);　//実行

```

devtoolsで実行すると

```
ƒ (number) {
  const result = number + 100;
  return result;
}
 300　　 //resultがcount_plus_func(200)でnumber + 100で100が足される

```

と出力

# 参考資料

https://qiita.com/nekoneko-wanwan/items/f6979f687246ba089a35