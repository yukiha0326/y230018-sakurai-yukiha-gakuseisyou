# Typer 化 実装計画書

## 目的
AttendanceManager のサーバー（`server/backend`）に Typer ベースの CLI を導入して、開発者が運用・テスト・管理タスクを簡単に実行できるようにする。

## ユースケース
- 開発環境でのサーバ起動（dev）
- 本番環境でのサーバ起動（prod）
- DB 初期化（create / migrate）
- Smoke test（起動確認を自動化）
- Docker / CI からのコマンド実行を統一

## 目標
- CLI を導入し、下記のコマンドが実行可能になること
  - `python -m backend.cli dev` → UVicorn 開発モード起動（--reload）
  - `python -m backend.cli prod` → 本番起動（uvicorn, gunicorn 選択可）
  - `python -m backend.cli init-db` → データベース初期化
  - `python -m backend.cli smoke-test` → 簡易な起動確認（HTTP 200 を確認）
- CLI は Typer を使って実装する
- 依存に `typer` を追加する
- README に CLI の使用方法を追加

## 変更予定ファイル
- 追加: `server/backend/cli.py`（Typer CLI 実装）
- 更新: `server/backend/requirements.txt`（typer 追加）
- 更新: `README.md`（CLI 使い方追加・説明）
- 追加: `change/typer化_実装計画書.md`（このファイル）

## 実装手順
1. `cli.py` を追加し、コマンド群（dev, prod, init-db, smoke-test）を実装
2. `requirements.txt` に `typer` を追加
3. README を編集して CLI 使用方法を記載
4. ローカルで動作を確認（venv 内で CLI 実行）

## 検証
- dev 起動コマンドで FastAPI の `/` が 200 を返すこと
- init-db で DB が作成されること（初期化スクリプトを実行）
- smoke-test で起動確認が実行されること

## 次のアクション
- 実装（`server/backend/cli.py` を作成）を開始します。