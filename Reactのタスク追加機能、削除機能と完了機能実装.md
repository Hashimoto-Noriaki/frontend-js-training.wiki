2023年02月17日

# 入力できるようにする
都合上コードや画面などはお見せできない状況です。
あくまで参考程度でお願いします。TODOアプリの一部です。

```App.jsx
//省略
export const App = () => {
  const [todoText, setTodoText] = useState("");　//useState定義
  const [incompleteTodo, setIncompleteTodo] = useState(["犬の散歩", "猫の餌やり"]);　//未完了Todoの中身
  const [completeTodo, setCompleteTodo] = useState(["水槽の水変え"]);//完了Todoの中身
  const onChangeTodoText = (event) => setTodoText(event.target.value);　//Todoを入力できるようにする
  return (
    <>
      <div className="input-area">
        <input
          placeholder="入力"
          value={todoText}
          onChange={onChangeTodoText}　//Todoを入力できるようにする
        />
        <button>追加</button>
      </div>
//省略
```
useStateなどを使ってReactの基本的な流れを抑えるといいと思います。

# 追加できるようにする
テキストを入力して追加できるようにしていきます。
そして何も入力されない時は追加できないようにします。

```App.jsx
import React from "react";
import "./styles.css";
import { useState } from "react";

export const App = () => {
  const [todoText, setTodoText] = useState("");
  const [incompleteTodo, setIncompleteTodo] = useState(["ポチ", "ピーコ"]);
  const [completeTodo, setCompleteTodo] = useState(["ちび"]);
  const onChangeTodoText = (event) => setTodoText(event.target.value);

  const onClickAdd = () => {
    if (todoText === "") return; //テキストが空だったらリターン　何も入力しなければ追加できないようにする
    const newTodo = [...incompleteTodo, todoText];
    setIncompleteTodo(newTodo); //未完了リスト追加
    setTodoText(); //空文字設定
    //alert(todoText); //処理が通っているかalertで確認
  };

  return (
    <>
      <div className="input-area">
        <input
          placeholder="入力"
          value={todoText}
          onChange={onChangeTodoText}
        />
        <button onClick={onClickAdd}>追加</button>
      </div>
      
//下のコードは特に変更なし
```



# 削除機能実装
ここでは削除ボタンを起点に実装していきます。
TODOアプリの削除機能実装でテキストに入力して追加されたら、
未完了リストを削除する機能を実装します。
あくまで参考程度でお願いします。

```App.jsx
import React from "react";
import "./styles.css";
import { useState } from "react";

export const App = () => {
  const [todoText, setTodoText] = useState("");
  const [incompleteTodo, setIncompleteTodo] = useState(["ポチ", "ピーコ"]);
  const [completeTodo, setCompleteTodo] = useState(["ちび"]);
  const onChangeTodoText = (event) => setTodoText(event.target.value);

  const onClickAdd = () => {
    if (todoText === "") return; //テキストが空だったらリターン　何も入力しなければ追加できないようにする
    const newTodo = [...incompleteTodo, todoText];
    setIncompleteTodo(newTodo); //未完了リスト追加
    setTodoText(); //空文字設定
    //alert(todoText); //処理が通っているかalertで確認
  };

//関数定義　実装メインはここ
  const clickDelete = (index) => {
    const newTodo = [...incompleteTodo];　//未完了の配列を生成
    newTodo.splice(index, 1); //１つ目の引数に何番目の要素かを受け取り２つ目の要素にいくつ削除するか
    setIncompleteTodo(newTodo); //未完了todo更新
    //alert("削除");
    //alert(index);
  };

  return (
    <>
      <div className="input-area">
        <input
          placeholder="入力"
          value={todoText}
          onChange={onChangeTodoText}
        />
        <button onClick={onClickAdd}>追加</button>　　
      </div>
      <div className="incomplete-area">
        <p className="title">未完了</p>
        <ul>
          {incompleteTodo.map((todo, index) => {
            return (
              <div key={todo} className="list-row">
                <li>{todo}</li>
                <button>完了</button>
                <button onClick={() => clickDelete(index)}>削除</button>  //削除ボタン実装
              </div>
//省略　今回は都合上省略
```

