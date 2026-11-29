# 第6回 解答

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：`app/mcp_server.py` に `server.tool()(tools.get_lecture_summary)` を1行追加し、エージェント側のコード（`app/mcp_agent.py`）や接続設定（`app/mcp_servers.json`）を変更せずにツール認識と実行を検証した。
- 結果：`--list-tools` の実行結果に `glossary_get_lecture_summary` が追加された。
  - `--trace "第2回では何を学びますか?"` を実行したところ、`[tool call] glossary_get_lecture_summary({'lecture': 2})` が呼び出され、第2回（ファインチューニングとLoRA）の講義概要が正しく回答された。
  - `uv run pytest -q` を実行し、全21件のテストが通過した（`21 passed`）。
- 気づき・疑問：エージェント（MCPクライアント）は起動ごとに MCP サーバーへツール一覧（`tools/list`）を問い合わせるため、サーバー側でツールを追加公開するだけで、エージェント本体や設定ファイルを一切変更せずに新しいツールを利用できることを体感できた。