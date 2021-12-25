## 前提
非同期処理で使用するasyncとawaitの意味や使い方を理解していなかった

## 目的
async/awaitの意味と使い方を理解する

## 非同期処理とは？
まず、同期処理とは、ソースコードに書かれている命令文を上から1つ1つ順に処理していくこと
つまり、処理を1つずつ行っていくことになる

では、非同期処理は？
順番に処理をしていく中で1つの処理の終了を待たずに次の処理を行うこと
つまり、同時に2つの処理が行われることになる

## async
通常の関数を非同期関数として定義したい場合に使用する
```js
async function test() {
  console.log('test')
}

const test = async () => {
  console.log('test')
}
```
asyncで定義された非同期関数の戻り値はPromiseになる
もし、非同期関数の戻り値を使用する場合は、実行に成功した処理内(resolve)で使用する
```js
const test = async () => {
  return 1
}
// 1
test().then((resolve, reject) => console.log(resolve))
```
resolveは関数の実行に成功した時に実行される
rejectは関数の実行に失敗した時に実行される

## await