# JavaScriptとは

ブラウザを動かすためのプログラミング言語です。
将来性のある言語1,2位に入るほどです。

コードだけ出しておくのでJSを触ったことない人は色々動かしてみてください。

環境構築面倒な場合はこれを使ってください。

https://paiza.jp/

# JS入門

簡単な出力です。

```
pochi = 'ポチ';
console.log(pochi);
//ポチ

```

# 変数

変数を定義するときは`let`を使います。

```
let pochi = 'ポチ'; //letで定義
pochi = 'ピーコ'; //ピーコに書き換える
console.log(pochi);
//ピーコ

```

# 定数

書き換えができないつまり文字列を書き換えない時に使う

```
const pon_ta = 'ポン太'; //間の単語を大文字にしたり、_にしたりする。半角スペース入れると動かなくなる
 pon_ta = 'ポン子';  //定数
console.log('pon_ta');
//Uncaught TypeError: Assignment to constant variable.
//varは最近使わない

```

定数pon_taで定義してポン太となるところをポン子に変えるとエラーになります。

# 配列

複数の文字を入れて定義できます。

```
let animal_array = ['犬', 'ねこ', 'ライオン'];
console.log(animal_array);
//['犬', 'ねこ', 'ライオン']

```

```
const animal_array = ['犬', 'ねこ', 'ライオン'];
console.log(animal_array[0]);
//犬

```

# 繰り返し処理

ループ文　for whileなど ()の条件を満たせば()が繰り返し処理です。

```
let index = 0;
while (index < 8) {
  //繰り返したい命令
  console.log(index);
  index++; //index = 1 //数字を一つ足す //++;がないとPCがやばい
}
//0から7まで出力

```

# 配列とループの組み合わせ

```
const animal_array = ['犬', 'ねこ', 'ライオン'];
let index = 0;
while (index < animal_array.length) {
  //lengthは配列の数
  //繰り返したい命令
  console.log(animal_array[index]);
  index++; //index = 1 //数字を一つ足す //++;がないとPCがやばい
}

//犬
//ねこ
//ライオン

```

# if else文

もし~ならこう処理する　仮定法みたいなイメージ

```
//()の条件を満たしたら、{・・}が実行
const animal_array = ['犬', 'ねこ', 'ライオン', 'ワニ'];
if (animal_array.length > 9) {
  console.log('ポチ');
}
//処理されない

```

lengthは配列の長さで９個ないから処理されず。

```
const animal_array = ['犬', 'ねこ', 'ライオン', 'ワニ'];
if (animal_array.count >= 4) {
  console.log('ポチ');
} else {
  console.log('ピーコ');
}
//ピーコ

```

```
const animal_array = ['犬', 'ねこ', 'ライオン', '猿'];
if (animal_array.length === 4) {
  console.log('ポチ');
} else {
  console.log('ピーコ');
}
//ポチ

```

# 関数

使うタイミング
1.同じ命令を何回も使う時
　2.任意のタイミングで命令を実行したい時

```
animal_array = ['犬', 'ねこ', 'ライオン', 'ワニ'];

const practice = () => {
  //アロー関数　//letも使えるがconstが無難　//() =>はfunction ()で書き直せるが() =>の方がわかりやすい
  if (animal_array.length >= 4) {
    console.log('ポチ');
  } else {
    console.log('ピーコ');
  }
};
practice();
//ポチ

```

# 引数

英語でargumentで同じ命令を1部変えて使い回したい時に有効

```
 animal_array = ['犬', 'ねこ', 'ライオン', 'ワニ'];
 const practice = (arg) => {
  //アロー関数　//letも使えるがconstが無難　//() =>はfunction ()で書き直せるが() =>の方がわかりやすい
 if (animal_array.length > arg) {
       console.log('ポチ');
     } else {
      console.log('ピーコ');
     }
  };
practice(5);
practice(1);
practice(3);

//ピーコ
//ポチ
//ポチ

```

# オブジェクト

オブジェクトは多くの情報が持てます。データの塊

```
const wanko = {
  kind: 'Shiba inu',
  size: 'small',
  color: '黒',
};
console.log(wanko);
console.log(wanko.kind);

//{kind: 'Shiba inu', size: 'small', color: '黒'}
//Shiba inu

```

```
const wanko = {
  kind: 'Shiba inu',
  size: 'small',
  color: '黒',
  nyanko: () => {
    console.log('ピーコ');
  },
};
console.log(wanko);
console.log(wanko.nyanko());
console.log(window); //windowはwebブラウザ全体のオブジェクト
//いろんなオブジェクトがあります

//出力結果
//{ kind: 'Shiba inu', size: 'small', color: '黒', nyanko: ƒ}
//ピーコ
//undefined
//Window {window: Window, self: Window, document: document, name: '', location: Location, …}

```

```
const wanko = {
  kind: 'Shiba inu',
  size: 'small',
  color: '黒',
  nyanko: () => {
    console.log('ピーコ');
  },
};

console.log(window.innerWidth);
console.log(window.innerHeight);
console.log(window.alert('失敗')); //アラートで失敗と出る

//1341
//305

```

```
const wanko = {
  kind: 'Shiba inu',
  size: 'small',
  color: '黒',
  nyanko: () => {
    console.log('ピーコ');
  },
};

//documentオブジェクト
console.log(document); //webブラウザ上で表示されている（HTML ,CSSなど）のオブジェクト
console.log(document.getElementsByTagName('button')[0]);

```

```
const wanko = {
  kind: 'Shiba inu',
  size: 'small',
  color: '黒',
  nyanko: () => {
    console.log('ピーコ');
  },
};

window.alert('失敗');
//documentオブジェクト
console.log(document); //webブラウザ上で表示されている（HTML ,CSSなど）のオブジェクト
console.log(document.getElementsByTagName('button')[0]);

// #document
// button#XXX.YYY

```

# エラー

・`eventオブジェクト`　　
　ユーザーがアクションしたタイミングで何かしたい時に使う

```
//console.log(document.getElementsByTagName('button')[0]);
//addEventListener　引数を２つ指定できる
//document.getElementsByTagName('button')[0].addEventListener('click', () => {
//命令を書く
//window.alert('警告');
//});

```

!https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/1748789/1eb1e00f-410f-31a0-7c69-e20abf945b91.png

pikoやtyamiは猫の名前なおで気にしないでください。

⚫︎参考動画

https://m.youtube.com/watch?v=QCjFPSO96RU