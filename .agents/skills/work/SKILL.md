---
name: 作業手順
description: タスクを選んで実装し、検証してPRを作るときに使う
---

## 目的
`README.md` を参照。子どもの作品・思い出の品を写真で記録し、家族で振り返るサービス。

## 読み順
1. `README.md`
2. `docs/specs/README.md`
3. `docs/adr/README.md`
4. `tasks/INDEX.md`
5. 実行するタスクのファイル

詳細が必要な仕様・ADRは、索引から該当ファイルを読む。

## 作業単位
- `tasks/` の `status: todo` から1つだけ選ぶ
- 1タスク = 1ブランチ = 1コミット = 1PR

## 完了定義
- 受け入れ条件をすべて満たす
- 検証コマンドを実行する（未設定なら `git diff --check`）
- タスクファイルを `done` に更新する
- `main` に直接コミットしない
- 最新の `main` から rebase してから push する
- PRを作るまでが作業完了

## 判断ルール
- 仕様に無い機能は追加しない
- 未決定事項は実装を止めてユーザーに確認する
- 設計判断は `docs/adr/` に ADR として残す
- 子どもの実名・写真・アカウント情報はコミットしない

## 開始プロンプト
`.agents/skills/work/SKILL.md` を読んで、`tasks/INDEX.md` の `todo` を1つだけ実装し、上の「完了定義」まで進めて。
