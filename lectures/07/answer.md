# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
  # aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`： "EBN4LQJLDUZ8U"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-11-30T13:53:33.725000+00:00 2026/11/30/[$LATEST]feb15ff1e7a24a3eab313488f7ee960d Using model: us.amazon.nova-lite-v1:0
2026-11-30T13:53:37.899000+00:00 2026/11/30/[$LATEST]feb15ff1e7a24a3eab313488f7ee960d Bedrock response: {"output": {"message": {"content": [{"text": "デプロイとは、アプリケーションやサービスを運用環境で稼働させるためのプロセスを指します。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 14, "outputTokens": 24, "totalTokens": 38, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-11-30T13:53:37.906000+00:00 2026/11/30/[$LATEST]feb15ff1e7a24a3eab313488f7ee960d REPORT RequestId: 5624a7fa-0d92-4e09-82a0-ec493e5a86d7    Duration: 5884.77 ms       Billed Duration: 6173 ms        Memory Size: 128 MB     Max Memory Used: 92 MB  Init Duration: 288.07 ms
```

- 気づき・疑問：ログイン前のAPIは401を返し、ログイン後はチャットで回答を受け取れた。CloudWatch Logsで、1回の質問に使ったモデル、トークン数、Lambdaの実行時間を確認できた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：実装 

- やったこと：AWS上に構築したチャットアプリの動作、公開範囲、構成及び月額推論料金を確認した。実装では最大出力トークン数を512から64に変更し、Terraformによる再デプロイ、変更前後の比較及び元の設定への復元を行った。

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：下記「基礎 の記録」に記載。

 ‐動作：2026年11月30日22時53分頃（JST）にAmazon Nova Lite（us.amazon.nova-lite-v1:0）を使用した回答生成を確認した。入力14トークン、出力24トークン、合計38トークンであり、Lambdaの実行時間は5884.77ms、課金対象時間は6173msだった。

- AI ツールを使った箇所と、自分で確かめた範囲：ChatGPTを利用してAWSサービスの役割、料金試算、変更対象の選定、コマンドの確認及び実測結果の整理を行った。AWSへのログイン、コードの変更、Terraformのplan及びapply、チャットアプリの動作確認、ログの取得及び復元後の動作確認は自分で実施した。

- 気づき・疑問：Terraformを利用することで、インフラの変更内容を事前に確認し、安全に更新・復元できることを学んだ。また、出力トークン数を制限することで推論コストを抑えられる一方、回答の完全性が低下することを確認した。AIサービスの運用では、品質・速度・コストのバランスを考慮する必要があると感じた。

### 基礎 の記録

やったこと：AWSに再ログインし、Terraform Stateから管理リソースの一覧を取得した。演習時のログと認証結果を整理し、Bedrockの月額推論料金を試算した。

動作：2026年11月30日22時53分頃（JST）にAmazon Nova Lite（us.amazon.nova-lite-v1:0）を使用した回答生成を確認した。入力14トークン、出力24トークン、合計38トークンであり、Lambdaの実行時間は5884.77ms、課金対象時間は6173msだった。

公開範囲：Web画面はCloudFront経由でアクセスできるが、S3へのパブリックアクセスは遮断されている。チャットAPIはCognitoによる認証が必要であり、未認証の場合はHTTP 401が返された。利用者登録は管理者が許可したユーザーに限定されている。

構成：terraform state listにより、36個の管理リソースと8個のデータソースを確認した。管理リソースの内訳はAPI Gatewayが17個、S3が8個、Cognitoが3個、IAMが3個、CloudFrontが2個、Lambdaが2個、CloudWatch Logsが1個である。LambdaからIAMで付与された権限を利用してBedrockを呼び出す構成となっている。

月額試算：利用者100人、1日10回、月20日間と仮定し、月間質問数を20,000回とした。入力単価を100万トークン当たり0.06ドル、出力単価を0.24ドルとすると、20,000 × (14 × 0.06 + 24 × 0.24) ÷ 1,000,000 = 0.132ドル/月となる。無料利用枠適用前のBedrock推論料金であり、Lambda、API Gateway、CloudFront、S3、Cognito、CloudWatch Logs等の料金は含まない。会話履歴が増加した場合は料金も増加する。なお、現行料金表での単価及び無料利用枠の条件は未確認である。料金の参照先：https://aws.amazon.com/bedrock/pricing/

AI ツールを使った箇所と、自分で確かめた範囲：ChatGPTを利用してAWSの構成、ログの意味、料金の計算方法を整理した。AWSへのログイン、Terraform Stateの取得、使用モデル、演習時の認証結果及びログについては自分の環境で確認した。

気づき・疑問：Web画面の公開とAPIへのアクセス制御が分離されていることを理解した。また、LLMの推論料金は入出力トークン数に依存し、会話履歴の長さによって変動することを学んだ。


### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：simplechat/lambda/index.pyのinferenceConfigにあるmaxTokensを512から64に変更した。出力トークン数の制限が回答の品質、処理時間及び推論コストに与える影響を確認するためである。その他の生成パラメータは変更していない。
- plan の差分（最後の行と、変わるリソース）：
 - Plan: 0 to add, 1 to change, 0 to destroy.
 - aws_lambda_function.chatがupdate in-placeとなり、source_code_hashが変更された。その他のリソースに変更はなかった。

- 変更の前後の結果（同じ質問での違い）：
 - AWS Lambda、Amazon Bedrock、Cognito、IAM、CloudWatchの役割と具体的な利用例について、同一の質問を送信した。
 - 変更前：入力37トークン、出力512トークン、合計549トークン、Lambda実行時間6143.69ms。
 - 変更後1回目：入力37トークン、出力64トークン、合計101トークン、Lambda実行時間4677.10ms。
 - 変更後2回目：入力37トークン、出力64トークン、合計101トークン、Lambda実行時間534.68ms。
 - 出力トークン数は87.5%削減された。一方で、回答が途中で終了し、必要な情報を十分に取得できなかった。
 - 実行時間も短縮されたが、測定回数が少なく、コールドスタートなどの影響も考えられるため、トークン数の削減だけが原因とは断定できない。
 - 回答品質、応答速度、推論コストの間にトレードオフがあることを確認した。
 - なお、変更前・変更後・復元後のすべてで stopReason が max_tokens だった。

- 戻し方と、戻した結果：
 - git restore -- simplechat/lambda/index.py により変更したPythonコードを元に戻した。
 - terraform plan -out=day7.tfplan を実行し、Lambdaのみが更新され、source_code_hashが元の値に戻る計画であることを確認した。
 - Plan: 0 to add, 1 to change, 0 to destroy.
 - terraform apply day7.tfplan による復元後、同一の質問を送信した。
 - 入力37トークン、出力512トークン、合計549トークン、Lambda実行時間6727.42msとなり、元の出力トークン数に戻ったことを確認した。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済 
- `terraform destroy` の最後の行：Apply complete! Resources: 0 added, 0 changed, 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
 - Versions: 15 件を削除しました。
 - DeleteMarkers: 9 件を削除しました。
 - バケット を削除しました。
