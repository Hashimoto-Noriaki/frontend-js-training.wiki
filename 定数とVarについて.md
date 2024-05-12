//定数　書き換えができないつまり文字列を書き換えない時に使う
```js
const ne_ko = '猫'; //間の単語を大文字にしたり、_にしたりする。半角スペース入れると動かなくなる
ne_ko = 'タマ';  //定数
console.log('ne_ko');
// Uncaught TypeError: Assignment to constant variable.
// varは最近使わない
```