# tools

ペラいち PoC 置き場。

## 設計原則

- **1 ツール = 1 ディレクトリ**（`src/<appdir>/`、エントリは `index.html`）。ツールは vanilla JS でも React でも OK、ただし各ツールは独立していなければならない
- **FORBIDDEN**: SPA 化、ツール間でのコンポーネント・ルーティング共有、クロスツール共有設計システム構築。ツールは常に独立
- 例外: 共通ヘッダーは `src/header.html` に置き、`vite.config.ts` の `headerPlugin` がビルド時に全エントリの HTML へ注入する。ツール側のコードはこれを import しない（ツールの独立性は保たれる）。共有してよいのはビルド時注入されるサイト外殻（ヘッダー）と `global.css` のトークンのみで、ツールの中身は引き続き独立
- `global.css` は shadcn/ui base theme（https://ui.shadcn.com/docs/theming）のトークンのみを持つ。独自カラートークンを global に足すのは FORBIDDEN
- ツール固有の配色・フォントは各ツールの CSS で `:root` の theme 変数（`--background` / `--foreground` / `--primary` など）を override して表現する
- font-size は semantic scale（`text-xs` / `text-sm` / `text-base` / `text-lg` …）を使い、`text-[0.9rem]` のような arbitrary 値は避ける
- 外部 CDN / API に依存しない。決定論的なロジックはすべてページ内 JS で完結させる
- ツール一覧は各ツールの `index.html` の `<title>` / `<meta name="description">` からビルド時に自動生成される（Vite はビルド時に `src/<appdir>/index.html` を自動検出し、`src/index.html` の一覧を手で足す必要はない）
- OGP 画像も同じ `<title>` / `<meta name="description">` からビルド時に自動生成される。ツールを追加するときと `src/<appdir>/og.tsx`（OGP に載せる画面ミニチュア）を書くときは `.agents/skills/add-tool` を読む

## ディレクトリ構造

```
tools/
├── src/
│   ├── index.html       ツール一覧
│   ├── global.css       Tailwind v4 エントリ（@import "tailwindcss" + @theme トークン）
│   └── <appdir>/        各ツール（1 ツール = 1 ディレクトリ）
│       ├── index.html   エントリ
│       ├── *.tsx など   実装（vanilla JS または React）
│       ├── og.tsx       OGP 画像に載せる画面ミニチュア
│       ├── README.md    設計と判断の記録（人間向け。調整値はコードの定数を正本にして書かない）
│       ├── AGENTS.md    このツールを触るときの編集ルール（任意）
│       └── CLAUDE.md    `read @AGENTS.md` だけ書く（任意）
├── dist/            Vite build 出力（gitignore、デプロイ対象）
├── vite.config.ts   Vite 設定（src/<appdir>/index.html を自動検出）
├── tsconfig.json    TypeScript 設定（jsx: "react-jsx" 含む）
├── wrangler.jsonc   Cloudflare Workers static assets 設定（dist/ を参照）
├── mise.toml        ツール管理（bun）
└── bunfig.toml      exact install + 7day cooldown
```

## セットアップ

ツールは mise で管理している。

```bash
mise install   # bun をインストール
bun install    # wrangler をインストール
```

## コマンド

```bash
bun install      # 依存インストール
bun run dev      # ローカル開発サーバ（Vite dev）
```

## 技術スタック

- HTML / CSS / JS + Vite MPA（Vanilla JS または React。JSX 対応）
- Tailwind CSS v4（@tailwindcss/vite。スタイルはユーティリティ class を基本とし、表現しづらいものだけ各ツールの CSS に @layer components で書く）
  - ツールの CSS で `@layer` を使うときは、ファイル先頭に `@layer theme, base, components, utilities;` を書く。ビルド後はツール CSS が `global.css` より先に読まれ、`components` が preflight に負ける（dev では再現しない）
- TypeScript（オプション、any は禁止）
- バイナリを手組みするときは、生成物を実装と別の経路でパースし直すテストを書く。UltraHDR JPEG では XMP の `Item:Length` や MPF のオフセットがずれても、gain map が黙って無視されて普通の JPEG として表示された
- Cloudflare Workers static assets（wrangler）
  - 公開の完了は、X などで OGP カードが実際に展開されるのを見てから判断する。2026-07 に zone の Bot Fight Mode が SNS のクローラを弾き、deploy は成功したのにカードが出なかった
- bun（パッケージ管理）
- mise（ツール管理）

- Vite 設定・ビルド時生成・TSX 動的読み込みの学びは `.agents/skills/coding/`（session-retro が維持）を参照

## Pullfrog

設定の正本は [`.github/pullfrog.config.sh`](.github/pullfrog.config.sh)。初回レビューは自動、追加コミットの再レビューは無効。追加レビューは必要時に `@pullfrog` で依頼する。
