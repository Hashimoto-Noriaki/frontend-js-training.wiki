//定数　書き換えができないつまり文字列を書き換えない時に使う
```js
const pon_ta = 'ポン太'; //間の単語を大文字にしたり、_にしたりする。半角スペース入れると動かなくなる
pon_ta = '翼';  //定数
console.log('pon_ta');
// Uncaught TypeError: Assignment to constant variable.
// varは最近使わない
```