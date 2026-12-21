# 第13回 Webエンジニアリング演習 レポート

## 学籍番号
4724204

## GETの一覧表示と入力欄の無効化
ハンズオンでは server/todos.tsから待機処理を外し、app/api/todos/route.tsにGETを作成して app/todos/page.tsxからfetch("/api/todos", { cache: "no-store" })で取得した。
AddTodoForm.tsxはdisabledにして入力できない状態を確認した。
確認結果: GET /api/todosが200と配列を返し、入力欄が操作できず、再読み込みでも一覧が取得できた。

## POSTによる追加の実装
サーバ側では server/todos.tsにcreateTodoを追加してメモリ上のtodos配列へpushし、app/api/todos/route.tsのpOSTでrequest.json()を受け取って201で返した。

createTodoのコード：
export async function createTodo(title: string): Promise<Todo> {
  const todo: Todo ={ id: Date.now(), title, completed: false };
  todos.push(todo);
  return todo;
}

POSTのコード：
import {createTodo, getTodos } from "@/server/todos";

export async function GET(){
  return Response.json(await getTodos());
}

export async function POST(request: Request) {
  const body:{title: string } = await request.json();
  const todo＝ await createTodo(body.title);
  return Response.json(todo,{status:201 });
}

確認結果:POST/api/todosに titleを送信すると201と作成された1件が返った。

## pageのState Effect・関数Props
app/todos/page.tsxではuseEffectで初回GETしてtodos　State を更新し、追加処理addTodoでPOSTの応答をsetTodos((current) => [...current, todo])へ反映して、
AddTodoFormにonAdd={addTodo}を渡した。サーバの配列への pushは保存更新で、setTodosはブラウザ側の再描画に使う State更新であるため、両方が必要なのではないか。

"use client";
import {useEffect, useState }from "react";
import type { Todo} from "@/lib/types";
import { AddTodoForm } from"./components/AddTodoForm";
import { TodoList }from "./components/TodoList";

export default function TodosPage() {
  const [todos, setTodos]= useState<Todo[]>([]);
  const [loading, setLoading] = useState<boolean>(true);
  const [error, setError] =useState<string>("");

  useEffect(() => {
    async function loadTodos(): Promise<void> {
      try {
        const response = await fetch("/api/todos", { cache: "no-store" });
        if (!response.ok) throw new Error("一覧取得に失敗した");
        const data: Todo[] = await response.json();
        setTodos(data);
      } catch {
        setError("一覧を取得できなかった");
      } finally {
        setLoading(false);
      }
    }
    loadTodos();
  }, []);

  async function addTodo(title: string): Promise<void> {
    const response = await fetch("/api/todos", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ title }),
    });
    if (!response.ok) throw new Error("追加に失敗した");
    const todo: Todo = await response.json();
    setTodos((current) => [...current, todo]);
  }

  return (
    <main>
      <h1>TODO</h1>
      {loading ? (
        <p>TODOを読み込み中...</p>
      ) : error ? (
        <p>{error}</p>
      ) : (
        <>
          <AddTodoForm onAdd={addTodo} />
          {todos.length === 0 ? (
            <p>登録されているTODOはない。</p>
          ) : (
            <TodoList todos={todos} />
          )}
        </>
      )}
    </main>
  );
}

確認結果: 追加直後に再GETしなくても応答の 1件が一覧に反映された。

## ボタン・Enter・再読み込みの確認
AddTodoForm.tsxの入力欄を有効化し、formのonSubmit でpreventDefault()、await onAdd(title)、setTitle("")を実装した。

"use client";
import { useState } from "react";

type AddTodoFormProps = {onAdd: (title: string) => Promise<void>};

export function AddTodoForm({ onAdd }: AddTodoFormProps) {
  const [title, setTitle] = useState<string>("");
  const [error, setError] = useState<string>("");

  return (
    <form
      onSubmit={async (event) => {
        event.preventDefault();
        setError("");
        try {
          await onAdd(title);
          setTitle("");
        } catch {
          setError("追加できなかった");
        }
      }}
    >
      <label>
        新しいTODO
        <input
          value={title}
          required
          onChange={(event) => setTitle(event.target.value)}
        />
      </label>
      <button type="submit">追加</button>
      {error && <p>{error}</p>}
    </form>
  );
}

確認結果: 追加ボタンとEnterの両方で追加・入力欄クリア・一覧反映ができ、ページ再読み込み後のGETでも追加した行が取得できた。
