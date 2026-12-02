# 第10回 Webエンジニアリング演習 レポート
## 学籍番号
4724204

## URLとファイルの対応
Next.jsのApp Routerでは、appフォルダ内のディレクトリ構造とpage.tsxによってURLパスと表示する画面が対応づけられる。
/→ app/page.tsx（トップページ）
/about→ app/about/page.tsx（このアプリの説明）
/todos → app/todos/page.tsx（TODOページ）

export default function TodoPage() {
  return (
    <main>
      <h1>TODO</h1>
      <p>今後一覧を作る</p>
    </main>
  );
}

## layoutとchildrenの役割
layoutはアプリ全体に共通する外枠を担当し、各ページの中身は childrenとして受け取って配置する。
これにより、ナビゲーションをページごとに複製せずに済み、共通部分の修正も1か所で済む。

import type { ReactNode } from "react";
import Link from "next/link";
import "./globals.css";

type LayoutProps = { children: ReactNode };

export default function RootLayout({ children }: LayoutProps) {
  return (
    <html lang="ja">
      <body>
        <header>
          <nav>
            <Link href="/">Home</Link>
            <Link href="/about">About</Link>
            <Link href="/todos">TODO</Link>
          </nav>
        </header>
        {children}
      </body>
    </html>
  );
}

## 3ページの動作確認
Home、About、TODO のどの画面に移動しても共通のナビゲーションバーが維持され、各ページの本文だけが切り替わることを確認した。
