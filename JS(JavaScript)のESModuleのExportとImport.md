# ES Moduleとは

***JSのファイルから別のJSファイルを読み込む仕組み***のことです。

まずは
ES Moduleを使うためには下のように`"module"を記述`します。
Reactだとこのような記述は不要です。

```
//省略
<script type="module" src="main.js"></script>
//省略

```

# importとexportを使う

***exportはデータを外部に渡してimportはデータを内部に持って***きます。

```
export const hello = () => {
  console.log("こんにちは!");
};

```

```
import { hello } from "./module.js";
hello(); //hello実行

```

これで***こんにちはと出力***されます。
次にUserも取り込んでみます。

```
export const hello = () => {
  console.log("こんにちは!");
};

class User {
  constructor(name) {
    this.name = name;
  }
  hello() {
    console.log(this.name);
  }
}

export { User };

```

```
import { hello, User } from "./module.js";
hello(); //hello実行
const user = new User("大谷選手");
user.hello();

//こんにちは
//大谷選手

```

次に***default export***を使います。

```
export const hello = () => {
  console.log("がんばれ");
};

const baseBall = () => {
  console.log("二刀流");
};
export default baseBall;

class User {
  constructor(name) {
    this.name = name;
  }
  hello() {
    console.log(this.name);
  }
}

export { User };

```

```
import { hello, User } from "./module.js";
import baseBall from "./module.js";
hello(); //hello実行
baseBall(); // baseBall実行
const user = new User("大谷選手");
user.hello();

//がんばれ
//二刀流
//大谷選手

```

⚫︎補足
default exportでは下のように1行で書くことも可能です。

```
import baseBall, { hello, User } from "./module.js";

```

# 資料

https://www.udemy.com/course/react-complete-guide/

https://www.codegrid.net/articles/2017-es-modules-1/