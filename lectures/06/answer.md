# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
    - 1つ目：`search_glossary`, `get_lecture_summary`, `make_quiz`
    - 2つ目：`glossary_search_glossary`
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})  
aws_aws___search_documentation({'search_phrase': 'Using versioning Amazon S3 developer guide overview', 'topics': ['general']})
- 気づき・疑問：外部のツールも簡単に追加できることに気づいた。人が直接確認する以外で、信用できるMCPサーバーかを判断する方法があるのか疑問に思った。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：実装
- やったこと：MCPサーバーに`make_quiz`を追加した。引数が範囲外のときに分かりやすいメッセージを返すようにした。また、メッセージの返し方として`return`と`raise`でモデルにわたる内容がどう違うかを比較した。
- 結果：「クイズを作って」という入力に対しては、どちらも希望の回の指定を求めてきた。出力の違いは以下のとおりである（ユーザーに結果として伝えたいか、プログラム内部で例外として扱いたいかという違い）。
    - `return`: モデルは返されるメッセージを読んで回答した。第1回〜第13回の中で、クイズを作成したい回を指定することを求めた。
    - `raise`: エラーとして扱った。また、第何回までのクイズを作ることができるのかという情報を返さなかった。
- 気づき・疑問：`return`の方がプロンプトを改善しやすい。`raise`はエラーを把握しやすい。開発中は`raise`を使い、運用時は`return`を使うのがよいと気づいた。
