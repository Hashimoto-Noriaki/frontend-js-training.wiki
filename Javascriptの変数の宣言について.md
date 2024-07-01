# 変数とは

***値に名前をつける名札とイメージ***してください。
名札に文字や数字を書いたりしてわかりやすくします。

※JavascriptをJSと呼ぶことにします。

# 変数の宣言について

JSは変数を使うときに宣言をします。そのために下の3つを使います。

・`let`再代入ができる

・`const`再代入ができない

・`var`再代入ができる

※最近だとvarよりもletやconstの方が使うことが多いみたいです。
これだけだとわからないと思うので説明を続けていきます。

# スコープについて

●***グローバルスコープ***
どこからでもアクセスできるようになり

●***ローカルスコープ***
アクセス制限があります。例えば関数やブロックなどです。

# ブロックとは

***ブロックは{}で囲まれたコードです。***
if文、for文、while文、繰り返し文などと使うみたいです。

```
const number = 10;
{
  const score = 150;
  console.log(number);
  console.log(score);
}

console.log(number);
console.log(score);//エラーはここで起きています。

```

***エラーの箇所はdevtoolのsourcesを確認***すればわかるかと思います。
https://knowledge.sakura.ad.jp/27872/

実行結果は

```

10
main.js:5 150
main.js:8 10
main.js:9 Uncaught ReferenceError: score is not defined
    at main.js:9

```

ブロック外のconsole.log(score);は定義できないためエラーが出ています。
***ブロックスコープはletとconstがブロック内で定義された時、
ブロック外で値を参照できないのが注意点です。***
ブロック外で定義された場合はブロック内、外の両方で参照できます。

⚫︎参考資料
https://techacademy.jp/magazine/5290https://qiita.com/Ken-768/items/7f41512ec045041b102ehttps://qiita.com/tadnakam/items/b7909a24c7880730f952

投稿日 2021年11月20日