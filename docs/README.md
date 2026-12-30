# Documentation Map (SSOT Index)

このファイルは、AIエージェントおよび開発者が**必要なドキュメントだけを選択的に参照するための目次（マップ）**です。
タスクに関係しないファイルは読み込まず、まず下の表から該当するパスを特定して参照してください。

## 1. 確定仕様の正本（SSOT）: `docs/specs/`
実装・修正に着手する前に、対象機能に該当する仕様書のみを参照してください。

| 対象領域 / 機能 | ファイルパス | 1行概要 | 関連ソースコード |
| :--- | :--- | :--- | :--- |
| 全体概要 | `docs/specs/00-overview.md` | アプリ全体の目的、画面構成、共通ルール | `src/app/` |
| Todo管理 | `docs/specs/features/todo-crud.md` | Todoの作成・一覧・更新・削除の仕様 | `src/features/todo/` |
| 認証フロー | `docs/specs/features/auth-flow.md` | ログイン・セッション・権限チェックの仕様 | `src/features/auth/` |

<!-- 新しい機能を追加したら、上記テーブルに1行追記してください -->

## 2. 設計判断ログ（ADR）: `docs/decisions/`
ライブラリ選定や破壊的変更など、「なぜその設計にしたか」を確認する必要がある場合のみ参照してください。

| 番号 | ファイルパス | 概要 | ステータス |
| :--- | :--- | :--- | :--- |
| 0001 | `docs/decisions/0001-use-bundler-resolution.md` | TypeScript の `moduleResolution: "bundler"` を採用した理由 | Adopted |

<!-- ステータス例: Proposed / Adopted / Superseded -->

## 3. レビュー・引き継ぎテンプレート: `docs/reviews/templates/`
コードレビューや結果報告を行う際に使用するフォーマットです。

- `docs/reviews/templates/gemini-review.md` : レビュー結果・指摘事項・対応内容の出力テンプレート

## 4. 外部資料（Google ドキュメント / NotebookLM）
議論の経緯・壁打ち・一次資料は外部ツールで管理し、確定した結論のみを上記の `docs/specs/` や `docs/decisions/` に転記します。

- **全体設計・壁打ちノート**: （Google ドキュメント / NotebookLM の URL）
- **要件検討ドラフト**: （Google ドキュメント の URL）

## 運用ルール（メンテナンス基準）
1. **1行概要を必ず書く**: エージェントがファイルを開く前に「読むべきかどうか」を判断できるよう、概要欄は簡潔かつ具体的に記述する。
2. **コードパスを紐づける**: 「関連ソースコード」列があると、`src/features/<feature>/` の修正時に逆引きしやすくなる。
3. **Google ドキュメント側の逆引き**: 外部ドキュメントの冒頭には `SSOT: docs/specs/features/xxx.md` を記載し、相互リンクを保つ。
4. **ファイル肥大化の防止**: 各仕様書は1機能あたり100〜250行程度を目安にし、大きくなったらファイルを分割してこの目次に追記する。
