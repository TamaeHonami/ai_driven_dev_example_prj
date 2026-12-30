# プロジェクト概要

WSL2 上で開発している `[todo_app/ai_todo_example]` プロジェクトです。
AI駆動開発および仕様駆動開発（Spec-Driven Development）を学習・体験することを目的としています。

## 技術スタック

- TypeScript 7.1.2 (Strict mode / `moduleResolution: "bundler"` / `target: "es2026"` / Path alias `@/*` -> `./src/*`)
- Next.js 16.5.3 (App Router)
- Tailwind CSS 4.3.5
- Biome 2.6.12 (Linter / Formatter / Import 整理)
- Vitest 5.1.2

## 主要コマンド

- 開発サーバー起動: `npm run dev`
- ビルド: `npm run build`
- 型チェック: `npm run typecheck`
- リント・フォーマットチェック: `npm run lint`
- リント・フォーマット自動修正: `npm run lint:fix`
- テスト実行: `npm run test` (※ウォッチモードではなく1回実行)
- 一括検証: `npm run verify` (型チェック + リント + テスト)

## ディレクトリ構成と SSOT ルール

- `docs/README.md`: **仕様書・ADRの目次（マップ）**。タスクに関係する仕様書を探す際はまずここを参照し、**`docs/` 配下の全ファイルを一度に読み込まないこと。**
- `docs/specs/`: **仕様の正本（SSOT）**。実装・修正前に必ず関連する仕様書を参照すること。
- `docs/decisions/`: ADR（設計判断ログ）。ライブラリ選定や破壊的変更など覆しにくい判断の背景を記録。
- `docs/reviews/templates/`: レビュー時の出力フォーマット。
- `src/app/`: Next.js App Router のページとルーティング（`layout.tsx`, `page.tsx` 等）。
- `src/features/<feature>/`: 機能単位のモジュール（専用コンポーネント、型、Server Actions 等）。
- `src/components/`: 機能横断で再利用可能な汎用 UI コンポーネント。
- `src/lib/`: 汎用ユーティリティ関数や共通クライアント。
- `tests/`: 統合テスト・単体テスト。

## コーディング規約

- **型定義:** 厳密な型定義を行い、`any` の使用を禁止する（不明な型は `unknown` を使用）。
- **命名規則:** 変数・関数は `camelCase`、型・インターフェース・コンポーネントは `PascalCase`（`I` プレフィックスは不要）。
- **スタイル方針:** TypeScript Deep Dive のスタイルガイドの基本方針（オブジェクト型は `interface` を基本、`null` より `undefined` を優先、関数コンポーネントを使用）を尊重する。
- **インポート:** 相対パスではなくエイリアス `@/` を使用する。
- **フォーマット・詳細ルール:** インデントや細かい構文ルール、import 順は Biome（`biome.json`）の設定に従う。
- **スタイリング** は Tailwind CSS v4（CSS-first / `@theme`）を使用し、`tailwind.config.js` / `.ts` は作成しない。
- **旧ディレクティブ（`@tailwind base/components/utilities`）および旧修飾子** （`!flex` など）は使用せず、`flex!` 等の v4 記法を使う。
- **動的クラス文字列** （`bg-${color}` 等）は禁止し、完全なクラス文字列で記述する。

## 仕様・変更管理の運用ルール

1. **仕様先行:** 仕様変更を伴う実装依頼の場合、コード変更の前に `docs/specs/` の更新案を提示・更新すること。
2. **コミットメッセージ:** 短文（1行〜数行）で「何をしたか」のみを記述する（例: `feat(todo): add delete handler`）。経緯や長文の理由は PR 本文や `docs/decisions/` に残す。
3. **ADR の作成:** すべての変更ではなく、重要な設計判断に限定して `docs/decisions/` へ残す提案を行うこと。
4. **触ってはいけない領域:** `.env*` などの秘密情報、`.next/`、`node_modules/`、`dist/` などの自動生成物・依存ディレクトリは原則編集しないこと。

## AIへの指示・制約事項

- 回答、解説、生成するコード内のコメントはすべて **日本語** で記述すること。
- 既存のファイルを大幅に変更する前、または新しい npm パッケージを追加する前には、必ず提案して確認を取ること。
- Git 操作のうち、リモートへの反映（`git push`）や履歴を書き換える破壊的操作（`git reset --hard`、`git push --force` 等）は自動で行わず、必ず提案して確認を取ること。
- コードの修正完了後は、可能な限り `npm run verify`（型チェック・リント・テスト）を実行し、エラーがないことを確認すること。
- 長大な `git diff` の生ログは出力・保存せず、要約・指摘事項・対応結果に絞って報告すること。
