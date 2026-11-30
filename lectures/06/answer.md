# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 versioning overview'})
- 気づき・疑問：演習では、自作のMCPサーバー、公開されているMCPサーバー、外部で稼働しているMCPサーバーの3種類の利用方法を学んだ。設定ファイルにコマンドやURLを追加するだけで、エージェント本体のコードを変更せずに新しいツールを利用できる点が興味深かった。また、--traceを用いることで、モデルが質問内容に応じて適切なツールを選択し、取得した情報に基づいて回答を生成する過程を確認できた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.py に以下の1行を追加し、講義概要を取得するツールをMCPサーバーに公開した。server.tool()(tools.get_lecture_summary)
エージェント側のコードや設定を変更せず、ツール一覧の表示と質問による動作確認を行った。
- 結果：ツール一覧に glossary_get_lecture_summary が追加され、モデルに見えているツール数が7個から8個に増加した。
「第2回では何を学びますか？」と質問したところ、以下のツールが呼び出された。
[tool call] glossary_get_lecture_summary({'lecture': 2})
第2回の講義内容であるファインチューニング、SFT、PEFT、LoRA、QLoRAなどについて回答が得られた。
また、uv run pytest -q を実行した結果、すべてのテストが成功した。
21 passed in 4.57s
- 気づき・疑問：MCPサーバーを利用することで、エージェント側のコードや設定を変更せずに、新しいツールを追加できることを確認した。また、自作のMCPサーバー、公開されているMCPサーバー、外部で稼働しているMCPサーバーの接続方法の違いを理解した。ツールをMCPサーバー側で一元管理することで、複数のエージェントから同じツールを利用でき、保守性や再利用性の向上につながると考えた。
