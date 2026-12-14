# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->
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

  # aws_lambda_permission.api_gateway will be created
  + resource "aws_lambda_permission" "api_gateway" {
      + action              = "lambda:InvokeFunction"
      + function_name       = "simplechat-chat"
      + id                  = (known after apply)
      + principal           = "apigateway.amazonaws.com"
      + region              = "us-east-1"
      + source_arn          = (known after apply)
      + statement_id        = "AllowAPIGatewayInvoke"
      + statement_id_prefix = (known after apply)
    }

- STEP 3 の plan の最後の行：
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text

```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`："EYRM2KKV36GTT"

- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
HTTP/2 401 
content-type: application/json
content-length: 26
date: Sun, 13 Dec 2026 22:20:53 GMT
x-amz-apigw-id: IWEK4GUyoAMEREQ=
x-amzn-requestid: 6cd86dce-6f8c-4016-996e-efe30eed52b2
access-control-allow-origin: *
access-control-allow-headers: Content-Type,X-Amz-Date,Authorization,X-Api-Key,X-Amz-Security-Token
x-amzn-errortype: UnauthorizedException
x-cache: Error from cloudfront

x-amz-cf-pop: SIN2-P11
x-amz-cf-id: Fyb9b6sfjBsjwdbpO8Wwv75wNJGY7H4ojjFFSj6PCen_xpk7NOCBng==

- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：Using model: us.amazon.nova-lite-v1:
0REPORT RequestId: e6b4ca5c-56ba-46af-b0a1-7147c348cdfe Duration: 2632.59 ms Billed Duration: 3047 ms  Memory Size: 128 MB Max Memory Used: 90 MB  Init Duration: 414.35 ms
Bedrock response: {"output": {"message": {"content": [{"text": "宿題のお手伝いができて光栄です！具体的にどのような宿題なのか教えていただければ、可能な範囲でお手伝いさせていただきます。例えば、数学の問題、文章の作成や編集、歴史の研究など、何でも構いません。何から始めればいいか分からない場合も、一緒に考えましょう！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 50, "outputTokens": 78, "totalTokens": 128, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
```text

```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：
- AWS SSO（プロファイル `lecture-practical-ai-engineering`）でログインし、S3 バケットに Terraform の state 保存先を作成した。
  - フロントエンド（React）をビルドし、Terraform で全 36 リソース（CloudFront, S3, Cognito, API Gateway, Lambda, Bedrock 権限, CloudWatch Logs）を `us-east-1` にデプロイした。
  - 公開 URL から仮パスワードで初回サインイン・パスワード変更を行い、チャット応答と CloudWatch Logs、および未認証リクエストが 401 で拒否されることを確認した。
- 基礎の記録（動作・公開範囲・構成・月額試算）：
  1. **動作**
     - 実行日時：STEP 5 の動作確認時に実行（CloudWatch Logs `RequestId: e6b4ca5c-56ba-46af-b0a1-7147c348cdfe`）
     - 使用モデル：`us.amazon.nova-lite-v1:0`
     - トークン数（2往復目の質問時）：入力 `50` tokens / 出力 `78` tokens（合計 `128` tokens、`stopReason: end_turn`）
     - 実行時間：`Duration: 2632.59 ms`（コールドスタート時 `Init Duration: 414.35 ms`、`Billed Duration: 3047 ms`、最大メモリ使用量 `90 MB` / 割当 `128 MB`）
  2. **公開範囲**
     - **画面の URL（CloudFront）**：URL を知るユーザーはログイン画面まではアクセスできるが、チャット画面の利用には認証が必須。
     - **API（API Gateway）**：Cognito Authorizer により認証トークンを検証しており、トークンなしの `POST /chat` リクエストは `401 Unauthorized` で拒否される（Lambda は起動しない）。
     - **サインアップ（Cognito）**：画面上に新規登録（Create Account）機能はなく、`allow_admin_create_user_only = true` の設定により `allowed_emails` に登録された招待ユーザーのみログイン可能。
  3. **構成（`terraform state list` との対応）**
     - **画面の配信（CDN）**：`aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website`
     - **画面ファイルの保存**：`aws_s3_bucket.website`、`aws_s3_object.index_html`、`aws_s3_object.config_js`、`aws_s3_object.frontend[...]`（およびバケットポリシー・CORS・パブリックアクセスブロック）
     - **利用者の認証**：`aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]`
     - **API の入口**：`aws_api_gateway_rest_api.chat`、`aws_api_gateway_stage.prod`、`aws_api_gateway_authorizer.cognito` など
     - **アプリの処理**：`aws_lambda_function.chat`、`aws_iam_role.chat_lambda`、`aws_lambda_permission.api_gateway`
     - **回答の生成**：Amazon Bedrock（`us.amazon.nova-lite-v1:0`）、`aws_iam_role_policy.chat_lambda_bedrock`
     - **ログ**：`aws_cloudwatch_log_group.chat_lambda`
  4. **月額試算（推論コスト）**
     - **前提条件**：
       - 月間質問数：利用者 100 人 × 1 日 10 回 × 20 営業日 = `20,000` 回/月
       - 1 回あたりの平均トークン数（STEP 5 ログ実績より）：入力 `50` tokens / 出力 `78` tokens
       - モデル単価（Amazon Nova Lite / `us-east-1` オンデマンド）：入力 `$0.00006` / 1,000 tokens、出力 `$0.00024` / 1,000 tokens
     - **計算式**：
       - 1 回あたりの推論単価：$50 \times \frac{\$0.00006}{1,000} + 78 \times \frac{\$0.00024}{1,000} = \$0.000003 + \$0.00001872 = \$0.00002172$
       - 月額推論費用（20,000 回）：$20,000 \times \$0.00002172 = \$0.4344$（約 **0.43 ドル/月**、無料利用枠控除前）
       - ※別途、Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の利用量に応じた従量課金がかかるが、小規模利用では多くが AWS 無料利用枠内に収まる。
- AI ツールを使った箇所と、自分で確かめた範囲：
  - **AI ツールを使った箇所**：コマンド手順の確認、エラー原因の特定、およびログ数値からの月額試算の検算と記録文面の整理。
  - **自分で確かめた範囲**：AWS SSO ログイン、`terraform plan` / `apply` の実行結果、公開 URL でのパスワード変更とチャット応答、未認証 `curl` での 401 応答、CloudWatch Logs と `terraform state list` の実出力の確認。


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

- いつ片付けたか：完了済み（基礎課題提出後に実施）
- destroy の最後の行：`Destroy complete! Resources: 36 destroyed.`
- state 用バケットの削除：削除スクリプト（`delete-state-bucket.sh`）を実行し、削除完了を確認済み