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
- STEP 4 の `cloudfront_distribution_id`：E3K0FDN97Y5T16

- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-02T02:22:37.147000+00:00 2026/12/02/[$LATEST]a0bf4b0ad6f74fa49ffb69e0349284fe Using model: us.amazon.nova-lite-v1:0
2026-12-02T02:22:40.512000+00:00 2026/12/02/[$LATEST]a0bf4b0ad6f74fa49ffb69e0349284fe Bedrock response: {"output": {"message": {"content": [{"text": "クラウドとは、インターネットを通じて共有されるコンピューターのリソースやサービスを指します。クラウドコンピューティングとも呼ばれ、様々な形態がありますが、一般的には以下のような特徴があります：\n\n1. **オンデマンドの自己サービス**：ユーザーは必要な時にインターネットを通じてサービスを利用でき、必要な分だけを利用できます。\n\n2. **幅広いネットワークアクセス**：クラウドサービスは、様々なデバイスや場所からアクセス可能です。\n\n3. **リソースのプーリング**：サービス提供者は、複数のユーザーのリソースを複数の物理的なサーバーやストレージプールに分散させ、ユーザーはそれを選択できます。\n\n4. **迅速なElasticity（弾力性）**：サービスの提供は、ユーザーの需要に応じて自動的に拡張または縮小できます。\n\n5. **測定サービス**：サービスの使用量は監視され、透明性があり、使用量に基づいて課金されることが多い。\n\nクラウドサービスは大きく分けて3つの形態に分かれています：\n\n1. **IaaS（Infrastructure as a Service）**：仮想化されたコンピューティングリソース（サーバー、ストレージ、ネットワークなど）を提供します。ユーザーはオペレーティングシステムやアプリケーションを自分で管理します。\n\n2. **PaaS（Platform as a Service）**：開発プラットフォームや開発ツールを提供し、ユーザーはアプリケーションの開発やデプロイに集中できます。\n\n3. **SaaS（Software as a Service）**：アプリケーション自体を提供し、ユーザーはインターネットを通じてアプリケーションを使用します（例：Google Workspace、Microsoft 365など）。\n\nクラウドは、柔軟性、コスト削減、拡張性などの利点から多くの企業や個人に利用されています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 7, "outputTokens": 385, "totalTokens": 392, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-02T02:22:40.528000+00:00 2026/12/02/[$LATEST]a0bf4b0ad6f74fa49ffb69e0349284fe REPORT RequestId: a7ce5c09-998d-47e2-8270-48f99a3e4d8a    Duration: 5181.08 ms    Billed Duration: 5535 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 353.41 ms
```

- 気づき・疑問：
  - 入力7トークンに対して、出力は385トークン（約55倍）。 出力の単価は入力の4倍なので、費用のほとんどは「回答の長さ」で決まる
  - 1回の回答に約5秒。 講義の「同時に処理中の数 ＝ 到着数 × 応答時間」で考えると、毎秒2件の質問なら常に約10件を同時処理している計算となる

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：実装
- やったこと：
  - 基礎：初回デプロイ（plan確認→apply）、公開URLでのログイン・回答・401・ログの確認、terraform state listによる構成の整理、公式単価での月額試算
  - 実装：index.py にシステムプロンプトを追加して再デプロイし、同じ質問で前後を比較。その後、元に戻した
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-12-02T02:22:37（UTC）、モデル Nova Lite、入力：7・出力：385トークン、実行時間 約5.2秒
  - 公開範囲：画面URLは誰でも開けるが、ログインできるのは allowed_emails の1人だけ。サインアップ不可。ログインなしでAPIを呼ぶと401

  - 構成：
    | 役割 | AWSのサービス | 主なリソース |
    |---|---|---|
    | 画面の配信（CDN） | CloudFront | aws_cloudfront_distribution.website |
    | 画面ファイルの保存 | S3 | aws_s3_bucket.website、aws_s3_object.* |
    | 利用者の認証 | Cognito | aws_cognito_user_pool.chatbot、aws_cognito_user.allowed[0] |
    | APIの入口 | API Gateway | aws_api_gateway_rest_api.chatbot、aws_api_gateway_authorizer.cognito |
    | アプリの処理 | Lambda | aws_lambda_function.chat |
    | 回答の生成（権限） | Bedrock ＋ IAM | aws_iam_role_policy.chat_lambda_bedrock |
    | ログ | CloudWatch Logs | aws_cloudwatch_log_group.chat_lambda |

  - 月額試算：1.86 USD／月
      - 【範囲】Bedrockの推論費用のみとする。Lambda・API Gateway・CloudFront・S3・CloudWatch Logsの費用は含まない
      - 【前提】月あたりの問合せ件数:20,000回（50人×20回×20日）
      - 【前提】100万トークンあたりの単価：入力 0.06 USD・出力 0.24 USD（バージニア北部・地理的クロスリージョン・Standard、2026-12-02確認）
      - 【計算式】20,000回 ×（7 × 0.06 ＋ 385 × 0.24）÷ 1,000,000 ≒ 1.86 USD／月
        → 費用の99.5%以上を出力が占めているので、出力の長さを制御する工夫をすることでコストの抑制が見込まれる

- AI ツールを使った箇所と、自分で確かめた範囲：
  - AIを使った箇所：表の素案作成・評価、単価の記載箇所の確認、検算、変更案（プロンプトの文面と挿入箇所）の提案
  - 自分で実施・確認した箇所：表の整理、コマンドの実行とファイル編集、表と実データ（state一覧・ログ）の照合、単価の確認と計算、前後比較の評価と考察

- 気づき・疑問：
  - コストと利便性のバランスは、実装要件時の論点になると実感。その際、バージョンアップに伴うコストリスクも加味した方が良いと思った

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：index.py にシステムプロンプトを追加
  ■ 追加プロンプト
  "system": [{"text": "Markdown記法（**や#など）を使わず、プレーンテキストで簡潔に答えてください。"}]
  
  ■ 理由：下記2点を検証するため
  ① 回答の ** がそのまま表示される問題が、指示で解消するかを検証
  ② 費用の99%を占める出力が、指示で減るか（費用が下がるか）を検証
  
- plan の差分（最後の行と、変わるリソース）：Plan: 0 to add, 1 to change, 0 to destroy.
aws_lambda_function.chat の source_code_hash を更新（in-place）

- 変更の前後の結果（同じ質問での違い）：
入力トークン数が増加し、出力トークン数が減少した。その結果、１回あたりのコストが約75%減少した。
出力結果は非常に読みにくくなっているため、費用が増加してでも読みやすさ（ユーザーの利便性）を取るか、費用を抑えるかは実装時の協議ポイントになると認識した

| 項目 | 変更前 | 変更後 | 変化 |
|---|---|---|---|
| 入力トークン | 7 | 36 | ＋29（足した指示の分） |
| 出力トークン | 385 | 89 | 約77%減 |
| 実行時間 | 約5.2秒 | 約3.1秒 | 約41%短縮 |
| ** の表示 | あり | なし | 解消 |
| 読みやすさ | 箇条書きで読みやすい | 一段落で読みにくい | 悪化 |
| 1回あたりの費用 | 0.0000928ドル | 0.0000235ドル | 約75%減 |
| 月額（20,000回） | 約1.86ドル | 約0.47ドル | 約75%減 |

- 戻し方と、戻した結果：
  戻し方：git restoreコマンドで変更前のバージョンに戻した後、apply、およびBedrock LLM チャットボット上で出力結果を確認した
  チャット上での質問はこれまでと同様「クラウドとは何？」で実施
  
  結果：
  - plan は Plan: 0 to add, 1 to change, 0 to destroy.、source_code_hash が変更前の値（97za...）に戻った。
  - チャットボット上、変更前と同様、"**"（Markdown形式）で出力された。しかし、最初の回答と文章が異なった
  - 最初は「5つの特徴＋3つの形態」、今回は「3つの形態＋4つの利点」。講義中でも述べられていたが、同じ質問を数回ずつ送って平均・中央値で妥当性を検証する必要がある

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