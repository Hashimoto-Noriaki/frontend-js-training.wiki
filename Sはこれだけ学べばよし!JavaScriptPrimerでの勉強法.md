# 概要

Reactをやる前にまずはJavaScriptから学習しようと思い、以下のサイトで学んだ。
Udemyとかの写経だけだとアウトプットが足りずに身につかないので、
まずはTodoリストから作成してみることにした。

# この資料をやってみて

https://jsprimer.net/use-case/todoapp/

https://read-engineer.com/2020/12/01/javascript/

# 最初に

全部載せることはしないので一部のアウトプットだけ記載していきます。
***基本プログラミング言語を習得の1番近道はTodoリストを作る***といいです。
***CRUDの実装***ですね。僕もLaravelでやっても成果は出ました。

この記事では最初にインプット、後半はアウトプットを書いていきます。
メモ形式になっていくのでご了承ください。

# 学ぶべき知識

学ぶべき知識は以下のように学びます。

- 変数、配列、条件分岐、ループ処理 (プログラミング言語全般の基礎部分)
- クラス、オブジェクト
- 関数
- thisの取り扱い
- 例外処理
- 非同期処理 (Promise, async/await)
- 配列操作 (map, filterなど)
- ECMAモジュール

> 引用　https://read-engineer.com/2020/12/01/javascript/
> 

### インプットは簡単にしてアウトプット重視

これ***自分の経験からですが、いくらアウトプット重視の学習をしないと身につかない***です。

### 変数宣言キーワード

`const`、`let`、`var`がありますが、以下のことを知っていると良さそうです。

- ***constは、再代入できない変数を宣言***できる
- ***letは、再代入ができる変数を宣言できる***
- ***varは、再代入ができる変数を宣言できるが、いくつかの問題がある***
- ***変数の名前（識別子）には利用できる名前のルールがある***

https://jsprimer.net/basic/variables/

### 関数と宣言

関数を定義するためにfunction使い、 functionからはじまる文は関数宣言といいます。

https://jsprimer.net/basic/function-declaration/

### アロー関数

https://jsprimer.net/basic/function-declaration/

### コールバック関数

https://jsprimer.net/basic/function-declaration/

### メソッド

https://jsprimer.net/basic/function-declaration/

### 条件分岐

https://jsprimer.net/basic/condition/

### ループと反復処理

https://jsprimer.net/basic/loop/

### オブジェクト

https://jsprimer.net/basic/object/

### 配列

https://jsprimer.net/basic/array/

### 関数とthis

https://jsprimer.net/basic/function-this/

### クラス

https://jsprimer.net/basic/class/

### 例外処理

https://jsprimer.net/basic/error-try-catch/

### 非同期処理

https://jsprimer.net/basic/async/

### ECMAモジュールとEcmaScript

https://jsprimer.net/basic/module/

https://jsprimer.net/basic/ecmascript/

# Todoリスト作成

***1番力を入れるべきとこ***です。ここで簡単なJavaScriptのアプリ作成をしてみましょう。

1.***エントリーポイントtodoappという名前のプロジェクトディレクトリを作成***し`src/App.jsファイルを作成`し、次のような内容のJavaScriptモジュールとします。 App.jsはAppというクラスを名前つきエクスポートしているモジュールです。 また、Appクラスのコンストラクタにはコンソールログを出力するコードを確認用に書いておきます。

```
// ファイルが読み込まれたときにメッセージをコンソールに表示する
console.log("App.js: loaded");

// Appという名前のクラスを定義する
export class App {
    // コンストラクタメソッドは、クラスのインスタンスが作成されたときに呼び出される
    constructor() {
        // Appクラスのインスタンスが初期化されたときにメッセージをコンソールに表示する
        console.log("App initialized");
    }
}

```

```
import { App } from "./src/App.js"; //src/App.jsからインポート
const app = new App();
//App.jsからAppクラスをインポートしてインスタンス化

```

```
<!DOCTYPE html>
<html lang="ja">
  <head>
    <meta charset="utf-8" />
    <title>Todo App</title>
  </head>
  <body>
    <h1>Todo App</h1>
    <script type="module" src="index.js"></script>
  </body>
</html>

```

詳しくはここから。

https://jsprimer.net/use-case/todoapp/entrypoint/

# アプリの構成要素

Todoアプリには以下のような記述をしていきます。

```
Todoアイテムを追加する
Todoアイテムを更新する
Todoアイテムを削除する
Todoアイテム数（合計）の表示

```

HTMLとCSSで見た目も作っていきます。

https://jsprimer.net/use-case/todoapp/app-structure/

# Todoアイテムの追加を実装する

- ***Todoアイテムの追加***

https://jsprimer.net/use-case/todoapp/form-event/

# イベントとモデル

https://jsprimer.net/use-case/todoapp/event-model/

# Todoアイテムの更新と削除を実装

https://jsprimer.net/use-case/todoapp/update-delete/

# Todoアプリのリファクタリング

https://jsprimer.net/use-case/todoapp/final/

# TypeScriptもあります‼︎

https://read-engineer.com/2020/12/21/typescript/#index_id12