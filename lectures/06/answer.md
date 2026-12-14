# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview', 'topics': ['general']})
- 気づき・疑問：サーバー側（app/mcp_server.py）に1行足すだけで、エージェント側のコードや設定を変えずに、ツール一覧に新しいツールが増えた。質問すると、モデルがそのツールを選び、返された結果を使って回答した。
質問のたびに参照先を自分で指定しなくてもよい点が便利だと感じた。また、用意されたデータに基づいて回答できれば、モデルの知識だけに頼るより内容のばらつきを抑えられる可能性がある。ただし、ツールの選択や引数はモデルが決めるため、安定するかは繰り返し実行して確かめる必要があると考えた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.py に server.tool()(tools.get_lecture_summary) の1行を追加した
- 結果：
  - git status：宿題の変更ファイルは app/mcp_server.py のみ
  - --list-tools：glossary_get_lecture_summary が増えた（追加直後は1個→2個）
  - [tool call]：glossary_get_lecture_summary({'lecture': 2})
  - 回答：第2回は「ファインチューニングとLoRA」と回答した。表示された範囲では、tool return の内容と合っていた
  - pytest：21 passed in 5.75s
- 気づき・疑問：サーバー側（app/mcp_server.py）に1行足すだけで、エージェント側のコードや設定を変えずに、ツール一覧に新しいツールが増えた。質問すると、モデルがそのツールを選び、返された結果を使って回答した。
  質問のたびに参照先を自分で指定しなくてもよい点が便利だと感じた。また、用意されたデータに基づいて回答できれば、モデルの知識だけに頼るより内容のばらつきを抑えられる可能性がある。ただし、ツールの選択や引数はモデルが決めるため、安定するかは繰り返し実行して確かめる必要があると考えた。
