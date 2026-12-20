# 第12回 Webエンジニアリング演習 レポート

## 学籍番号
4724204

## Promiseとawaitの役割
getTodosは Promiseを返し、awaitで1500ミリ秒の完了を待ってから todosを返す。page.tsx も await getTodosで結果を受け取ってから表示に使う。

export async function getTodos(): Promise<Todo[]> {
  await new Promise<void>((resolve) => setTimeout(resolve, 1500));
  return todos;
}

確認結果: /todosを開くと約1.5秒待ってから一覧が表示された。

## 4状態と表示ファイルの対応
待機は loading.tsx、成功はpage.tsx、失敗や再試行はerror.tsxが動く。

export default function Loading() {
  return <main><h1>TODO</h1><p>TODOを読み込み中...</p> </main>;
}

"use client";
type ErrorProps ={ error: Error; reset: () => void };
export default function TodoError({ reset }: ErrorProps) {
  return (
    <main>
      <h1>TODOを取得できなかった</h1>
      <p>時間をおいて再試行する。</p>
      <button onClick ={()=> reset()}>再試行</button>
    </main>
  );
}

確認結果: throw new Errorで error.tsx が出た。再試行しても原因が残る間は再失敗し、return todosに戻すと一覧へ復帰した。

## 0件表示の実装と確認
空配列も正常な取得結果として扱い、見出しと AddTodoFormを残したままtodos.length === 0 で表示を切り替える。

{todos.length === 0
  ? <p>登録されているTODOはない。</p>
  : <TodoList todos={todos} />}

確認結果: returnで空案内、return todosで2件の一覧を確認した。
