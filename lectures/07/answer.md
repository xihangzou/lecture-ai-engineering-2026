# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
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

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E255JTSHSQ5PWX`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401 `
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-03T09:06:54.326000+00:00 2026/12/03/[$LATEST]<LOG_STREAM_ID> Using model: us.amazon.nova-lite-v1:0
2026-12-03T09:06:55.446000+00:00 2026/12/03/[$LATEST]<LOG_STREAM_ID> Bedrock response: {"output": {"message": {"content": [{"text": "1+1 is equal to 2. This is a basic arithmetic operation that falls under the branch of mathematics known as arithmetic. The concept of addition is one of the fundamental operations that is taught early in education and is used in a wide range of real-world applications, from simple tasks such as counting objects to more complex calculations in fields such as engineering, finance, and science. In this particular case, the operation of adding 1 and 1 together results in a sum of 2, which can be represented numerically as \"2\" or verbally as \"two\"."}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 7, "outputTokens": 117, "totalTokens": 124, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-03T09:06:55.467000+00:00 2026/12/03/[$LATEST]<LOG_STREAM_ID> REPORT RequestId: <REQUEST_ID>    Duration: 2969.49 ms    Billed Duration: 3313 ms    Memory Size: 128 MB Max Memory Used: 90 MB  Init Duration: 343.07 ms
```

- 気づき・疑問：
plan を先に読むと、作られる数が 36 であることや、Lambda に付く権限の範囲を、適用の前に目で確かめられた。
想定外の削除や、広すぎる権限が出たら、その場で止められると感じた。
Codespaces を止めても、AWS の料金は止まらないと資料に書いてあった。
基礎の記録を書いたあと、2026年12月3日に公式の手順で片付けた。
画面の URL を知っているだけでは、チャットは使えなかった。
招待したメールアドレスでログインし、新しいパスワードを設定してから、質問が通った。
短い質問として、1 足す 1 はいくつかと送った。返ってきた回答は、答えが 2 であることと、それが基本的な算術であることの説明だった。
ログイン前の curl は 401 になり、そのときの Lambda のログには行が増えなかった。
認証の失敗は、API Gateway の手前で止まっていると思った。
自分のアカウントで Bedrock が使えないときは、共有の Bedrock に切り替わると資料にあった。
切り替わったときは、ログに Switching の行が出るかを見ておきたい。
この共有の仕組みは授業用で、最終課題では使えない点が気になった。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：
公式の手順でフォークを同期し、lec07 ブランチの Codespaces から初回デプロイした。
plan を読んでから apply し、公開した画面でログインした。
新しいパスワードを設定したあと、短い質問を送り、回答が返ることを確かめた。
ログイン前の API 呼び出しが 401 になることと、Lambda のログも確かめた。
基礎として、動作、公開範囲、構成、推論の月額試算を記録した。
公式の手順で terraform destroy を行い、state 用のバケットも削除した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
動作：STEP 5 で、1 足す 1 はいくつかと短い質問を送った。返ってきた回答は、答えが 2 であることと、それが基本的な算術であることの説明だった。ログの時刻は 2026-12-03T09:06:54.326000+00:00 で、日本時間の 2026年12月3日 18時06分ごろだった。使ったモデルは `us.amazon.nova-lite-v1:0` だった。入力トークンは 7、出力トークンは 117 だった。Lambda の実行時間は 2969.49 ミリ秒で、課金対象時間は 3313 ミリ秒だった。メモリサイズは 128 MB で、最大使用量は 90 MB だった。
公開範囲：画面の URL は、知っている人なら配信された画面自体は開ける。ただしチャットの API は、ログインのトークンが無いと 401 になる。画面からのサインアップはできない。ログインできるのは、設定に書いたメールアドレスだけである。URL そのものはここには書かない。
構成：画面の配信は CloudFront が担う。画面ファイルの保存は S3 である。利用者の認証は Cognito である。API の入口は API Gateway である。アプリの処理は Lambda が行い、回答の生成は Bedrock が行う。ログは CloudWatch Logs に残る。state の保存先として、S3 バケットを別に 1 つ使っている。`terraform state list` の一覧は次のとおり。データソースが 8、管理対象のリソースが 36 だった。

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
aws_s3_object.frontend["assets/index-Ccw6Egk7.css"]
aws_s3_object.frontend["assets/index-Y957WWcr.js"]
aws_s3_object.index_html
```
月額試算：1 か月の質問数は、利用者 100 人、1 日 10 回、20 日で 20,000 回と仮定した。1 回あたりのトークン数は、STEP 5 のログの usage を使い、入力 7、出力 117 とした。モデルは `us.amazon.nova-lite-v1:0` である。2026年12月3日に、Amazon Bedrock の料金ページで単価を確認した。対象は、Pricing for Understanding Models の Geo Cross-region inference and in-region、Standard Tier、US East (N. Virginia) の Amazon Nova Lite である。入力単価は、100万トークンあたり 0.06 ドルだった。出力単価は、100万トークンあたり 0.24 ドルだった。推論の月額は、20000 ×（7 × 0.06／1,000,000 ＋ 117 × 0.24／1,000,000）で 0.57 ドルと計算した。これは無料利用枠を引く前の金額である。Lambda や API Gateway、CloudFront、S3、CloudWatch Logs にも、利用量に応じた料金が別途かかる。
- AI ツールを使った箇所と、自分で確かめた範囲：
AI ツールに、公式の手順とライブで得た plan、apply、curl、Lambda のログを渡して、answer.md の下書きを作ってもらった。
自分では、Codespaces で公式のコマンドを実行し、plan の最後の行、apply の最後の行、curl の 1 行目、ログイン後の回答、Lambda のログを目で確かめた。
ログのトークン数は、自分で見てから月額試算に書いた。
料金ページの単価は、2026年12月3日に Amazon Bedrock の料金ページで確認して埋めた。提出前に、同じページを自分でもう一度見て確かめる。
下書きのままの数字は使わない。
- 気づき・疑問：
plan を先に読むと、作られる数や権限の範囲を、適用の前に確かめられた。
画面の URL を知っているだけでは、チャットは使えなかった。ログインしてから質問が通った。
会話を続けると、過去のやり取りも入力トークンに入る。
月額の見積もりは、1 回の短い質問だけを使うと、実際より小さく出そうで気になった。
Codespaces を止めても、AWS の料金は止まらない。基礎の記録を書いたあと、2026年12月3日に公式の手順で片付けた。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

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
- `terraform destroy` の最後の行：`Destroy complete! Resources: 36 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット <STATE_BUCKET> を削除しました。`
