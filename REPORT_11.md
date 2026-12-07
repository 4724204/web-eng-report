# 第11回 Webエンジニアリング演習 レポート
## 学籍番号
 4724204
## ServerとClientの分担図
TodosPage、TodoList、TodoItemはサーバーで一覧の表示を組み立てて、AddTodoForm、ToggleButtonはブラウザ側でのクリック操作を扱う。

import type { Todo } from "@/lib/types";
import { ToggleButton } from "./ToggleButton";

type TodoItemProps = { todo: Todo };

export function TodoItem({ todo }: TodoItemProps) {
    return (
      <li>
        <span>{todo.title}：{todo.completed ? "完了" : "未完了"}</span>
        <ToggleButton id={todo.id} completed={todo.completed} />
      </li>
    );
}
## Propsの型と境界を置いた理由
クリック操作が必要なボタンだけを分けることで、不要な処理をブラウザ側へ送らないようにするためだと思った。

"use client";

type ToggleButtonProps = {
id: number;
completed: boolean;
};

export function ToggleButton({ id, completed }: ToggleButtonProps) {
  return (
    <button onClick={() => console.log(id)}>
      {completed ? "完了" : "未完了"}
    </button>
  );
}
## 入力とクリックの確認
/todosを開いて２件のTODOが表示されること、入力欄に文字を入力すると「入力中」の表示が変わり、再読み込みすると初期値に戻ることを確認した。
ToggleButtonは表示が変わり、1件目と2件目のボタンを押すとブラウザのコンソールログに1と2が表示された。
また、一時的にidに文字列を与えるとエラーになることも確認した。

AddTodoFormのコード↓
"use client";

import { useState } from "react";

export function AddTodoForm() {
    const [title, setTitle] = useState<string>("");
    return (
      <section>
        <label>新しいTODO
            <input value={title} onChange={(event) => setTitle(event.target.value)} />
        </label>
        <p>入力中：{title}</p>
        <p>今回は入力の確認まで。追加・保存は第15回で行う。</p>
      </section>
    );
}


TodoButtonのコード↓
import type { Todo } from "@/lib/types";
import { ToggleButton } from "./ToggleButton";

type TodoItemProps = { todo: Todo };

export function TodoItem({ todo }: TodoItemProps) {
    return (
      <li>
        <span>{todo.title}：{todo.completed ? "完了" : "未完了"}</span>
        <ToggleButton id={todo.id} completed={todo.completed} />
      </li>
    );
}
