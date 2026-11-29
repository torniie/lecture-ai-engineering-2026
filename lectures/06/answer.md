# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
    - uv run python -m app.agent --list-tools の結果：search_materials
    - uv run python -m app.mcp_agent --list-tools の結果：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：[tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview', 'topics': ['general']})
- 気づき・疑問：
    - STEP1~3それぞれの場合、tools.pyに関数が登録されているのにprint_toolsでは一部の関数しか表示されないことが疑問
    - MCPサーバをどこの手順で立てているのか疑問
    - エージェント側に実装を隠すことができることがMCPを使うことの利点のように思えた

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：
    - mcp_server.py
        →server.tool()(tools.get_lecture_summary)を追記
    - uv run python -m app.mcp_agent --list-tools
        →glossary_get_lecture_summaryが表示されることを確認
    - uv run python -m app.mcp_agent --trace "第2回では何を学びますか？"
        →glossary_get_lecture_summary({'lecture': 2})がコールされ、講義第2回の概要が返されることを確認
- 結果：上記参照
- 気づき・疑問：
    - tools.pyでコードを実装しても、登録処理がなされない限り、agentはツールを利用できない。
    - 登録されていないツールをコールするような攻撃手法はないのか気になった。
