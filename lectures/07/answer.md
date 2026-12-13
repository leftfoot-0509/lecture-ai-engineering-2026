# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：36 to add, 0 to change, 0 to destroy.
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
- STEP 4 の `cloudfront_distribution_id`：EO66OFZ2PD0CN
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-12T11:13:34.946000+00:00 2026/12/12/[$LATEST]dd73821490404c03ae698ea4f622b322 Using model: us.amazon.nova-lite-v1:0
2026-12-12T11:13:36.489000+00:00 2026/12/12/[$LATEST]dd73821490404c03ae698ea4f622b322 Bedrock response: {"output": {"message": {"content": [{"text": "どんなことでも質問してください！例えば、以下のようなトピックについて質問できます：\n\n1. **一般的な知識**: 歴史、地理、科学、技術など\n2. **学問的質問**: 数学、物理学、化学、生物学、文学など\n3. **実用的な質問**: 料理、DIY、テクノロジーの使い方など\n4. **趣味や娯楽**: 映画、音楽、スポーツ、ゲームなど\n5. **言語学習**: 単語やフレーズの意味、文法の使い方など\n6. **キャリアや就職**: 職業の説明、履歴書の書き方など\n\n何か特定の質問がありますか？お手伝いしますよ！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 7, "outputTokens": 172, "totalTokens": 179, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-12T11:13:36.505000+00:00 2026/12/12/[$LATEST]dd73821490404c03ae698ea4f622b322 REPORT RequestId: 0246f460-6e2d-413d-99ab-2de614b840e9 Duration: 3249.22 ms    Billed Duration: 3580 ms     Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 329.83 ms
```

- 気づき・疑問：アクセスの権限を簡単に付与できることに気づいた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：実装
- やったこと：モデルを`us.amazon.nova-micro-v1:0`に変更して、出力の確認および月額試算を行った。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
     - 動作：時刻はUTC。使用モデルは`us.amazon.nova-lite-v1:0`。入力は7 tokens、出力は172 tokens。Lambda実行時間が3249.22 ms（約3.25 s）、課金対象実行時間が3580 ms（約3.58 s）。
     - 公開範囲：`terraform.tfvars`に記載したアドレスのみアクセス可能。
     - 構成：`terraform state list`の実行結果を以下に示す。
     ```text
     data.archive_file.chat_lambda
     data.aws_caller_identity.current
     data.aws_cloudfront_cache_policy.caching_optimized
     data.aws_cloudfront_response_headers_policy.security_headers
     data.aws_iam_policy_document.chat_lambda_bedrock
     data.aws_iam_policy_document.lambda_assume_role
     data.aws_iam_policy_document.website_bucket
     data.aws_region.current
     aws_api_gateway_authorizer.cognito
     aws_api_gateway_deployment.chatbot
     aws_api_gateway_gateway_response.cors["DEFAULT_4XX"]
     aws_api_gateway_gateway_response.cors["DEFAULT_5XX"]
     aws_api_gateway_integration.chat_post
     aws_api_gateway_integration.options["chat"]
     aws_api_gateway_integration.options["root"]
     aws_api_gateway_integration_response.options["chat"]
     aws_api_gateway_integration_response.options["root"]
     aws_api_gateway_method.chat_post
     aws_api_gateway_method.options["chat"]
     aws_api_gateway_method.options["root"]
     aws_api_gateway_method_response.options["chat"]
     aws_api_gateway_method_response.options["root"]
     aws_api_gateway_resource.chat
     aws_api_gateway_rest_api.chatbot
     aws_api_gateway_stage.prod
     aws_cloudfront_distribution.website
     aws_cloudfront_origin_access_control.website
     aws_cloudwatch_log_group.chat_lambda
     aws_cognito_user.allowed[0]
     aws_cognito_user_pool.chatbot
     aws_cognito_user_pool_client.chatbot
     aws_iam_role.chat_lambda
     aws_iam_role_policy.chat_lambda_bedrock
     aws_iam_role_policy_attachment.chat_lambda_basic
     aws_lambda_function.chat
     aws_lambda_permission.api_gateway
     aws_s3_bucket.website
     aws_s3_bucket_cors_configuration.website
     aws_s3_bucket_policy.website
     aws_s3_bucket_public_access_block.website
     aws_s3_object.config_js
     aws_s3_object.frontend["assets/index-CcxwEGk7.css"]
     aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]
     aws_s3_object.index_html
     ```
     - 月額試算：1 か月の質問数を90,000（利用者 100 人 × 1 日 30 回 × 30 日 = 90,000 回）、1 回あたりの入力は7 tokens、出力は172 tokensと仮定する。2026年12月12日時点において、`Amazon Nova Lite`の100万トークンあたりの単価は、入力トークンが0.06 USD、出力トークンが0.24 USDであった。したがって、月額試算は3.753 USDとなる。

     $$
     \begin{aligned}
     (\text{月額推定費用})
     &= 90,000 \times \frac{7 \times 0.06 + 172 \times 0.24}{1,000,000} \\
     &= 3.753 \text{ USD}
     \end{aligned}
     $$
     
- AI ツールを使った箇所と、自分で確かめた範囲：AIツールは使用しなかった。モデルの出力および入出力トークン数を確認した。
- 気づき・疑問：入力トークン数だけでなく、出力トークン数も減少することに気づいた。今回試したような簡単な質問に対応するだけであれば、`us.amazon.nova-micro-v1:0`で十分だと考える。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：モデルを`us.amazon.nova-micro-v1:0`に変更した。
- plan の差分（最後の行と、変わるリソース）：モデルだけが変わった。
```text
0 to add, 1 to change, 0 to destroy.

Changes to Outputs:
  ~ model_id                   = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
```
- 変更の前後の結果（同じ質問での違い）：回答内容に大差はなかった。入出力トークン数および月額試算（月間90,000回の質問を仮定）を行った結果を以下に示す。なお、2026年12月12日時点において、`Amazon Nova Micro`の100万トークンあたりの単価は、入力トークンが0.035 USD、出力トークンが0.14 USDであった。モデルを`us.amazon.nova-micro-v1:0`に変更したことで、出力トークンだけでなく、入力トークンも少なくなった。

| 質問内容 | モデル | 入力トークン数 | 出力トークン数 | 月額推定費用 |
|---|---|---:|---:|---:|
| 何を質問できますか。 | Amazon Nova Lite | 7 | 172 | 3.753 USD |
| 何を質問できますか。 | Amazon Nova Micro | 7 | 120 | 1.53405 USD |
| 現時点でのAIの課題を教えてください。 | Amazon Nova Lite | 195 | 512 | 12.1122 USD |
| 現時点でのAIの課題を教えてください。 | Amazon Nova Micro | 143 | 396 | 5.44005 USD |

- 戻し方と、戻した結果：`terraform.tfvars`を編集し、モデルを元に戻した後に、以下のコマンドを実行した。「Apply complete! Resources: 0 added, 1 changed, 0 destroyed.」を確認した。
```bash
cd simplechat/terraform
terraform plan -out=day7.tfplan
terraform apply day7.tfplan
```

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
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-123456789123-us-east-1 を削除しました。
