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
- STEP 4 の `cloudfront_distribution_id`：E2SNUA2DPWU694
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-07T07:32:13.207000+00:00 2026/12/07/[$LATEST]da6326f959ab4b80ae714599fc1695c2 Using model: us.amazon.nova-lite-v1:0

2026-12-07T07:32:15.364000+00:00 2026/12/07/[$LATEST]da6326f959ab4b80ae714599fc1695c2 Bedrock response: {"output": {"message": {"content": [{"text": "DNA, or deoxyribonucleic acid, is a complex molecule that contains the genetic information necessary for the growth, development, functioning, and reproduction of all living organisms and many viruses. Here are some key points about DNA:\n\n1. **Structure**:\n   - DNA is composed of two long strands that form a double helix.\n   - Each strand is made up of nucleotides, which are the building blocks of DNA.\n   - A nucleotide consists of a sugar molecule (deoxyribose), a phosphate group, and a nitrogenous base.\n\n2. **Nitrogenous Bases**:\n   - There are four types of nitrogenous bases in DNA: adenine (A), thymine (T), guanine (G), and cytosine (C).\n   - Base pairing occurs specifically: adenine pairs with thymine (A-T), and guanine pairs with cytosine (G-C).\n\n3. **Function**:\n   - DNA carries genetic instructions used in the growth, development, functioning, and reproduction of all known living organisms.\n   - It encodes the information needed to make proteins and other essential molecules.\n\n4. **Replication**:\n   - DNA replication is the process by which a cell duplicates its DNA before cell division.\n   - This ensures that each new cell receives an identical copy of the DNA.\n\n5. **Genetic Information**:\n   - Genes are specific sequences of DNA that contain the instructions for making proteins.\n   - Variations in DNA sequences can lead to different traits and characteristics.\n\n6. **Importance**:\n   - DNA is crucial for inheritance, as it is passed from parents to offspring.\n   - It also plays a vital role in evolution, as mutations and variations in DNA can lead to changes in species over time.\n\nDNA is often referred to as the \"blueprint\" of life due to its fundamental role in encoding the genetic information that directs all life processes."}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 4, "outputTokens": 390, "totalTokens": 394, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}

2026-12-07T07:32:15.368000+00:00 2026/12/07/[$LATEST]da6326f959ab4b80ae714599fc1695c2 REPORT RequestId: 2a2763f5-6a12-4b2a-9fe4-717480a51a90     Duration: 3934.36 ms     Billed Duration: 4286 ms        Memory Size: 128 MB      Max Memory Used: 90 MB  Init Duration: 351.62 ms

```

- 気づき・疑問：Terraformを利用することで、36個のAWSリソースを一括して構築できた。また、Cognitoによる利用者認証が正常に機能し、未認証のAPIアクセスに対して401エラーが返ることを確認した。CloudWatch Logsから、使用したモデル、入出力トークン数、実行時間、メモリ使用量などを確認できた。これらの情報が、アプリケーションの動作確認や運用コストの試算に活用できることを学んだ。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：Terraformを用いてAWS上にチャットアプリケーションを構築し、ログイン、AIによる回答生成、未認証APIへのアクセス制限、CloudWatch Logsによる実行ログの確認を行った。また、terraform state listを実行してAWSリソースの構成を確認し、取得したトークン数から月額推論費用を試算した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
動作
・質問：What is DNA?
・使用モデル：us.amazon.nova-lite-v1:0
・DNAの構造、機能、複製などについて正常に回答が生成された。
・入力トークン数：4
・出力トークン数：390
・合計トークン数：394
・Duration：3934.36 ms
・Billed Duration：4286 ms
・Memory Size：128 MB
・Max Memory Used：90 MB
・stopReason：end_turn
公開範囲
・CloudFrontを通じてログイン画面にアクセスできる。
・Cognitoによって利用者認証が行われ、利用者は管理者によって登録されたユーザーに限定される。
・未認証のAPIアクセスではHTTP/2 401が返ることを確認した。
・S3バケットはパブリックアクセスを制限している。
構成
・S3：フロントエンドのファイルの保存
・CloudFront：フロントエンドの配信
・Cognito：ユーザー認証
・API Gateway：APIの公開と認証
・Lambda：バックエンド処理
・Bedrock：生成AIによる回答生成
・IAM：アクセス権限の管理
・CloudWatch：実行ログの保存・監視
・Terraform：AWSリソースの構築・管理
月額試算
・利用者数：100人
・1人あたりの質問数：10回／日
・月間利用日数：20日
・月間質問数：100 × 10 × 20 = 20,000回
・入力単価：0.06ドル／100万トークン
・出力単価：0.24ドル／100万トークン
・月間入力トークン数：4 × 20,000 = 80,000
・月間出力トークン数：390 × 20,000 = 7,800,000
・入力費用：0.0048ドル
・出力費用：1.872ドル
・月額推論費用：1.8768ドル（約1.88ドル）
・参考：https://aws.amazon.com/bedrock/pricing/
・無料枠やその他のAWSサービスの料金は考慮していない。
- AI ツールを使った箇所と、自分で確かめた範囲：ChatGPTを用いてコマンドの意味、AWSの各サービスの役割、実行ログの解釈および月額費用の計算方法を確認した。実際のデプロイ、チャットアプリへのログイン、AIへの質問、APIへのアクセス、ログの取得およびAWSリソース一覧の確認は、自分でコマンドを実行して確認した。
- 気づき・疑問：複数のAWSサービスを組み合わせることで、認証機能を備えた生成AIアプリケーションを構築できることを学んだ。また、入力・出力トークン数によって推論費用が変化することを理解した。今回の試算では出力トークンにかかる費用の割合が大きかったため、回答の長さを制御することで運用コストを削減できるのではないかと考えた。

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
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
