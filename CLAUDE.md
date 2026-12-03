# Texo.idx(ログ検索インデックス)運用ルール

Git運用・キャッシュ運用・取扱説明書の更新など3ツール(Texo.log・Texo.idx・Texo.scn)に共通するルールは、右腕AIリポジトリ(`milin0512/migiude-ai`)の `TRPGツール開発スペシャリスト/CLAUDE.md`「ツール共通ルール」にまとめている(2026-12-03に集約)。このツールで作業するときは、必ずそちらも読んで従うこと。このファイルには、このツール固有の情報だけを書く。

## 取扱説明書

- 公開ページ: https://milin0512.github.io/log-search-index/manual.html
- `manual.html`は`取扱説明書.md`から変換して作る。変換スクリプトとテンプレートは `.claude/manual/`(gitignore対象のためリポジトリには含まれない)にある。`.md`を直したら、次のコマンドで`manual.html`を作り直す(テンプレートの「最終更新」の日付も、その日の日付に直してから実行する)。
  ```
  powershell -NoProfile -ExecutionPolicy Bypass -File .claude/manual/md2manual.ps1 -Md 取扱説明書.md -Template .claude/manual/manual.template.html -Out manual.html
  ```
  - `md2manual.ps1`はASCII文字だけで書くこと(Windows PowerShell 5.1はBOMなしUTF-8のスクリプトを誤読するため)。
  - `.claude/manual/`が見つからない場合は、`manual.html`を直接編集し、`.md`と同じ内容になるようにする。
