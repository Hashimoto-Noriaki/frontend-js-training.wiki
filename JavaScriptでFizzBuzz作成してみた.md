
# FizzBuzzとは

プログラミングの問題（課題）のことです。
プログラミング力を図るものです。
下の記事に説明があります。

https://wa3.i-3-i.info/word18535.html

# FozzBuzz作成

以下を出力させます。

1. ***1から1000までJavaScriptで出力させてください。***
2. ***そして３の倍数がFizz,5の倍数がBuZZを出力させてください。***

```
function fizzbuzz() {
  for (i = 1; i <= 1000; i++) {
    if (i % 3 === 0 && i % 5 !== 0) {
      console.log("Fizz");
    } else if (i % 3 !== 0 && i % 5 === 0) {
      console.log("Buzz");
    } else if (i % 3 === 0 && i % 5 === 0) {
      console.log("FizzBuzz");
    } else {
      console.log(i);
    }
  }
}
fizzbuzz();

```

```
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Document</title>
  </head>
  <body>
    JSの動作確認用 ※ main.jsにJavaScriptの処理を書き込んでください
    ①このindex.htmlからmain.jsを読み込むように記述してsください。
    ・動作確認はgoogle chromeの検証ツールを使ってください。
    <script src="./js/main.js"></script>
  </body>
</html>

```

これでdevtoolsを立ち上げてみると上のような挙動になりました。
みなさんも一度FizzBuzzを作ってみてください。

⚫︎参考資料
https://qiita.com/kiubu/items/24cf3abf019028708d42