# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：
- STEP 4 の [tool call]：
- 気づき・疑問：
  - 第3回ではエージェントが関数を直接呼んでいたが、第6回では MCP サーバーが関数を呼び、結果をエージェントに返している。モデルに渡る「名前・説明文・引数」の形は同じで、ツールがどこで動くかはモデルからは見えない
  - ツール名は「サーバー名_ツール名」（glossary_search_glossary）になっていた

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：
  - `app/mcp_server.py` の TODO の下に `server.tool()(tools.get_lecture_summary)` を1行追加した
  - エージェント側（`app/mcp_agent.py`、`app/mcp_servers.json`）は変更していない（`git status` で変更が `app/mcp_server.py` だけであることを確認）
- 結果：
  - `--list-tools`：モデルに見えているツールが 1個 → 2個 になり、`glossary_get_lecture_summary` が増えた（引数 `lecture: integer`）
  - `--trace "第2回では何を学びますか？"`：`[tool call] glossary_get_lecture_summary({'lecture': 2})` が呼ばれた。`[usage] 入力 1,274 tokens / 出力 200 tokens / モデル応答 2 回`
  - 回答は第2回「ファインチューニングとLoRA」の要点（SFT、PEFT/LoRA、QLoRA、Colab での演習）で、ツールの返り値に沿っていた
  - `uv run pytest -q`：21 passed
- 気づき・疑問：
  - エージェントは起動のたびにサーバーへツールの一覧を問い合わせるので、サーバー側に1行足すだけで、エージェントを変えずに新しいツールが使えた。ツールを作る側とエージェントを作る側を分けられる、という MCP のメリットを実感した
  - 関数の docstring と型ヒントが、そのままモデルに渡る説明文と引数になっていた。「第2回」という質問から、モデルは型（integer）に合わせて `lecture=2` を作っていた
  - 質問の内容によって、モデルが2つのツールを使い分けていた（用語の質問 → `search_glossary`、回の内容の質問 → `get_lecture_summary`）。判断の材料は説明文だけなので、説明文に「いつ使うか」を書くことが大事だと分かった
  - 疑問：回答の最後に「第2回」のように回の番号だけの行が出る。演習 STEP 2 でも「第1回」と出ており、どちらも根拠になった回と一致していた。エージェントが出典の回を付けているのか、モデルがそうしているのか
  - 疑問：存在しない回（第99回など）を聞くと、このツールは何を返し、モデルはどう答えるか