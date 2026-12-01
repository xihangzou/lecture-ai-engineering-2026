# 第6回 解答
## 演習
<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->
- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：[tool call]   glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：[tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})
[tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning S3 developer guide'})
- 気づき・疑問：
MCPのツール名は、サーバー名と関数名をつないだ形になる。
`app.agent --list-tools` では search_materials だけが見えた。
`app.mcp_agent --list-tools` では glossary_search_glossary が見えた。
後者はAPIキーなしでも動いた。
STEP 2の初回は503で失敗した。少し待って同じコマンドを再実行すると通った。
traceではモデル応答が2回だった。1回目でツールを呼び、2回目で戻り値を読んで答えていた。
fetchの説明文は英語のままモデルに渡っていた。
awsは起動コマンドがなく、URLに接続するだけだった。
## 宿題
<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->
- 取り組んだレベル：実装
- やったこと：
lec06の開始時点には make_quiz がなかった。
第3回の lec03 ブランチから make_quiz を app/tools.py に移植した。
app/mcp_server.py に server.tool()(tools.make_quiz) を1行追加して公開した。
存在しない回では例外を出さず、分かりやすいメッセージを return するようにした。
公式のコマンド `uv run python -m app.mcp_agent --trace "第99回のクイズを作って"` で、モデルへの伝わり方を確認した。
- 結果：
`--list-tools` ではツール名が glossary_make_quiz と表示された。公開ツールは8個になった。
traceでは次の行が出た。
[tool call]   glossary_make_quiz({'lecture': 99})
[tool return] glossary_make_quiz -> 第99回の用語は用語集にありません。用語がある回: 1, 2, 3, 4, 6…
[tool error] にはならなかった。
return した文言がそのままモデルに渡った。
モデルは第99回がないことと、用語がある回を説明した。
モデル応答は2回だった。
- 気づき・疑問：
範囲外を return で返すと、失敗ではなく通常のツール結果としてモデルに渡る。
モデルはその文言を読んで、別の回を提案する答えを書いていた。
raise した場合は [tool error] になるはずだが、今回は return にしたので raise 側は試していない。
