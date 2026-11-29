# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：[tool call]   glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：[tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})

[tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning in S3 buckets'})
- 気づき・疑問：
 - 従来の関数呼び出しとMCP経由のツール呼び出しを比較し、MCPではサーバー側で公開したツールをエージェントが取得して利用できることを確認した。
  - ローカルのMCPサーバーと、HTTP経由で接続するAWSのリモートMCPサーバーの違いも理解できた。
  - 外部ツールの利用時には権限管理やエラーへの対応が重要だと感じた。


## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル： 実装

- やったこと：
　- 第3回で作成した `make_quiz()` を `app/mcp_server.py` に登録し、MCPツールとして公開した。
  - `app/tools.py` を改良し、存在しない講義回が指定された場合に、利用可能な講義回と再指定を促すメッセージを返すようにした。
  - 利用可能な講義回は、用語集のデータから動的に取得する方式とした。
  - `--list-tools` と `--trace` を使用し、正常系と異常系の動作を確認した。
  - `return` と `raise ValueError` によるエラー処理の違いを比較した。
  - モデルは `gemini-3.5-flash-lite` を使用した。
  - エージェント側のコード及び設定ファイルは変更していない。

- 結果：
　- ツール一覧に `glossary_make_quiz` が追加され、引数 `lecture` が `integer` 型として公開されていることを確認した。
  - 「第2回のクイズを1問作って」と質問したところ、以下のツールが呼び出された。
    - `[tool call] glossary_make_quiz({'lecture': 2})`
  - 教師ありファインチューニング（SFT）に関する確認問題が正常に生成された。
  - 「第99回のクイズを作って」と質問したところ、初回はモデルがツールを呼び出さず、自身の判断で回答した。
  - ツール名と引数を明示して再検証したところ、以下の結果を得た。
    - `[tool call] glossary_make_quiz({'lecture': 99})`
    - `[tool return] glossary_make_quiz -> 第99回の用語が見つかりませんでした。利用可能な講義回: 1, 2, 3, 4, 6。利用可能な講義回から指定してください。`
  - `return` を `raise ValueError` に変更して同様の検証を行ったところ、以下の結果を得た。
    - `[tool call] glossary_make_quiz({'lecture': 99})`
    - `[tool error] glossary_make_quiz -> Error executing tool make_quiz`
  - `return` では具体的なエラー内容と修正方法がモデルに伝達されたが、`raise ValueError` では簡略化されたエラー情報のみが伝達された。
  - `raise ValueError` による例外の詳細とTracebackは、サーバー側のログに記録された。
  - 比較実験終了後、エラー処理を `return` に戻した。
  - `git diff --check` を実行し、問題が検出されないことを確認した。
  - 最終的に `uv run pytest -q` を実行し、36件すべてのテストが成功した。


- 気づき・疑問：
　- MCPでは、サーバー側にツールを追加するだけで、エージェント側を変更せずに機能を拡張できることが分かった。
  - ツールを公開しても、モデルが必ずそのツールを呼び出すとは限らないことが分かった。
  - 確実に実行する必要がある検証処理については、LLMの判断だけに依存しない設計が必要だと考えた。
  - 想定内の入力ミスについては、エラーの原因と修正方法を含むメッセージを返すことが有効だと考えた。
  - セキュリティの観点では、予期しない例外の詳細をサーバー側に留めることが、内部システムの情報漏えい防止につながると考えた。
  - 今回の比較実験は各条件で1回ずつであり、モデルの挙動の再現性については十分に検証していない。
  - 今後は、MCPツールの呼び出しをプログラム側で制御する方法や、ツールごとの利用権限を管理する方法についても学習したい。
  - ローカルLLMを利用した自作システムにMCPを組み込む際には、入力値の検証、エラーハンドリング、最小権限の原則を意識したい。
