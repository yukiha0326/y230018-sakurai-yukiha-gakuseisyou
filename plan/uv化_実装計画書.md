# UV（uvicorn）化 実装計画書

## 目的
既存の AttendanceManager サーバー（FastAPI）について、開発・本番それぞれでの起動手順を明確化し、uvicorn を用いた安定運用/起動管理と依存管理の整理を行う。現状の `run.py`/`requirements.txt` と Docker 構成を整理し、CI による起動確認を導入する。

---

## 要件（Acceptance Criteria）
- ローカルで `uvicorn` を使って起動できること（開発用：自動リロードあり）。
- Docker 環境で `uvicorn` を用いてコンテナ起動→ヘルスチェック（/, /api/students/ など）が成功すること。
- 起動に必要な依存は `requirements.txt`（または `pyproject.toml`）で管理され、README に手順が記載されること。
- 機密情報（Telegram token 等）がソースに直書きされていないこと（`.env` / Docker secrets を使用）。
- CI ワークフローで最低限の起動 smoke-test が通ること。

---

## 範囲
対象： `server/backend` の起動スクリプト、Dockerfile/docker-compose、依存管理、README、CI（.github/workflows）
除外：フロントエンドの機能追加、DB スキーマの大幅変更、運用監視の導入（Prometheus 等）

---

## 高レベル実装方針
1. 開発（Dev）と本番（Prod）の起動モードを明確に分離
   - Dev: `uvicorn --reload` を使用（`run.py` or `uvicorn` CLI）
   - Prod: `uvicorn`（プロセスマネージャ or gunicorn+uvicorn worker を選択可能）
2. 依存管理は当面 `requirements.txt` を主とし、希望があれば `pyproject.toml`（Poetry）に移行
3. Dockerfile/ docker-compose を修正して、MODE 環境変数で起動モードを切り替え可能にする
4. CI に起動 smoke-test（起動 -> GET / -> GET /api/students/）を追加
5. 機密情報は `.env.example` を追加し `.env` を .gitignore で管理

---

## 具体的タスク（分割）
T1（準備・確認）
- 現状ファイルの再確認（`run.py`, `main.py`, `requirements.txt`, Dockerfile, docker-compose.yml）
- 運用方針確認（Prod: gunicorn or uvicorn 単体、Poetry 移行の可否）

T2（変更ファイル作成）
- `server/backend/run.py` を明確化（dev 用、コメント追加）
- `server/backend/Dockerfile` を修正して `CMD` を `uvicorn ...` にする（MODE により切替）
- `server/docker-compose.yml` を更新して環境変数で mode を設定
- `.env.example` を追加
- `Procfile`（必要なら）を追加

T3（依存管理・整備）
- `server/backend/requirements.txt` を必要なパッケージだけに整理
- （オプション）`pyproject.toml` を作成して Poetry での管理を導入

T4（CI の追加）
- `.github/workflows/ci.yml` を作成
  - Lint（任意）/ install dependencies / uvicorn 起動（バックグラウンド）/ smoke test (curl) / teardown

T5（検証）
- ローカルでの dev 起動・API へのアクセス確認
- Docker Compose 起動・API へのアクセス確認
- CI 実行確認

---

## 変更予定ファイル一覧（候補）
- 編集: `server/backend/run.py`, `server/backend/Dockerfile`, `server/docker-compose.yml`, `README.md`
- 追加: `change/uv化_実装計画書.md`（本ファイル）、`.env.example`, `Procfile`, `docker-entrypoint.sh`, `.github/workflows/ci.yml`

---

## テスト・検証手順（簡易）
ローカル（venv）
```bash
cd server/backend
python3 -m venv .venv
source .venv/bin/activate
pip install -U pip
pip install -r requirements.txt
# 開発モード
python run.py
# or
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

Docker（docker-compose）
```bash
cd server
docker-compose up --build -d
# smoke test
curl -f http://localhost:8000/ || echo "failed"
curl -f http://localhost:8000/api/students/ || echo "failed"
```

CI（想定）
- install deps (pip) → start uvicorn → curl /, /api/students/ → shutdown

---

## スケジュール（短期）
- 0.5 日：実装方針確定
- 1 日：Docker / run.py / README 修正
- 0.5 日：CIの追加
- 0.5 日：検証と修正

---

## リスクと対策
- 依存移行失敗→対策: ブランチ作成後CIで全テスト実行
- トークン管理ミス→対策: `.env.example`の利用、.gitignoreで `.env` を保護
- Docker 本番差異→対策: prod 用 Dockerfile 作成と事前検証

---

## 次のアクション
どれを優先するか選んでください：
1) 最小変更で Docker + run.py を整理してパッチを作る（推奨：リスク少）
2) 依存管理を Poetry に移行する（時間かかる）
3) CI に smoke-test を追加する
4) その他（要件を具体的に）


---

（本ファイル：`change/uv化_実装計画書.md`）