# 完了機能実装
今度は完了ボタンを起点に実装していきます。

```App.jsx
import React from "react";
import "./styles.css";
import { useState } from "react";

export const App = () => {
  const [todoText, setTodoText] = useState("");
  const [incompleteTodo, setIncompleteTodo] = useState(["ポチ", "ピーコ"]);
  const [completeTodo, setCompleteTodo] = useState(["ちび"]);
  const onChangeTodoText = (event) => setTodoText(event.target.value);

  const onClickAdd = () => {
    if (todoText === "") return; //テキストが空だったらリターン　何も入力しなければ追加できないようにする
    const newTodo = [...incompleteTodo, todoText];
    setIncompleteTodo(newTodo); //未完了リスト追加
    setTodoText(); //空文字設定
    //alert(todoText); //処理が通っているかalertで確認
  };

  const clickDelete = (index) => {
    const newTodo = [...incompleteTodo];
    newTodo.splice(index, 1); //１つ目の引数に何番目の要素かを受け取り２つ目の要素にいくつ削除するか
    setIncompleteTodo(newTodo); //未完了todo更新
    //alert("削除");
    //alert(index);
  };

  const clickComplete = (index) => {　　//完了ボタン定義
    const newIncompleteTodo = [...incompleteTodo];
    newIncompleteTodo.splice(index, 1);
    //alert(index); //アラートで確認
    const newCompleteTodo = [...completeTodo, incompleteTodo[index]];　    setIncompleteTodo(newIncompleteTodo);
    setCompleteTodo(newCompleteTodo);
  };

  return (
    <>
      <div className="input-area">
        <input
          placeholder="入力"
          value={todoText}
          onChange={onChangeTodoText}
        />
        <button onClick={onClickAdd}>追加</button>
      </div>
      <div className="incomplete-area">
        <p className="title">未完了</p>
        <ul>
          {incompleteTodo.map((todo, index) => {
            return (
              <div key={todo} className="list-row">
                <li>{todo}</li>
                <button onClick={() => clickComplete(index)}>完了</button>　//完了ボタン
                <button onClick={() => clickDelete(index)}>削除</button>
              </div>
            );
          })}
        </ul>
      </div>
     //省略
```



# 戻す機能実装
最後に戻す機能を実装します。戻すボタンを起点に実装していきます。

```App.jsx
//省略
//戻す機能
  const clickBack = (index) => {
    const newCompleteTodo = [...completeTodo]; //完了エリア削除
    newCompleteTodo.splice(index, 1);

    const newIncompleteTodo = [...incompleteTodo, completeTodo[index]];
    setCompleteTodo(newCompleteTodo);
    setIncompleteTodo(newIncompleteTodo);
  };

  return (
    <>
      <div className="input-area">
        <input
          placeholder="入力"
          value={todoText}
          onChange={onChangeTodoText}
        />
        <button onClick={onClickAdd}>追加</button>
      </div>
      <div className="incomplete-area">
        <p className="title">未完了</p>
        <ul>
          {incompleteTodo.map((todo, index) => {
            return (
              <div key={todo} className="list-row">
                <li>{todo}</li>
                <button onClick={() => clickComplete(index)}>完了</button>
                <button onClick={() => clickDelete(index)}>削除</button>
              </div>
            );
          })}
        </ul>
      </div>
      <div className="complte-area">
        <p className="title">完了</p>
        <ul>
          {completeTodo.map((todo, index) => {
            return (
              <div key={todo} className="list-row">
                <li>{todo}</li>
                <button onClick={() => clickBack(index)}>戻す</button> //戻る機能実装
              </div>
            );
          })}
        </ul>
      </div>
    </>
  );
};
```
