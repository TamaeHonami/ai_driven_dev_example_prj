# リポジトリ構成と運用ルール

Google Workspace（ドキュメント・NotebookLM・Web版 Gemini）で整理した仕様と、Claude Code での実装・1次レビュー、Web版 Gemini での2次レビューを無理なく回すためのリポジトリ構成および管理ルールです。

## 推奨ディレクトリ構成

```text
repo-root/
├── GEMINI.md
├── package.json
├── tsconfig.json
├── .gitignore
├── docs/
│   ├── README.md                          # Googleドキュメント/NotebookLMとのリンク一覧・SSOTルール
│   ├── specs/                             # 確定仕様の正本（Markdown・差分管理）
│   │   ├── 00-overview.md
│   │   └── features/
│   │       └── auth-flow.md
│   ├── decisions/                         # 設計判断ログ（ADR: なぜその案にしたか）
│   │   └── 0001-use-bundler-resolution.md
│   └── reviews/                           # レビュー証跡・引き継ぎメモ（任意）
│       └── templates/
│           └── gemini-review.md
├── src/
│   ├── app          # ページとルーティング
│   ├── components   # 再利用可能な UI コンポーネント
│   ├── lib          # ユーティリティ関数や API クライアント
│   └── ...
└── tests/
    └── ...
```

## 各ディレクトリの役割

- **`GEMINI.md`（ルート直下）**
  gemini が最初に読む作業契約書です。`docs/specs/` を優先して読むこと、`tsc --noEmit` などの検証コマンド、触っては
  いけない領域（秘密情報・生成物）を短く記載します。
- **`docs/specs/`（仕様の正本・SSOT）**
  Google ドキュメントや NotebookLM で練った内容を、実装着手時に Markdown へ転記してコミットします。PR 差分にコードと仕様書が同時に載るため、レビュー時に「仕様と実装のズレ」を検知しやすくなります。
- **`docs/decisions/`（ADR）**
  「なぜこのライブラリ/設計を選んだか」を残します。Web版 Gemini へのレビュー時にも、背景を説明する手間が減ります。
- **`docs/reviews/templates/`（受け渡しテンプレ）**
  1次レビュー結果や `git diff` の切り出しフォーマットを配置し、レビュー時の受け渡しを定型化します。
- **`src/` と `tests/`**
  Next.js (App Router) + bundler モード前提の TypeScript プロジェクト構成を配置します。

## 仕様・変更背景の管理（役割分担）

コミットコメントを長文にせず、情報の性質に応じて保管場所を分けます。

- **コミットコメント（短文・1行〜数行）**
  何をしたかのみを記述します（例：`feat(auth): add token refresh handler`、`docs(spec): update auth timeout to 30m`）。
  議論の経緯や長文の理由は書きません。
- **PR / Issue の本文（変更単位の背景・レビュー文脈）**
  変更理由、対応する仕様書・ドキュメント、1次/2次レビューの要点と対応結果をまとめます。
- **`docs/specs/`（現在の仕様の正本・SSOT）**
  実装とセットで更新する「いま有効な仕様」です。変更履歴は `git log -p docs/specs/` で追います。
- **`docs/decisions/`（ADR：設計判断の背景）**
  ライブラリ選定、認証方式、破壊的変更など「覆しにくい判断」や見送った代替案を短く残します。
- **Google ドキュメント / NotebookLM（議論・ドラフト・一次資料）**
  壁打ちの経緯や長文メモを置き、確定した結論だけ `docs/specs/` や `docs/decisions/` に転記します。

## 運用ルール

1. **Google ドキュメントの冒頭に GitHub パスを書く：** 逆引きできるように `SSOT: docs/specs/features/xxx.md` を1行記載します。
2. **仕様変更は `docs/specs/` 先行：** コード修正を依頼する前に、仕様変更が必要なら `docs/specs/` を更新します。
3. **レビュー記録は肥大化させない：** 長大な `git diff` の生ログはコミットせず、要約・指摘事項・対応結果（または PR 本文）に絞ります。
4. **すべての変更に ADR を作らない：** 重要な設計判断に限定して `docs/decisions/` へ残します。
5. **PR 説明文にリンクを貼る：** `Spec: docs/specs/features/xxx.md` と `ADR: docs/decisions/0001-xxx.md` を1行記載し、コミットコメントを短く保ちます。
