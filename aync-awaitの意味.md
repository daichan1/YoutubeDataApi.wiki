## 前提
- 非同期処理で使用するasyncとawaitの意味や使い方を理解していなかった

## 目的
- async/awaitの意味を理解する
- async/awaitの使い方を理解する

## 非同期処理とは？
- 同期処理とは、ソースコードに書かれている命令文を上から1つ1つ順に処理していくこと(処理が1つずつ行われる)
- 非同期処理とは、順番に処理をしていく中で1つの処理の終了を待たずに次の処理を行うこと(同時に2つの処理が行われる)

## async
- 通常の関数を非同期関数として定義したい場合に使用する
```js
async function test() {
  console.log('test')
}

const test = async () => {
  console.log('test')
}
```
- asyncで定義された非同期関数の戻り値はPromiseになる
- もし、非同期関数の戻り値を使用する場合は、実行に成功した処理内(resolve)で使用する
- resolveは関数の実行に成功した時に実行される
- rejectは関数の実行に失敗した時に実行される
```js
const test = async () => {
  return 1
}
// 1
test().then((resolve, reject) => console.log(resolve))
```

## await
- 非同期処理が完了するまで他の処理を待機させる(Promiseの結果が返されるまで待機)
- 非同期関数(async関数)内でしか使用できない
- axiosで外部APIを実行して、データを取得する時によく利用する
```js
const call = () => {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      resolve('second')
    }, 2000)
  })
}

const test = async () => {
  console.log('first')
  const second = await call()
  console.log(second)
  console.log('third')
}

test()
```