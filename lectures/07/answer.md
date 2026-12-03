# 第7回 解答

## 演習

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック：

初回の plan で確認した主な項目を抜粋する。完全なブロックの原文は手元の初回記録から補記する。

```text
# aws_lambda_function.chat will be created
runtime          = "python3.14"
memory_size      = 128
timeout          = 30
source_code_hash = "wLaoooYIl62rRhr3LpcUN2ME5TSAPDCbkJJ6kz9TmP8="
MODEL_ID         = "us.amazon.nova-lite-v1:0"
```

- STEP 4 の apply の最後の行：初回デプロイ後の state list と画面の動作は確認した。apply の最終行の原文は未記録。
- STEP 4 の `cloudfront_distribution_id`：E1N3RWN0B3PHI4
- STEP 5 のログイン前の API の結果：`HTTP/1.1 401 Unauthorized`
- STEP 5 の Lambda のログ（必要部分の抜粋）：

```text
Using model: us.amazon.nova-lite-v1:0
stopReason: max_tokens
usage: inputTokens=12, outputTokens=512, totalTokens=524
REPORT: Duration: 6042.87 ms  Billed Duration: 6464 ms  Memory Size: 128 MB  Max Memory Used: 90 MB  Init Duration: 420.21 ms
```

- 気づき・疑問：AWS SSO で認証し、Terraform の plan を保存してから apply することで、実行前に変更範囲を確認できた。Windows PowerShell では `terraform init "-backend-config=backend.hcl"` と `terraform plan "-out=day7.tfplan"` のように引数全体を引用符で囲む必要があった。ログインと HTTP の成功だけでは、回答の正確性を保証できないことも確認した。

## 宿題

- どこまで進んだか：発展2（2-1、2-2）
- やったこと：初回デプロイと認証確認、出力上限の変更と復元、Gemini API への切り替えと復元、Lambda のバージョン・エイリアスによるカナリア配信、全面切り替え、切り戻し、ドリフトの確認、AI エージェントによる承認付きデプロイを行った。
- 基礎の記録：
  - 動作：2026年12月3日 23時15分頃（JST）、Nova Lite に MCP と Function Calling の違いを質問した。入力12、出力512、合計524トークン、Lambda実行時間6042.87ms。回答では MCP を Microsoft Cloud Platform と誤認し、出力上限で終了した。
  - 公開範囲：CloudFront の画面は公開されているが、S3 のオリジンは非公開で、API には Cognito の認証が必要。未認証の POST は 401 となった。セルフサインアップは無効で、許可された利用者のみログインできる構成である。
  - 構成：CloudFront と S3 がフロントエンド配信、Cognito が利用者認証、API Gateway が API の入口、Lambda が会話処理、Bedrock がモデル推論、CloudWatch Logs が実行ログを担う。Terraform state は専用 S3 バケットで管理した。
  - 月額試算：利用者100人 × 1日10回 × 月20日 = 月20,000回。1回当たり入力12・出力512トークンと仮定する。Nova Lite のオンデマンド単価を100万トークン当たり入力0.06 USD、出力0.24 USD として、20,000 × (12 × 0.06 + 512 × 0.24) / 1,000,000 = 月2.472 USD。単価の根拠は AWS 公式の[料金ページ](https://aws.amazon.com/bedrock/pricing/)および[料金比較例](https://aws.amazon.com/blogs/machine-learning/effective-cost-optimization-strategies-for-amazon-bedrock/)（後者は2025年5月21日時点）。これは無料枠適用前の推論のみの概算で、最新の実請求単価・共有 Bedrock 経由の課金先は未確認。会話履歴による入力増加、Lambda、API Gateway、CloudFront、S3、CloudWatch Logs などの料金は含まない。
- AI ツールを使った箇所と、自分で確かめた範囲：ChatGPT を手順の整理、PowerShell コマンドの作成、結果の比較、提出文の整理に使用した。2-1 までは自分でターミナルの操作、plan の確認、適用、画面とログの確認を行った。2-2 は GitHub Copilot の Agent モードを使用し、実行コマンドと各承認段階の報告を確認した。AI の最初の全面切り替え提案は保留し、追加の品質検証を指示してから切り戻しを承認した。
- 気づき・疑問：インフラの正常性と LLM の回答品質は別々に評価する必要がある。短い質問では検出できない問題があり、出力上限、終了理由、回答の正確性・完全性を実際の利用を想定した質問で確かめる必要がある。

### 実装 の記録

- 変更したところと理由：`simplechat/lambda/index.py` の `maxTokens` を512から1024へ変更し、途中で回答が切れる問題を検証した。
- plan の差分：`Plan: 0 to add, 1 to change, 0 to destroy.`。`aws_lambda_function.chat` の `source_code_hash` が変更された（コード更新）。
- 変更の前後の結果：同じ質問（MCPとFunction Callingの違いを日本語で説明してください。）を新規会話で送った。

| 項目 | 変更前 | 変更後 |
|---|---:|---:|
| 出力上限 | 512 | 1024 |
| 入力トークン | 12 | 12 |
| 出力トークン | 512 | 686 |
| 合計トークン | 524 | 698 |
| stopReason | max_tokens | end_turn |
| Duration (ms) | 6042.87 | 6073.28 |
| 最大メモリ (MB) | 90 | 90 |

2026年12月4日 0時08分頃（JST）の変更後の回答では途中切れが解消したが、MCP の意味の誤認は解消しなかった。各条件1回の測定で、一般的な速度・品質差は断定できない。

- 戻し方と、戻した結果：`git restore` で `index.py` を元に戻し、保存した plan を適用した。plan は `0 to add, 1 to change, 0 to destroy` であり、初回と同じ source_code_hash へ戻る差分を確認した。

### 発展1 の記録

- 接続先と、使ったモデル：Google Gemini API、`gemini-3.5-flash-lite`。
- API の仕様：`POST /v1beta/models/gemini-3.5-flash-lite:generateContent` に `x-goog-api-key` ヘッダーを付ける。Bedrock の `messages`、`content`、`assistant`、`inferenceConfig` を、Gemini の `contents`、`parts`、`model`、`generationConfig` へ変換した。応答の `candidates` からテキスト、`usageMetadata` からトークン数、`finishReason` から終了理由を取得した。画面との会話履歴の形式は維持した。
- API キーの渡し方：AWS CLI で Secrets Manager に保存し、Terraform には値ではなくシークレットの ARN を渡した。Lambda の IAM ポリシーを対象シークレットの `secretsmanager:GetSecretValue` に限定し、取得したキーを実行環境内でキャッシュした。キーの値はコード・Git・Terraform state に直接記録しなかった。HTTP 通信には Python 標準ライブラリを使用した。
- 観測した失敗と、その原因・修正の根拠：最初の直接 API 呼び出しは HTTP 400 で失敗した。キー入力不備の可能性を考え、キーを再入力し、HTTP ステータスとエラー本文を確認できるコマンドで再試行した。400 の厳密な原因は未特定。Lambda 経由では後述の成功結果を確認した。
- 動作の結果：plan は `1 to add, 1 to change, 0 to destroy`（Gemini 用 IAM ポリシー追加、Lambda 更新）。2026年12月4日 0時38分頃（JST）、前と同じ質問に回答が返った。

```text
Using model: gemini-3.5-flash-lite
Gemini response: {"finishReason":"MAX_TOKENS","usageMetadata":{"promptTokenCount":12,"candidatesTokenCount":508,"totalTokenCount":520}}
REPORT: Duration: 20121.72 ms  Billed Duration: 20474 ms  Memory Size: 128 MB  Max Memory Used: 91 MB  Init Duration: 351.92 ms
```

Gemini は MCP を Model Context Protocol と正しく解釈したが、回答が途中で切れた。Nova Lite の上限512時と比べて今回の実行時間は長かった。各条件1回の測定で、異なるモデルのトークン数の定義も同一とは限らない。

- 元に戻した結果：`index.py` と `lambda.tf` を復元し、`model_id` を Nova Lite に戻した。plan は `0 to add, 1 to change, 1 to destroy`（Lambda 更新、Gemini 用 IAM ポリシー削除）。復元後の動作確認を行って発展2へ進んだ。Secrets Manager のシークレットは片付けまで保持した。

### 発展2 の記録

- 2-1 判断の基準（Green を出す前に決めたもの）：エラー0件、コールドスタートを除いた平均実行時間が Blue の2倍以内、質問に沿った回答、途中切れなし、Green の観測数3件以上。不足する場合は追加測定する。
- 2-1 Green の変更：Blue v1（Nova Lite）に対して、Green v2（Nova Micro）を作成。`live` エイリアスにより Blue 90%、Green 10% の配信を行った。
- 2-1 各段階の plan の最後の行：

| 段階 | plan | 主な差分 |
|---|---|---|
| エイリアス化 | 3 add, 3 change, 2 destroy | Lambda publish、alias 作成、API Gateway 統合先・ステージ更新、許可とデプロイの置換 |
| カナリア | 0 add, 2 change, 0 destroy | Lambda と alias 更新 |
| 全面切り替え | 0 add, 1 change, 0 destroy | alias の主バージョンを2へ変更、重み付け解除 |
| 切り戻し | alias のみを v1 に戻す | 保存 plan を使用（最終行原文は未記録） |

- 2-1 カナリアの結果：`Hello` で初回30回、追加30回を行った。初回は Blue 29、Green 1、追加は Blue 26、Green 4。合計 Blue 55、Green 5、HTTP 200 は60件。途中で同じ PowerShell 配列を二重集計していたことに気づき、初回の記録と追加分を分け、CloudWatch の実行数（v1:56件、v2:5件、カナリア前の動作確認を含むと考えられる）とも照合した。

| 項目 | Blue v1 | Green v2 |
|---|---:|---:|
| カナリア件数 | 55 | 5 |
| ログの非コールド件数 | 55 | 4 |
| 平均 Duration (ms、非コールド) | 653.37 | 510.85 |

ログ検索ではエラー・max_tokens を検出しなかった。確認した挨拶への回答は適切だった。ログ取得範囲にはカナリア以外の呼び出しが含まれ得るため、厳密な比較ではない。

- 2-1 切り替えたか、切り戻したか、その理由：観測した範囲で基準を満たしたため v2 へ全面切り替えを行い、その後 v1 への切り戻しを実施した。古い変数を再集計する問題が起きたため、新規の呼び出しで確認するようにした。
- 2-1 切り戻しにかかった時間：TODO（Stopwatch の実測値を記入。残っていなければ未記録とする）
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：AWS CLI で alias を v2 に変更し、Terraform の設定 v1 と整合させる手順を実施した。Terraform 側を正として復元する方針とした。plan の最終行原文は未記録。緊急操作のあとにコードと実環境の整合性を回復する必要がある。
- 2-2 使った AI と、指示：VS Code GitHub Copilot Agent モード（Manual permissions）。主な指示を以下に示す。

```text
lectures/07/problem.md の発展2-2に従い、simplechatのLambdaのBlue/Greenデプロイを実施してください。
作業ディレクトリ：simplechat/terraform
現在のBlueはバージョン1（Nova Lite）です。最新の公開済みバージョンは2（Nova Micro）です。実際の状態を確認してから進めてください。
Greenの変更：モデルをNova Liteに合わせ、index.pyのmaxTokensを512から16に変更し、stable_versionを1、canary_weightを0.1に設定する。
判断基準：エラー0件、非コールド平均実行時間がBlueの2倍以内、質問に沿った回答、stopReasonがmax_tokensではない、Greenの観測数3件以上。
デプロイ前、カナリア確認後、切り替え・切り戻しapply前の3段階で報告し、承認まで停止する。承認済みの保存planのみapplyする。
自動承認、terraform destroy、terraform state、force-unlock、AWSの設定変更、機密情報の出力は禁止する。
変更可能なファイルはterraform.tfvarsとsimplechat/lambda/index.pyのみ。PowerShellの引数の引用符に注意する。
Lambda呼び出し結果の重複集計を避け、ExecutedVersion、CloudWatchログ、回答品質を確認する。
```

- 2-2 ① デプロイの報告と、自分の判断：初回は AWS 認証がないため停止した。既存の SSO プロファイルを指示し、アカウントガードが一致することを確認した。plan は `0 add, 2 change, 0 destroy`、Lambda と alias の更新のみ。保存 plan `green-canary.tfplan` の適用を承認した。Green v3 は Nova Lite、maxTokens=16、配信割合10% となった。
- 2-2 ② カナリアの状況の報告と、自分の判断：最初の質問は `What is 2 + 2? Answer briefly.`。60回のうち Blue 56、Green 4、エラー0件。非コールド平均は Blue 450.5ms、Green 479.4ms。Green は4件すべて適切な回答で `end_turn` だった。AI は全面切り替えを推奨したが、私は短い質問だけでは出力上限の問題を検出できないと考えて承認を保留した。

追加で MCP と Function Calling の違いを日本語で詳しく説明する質問を60回送った。Green は4件、エラー0件。Green 全4件で `maxTokens=16`、`stopReason=max_tokens`、出力16トークンを確認し、MCP の意味の誤認と途中切れが生じた。AI は提案を v1 への切り戻しに変更した。私は切り戻し方針を承認した。

- 2-2 ③ 切り替えの報告と、自分の判断：`rollback-canary.tfplan` は `0 add, 1 change, 0 destroy` で、alias の routing_config を解除し v1 を維持する変更のみ。最終承認後、AI は保存 plan のみを適用した。適用後の報告では alias は v1、重み付けなし、新規検証5件すべて ExecutedVersion=1 かつ成功、回答例 `2 + 2 equals 4.`、`terraform plan` は `No changes.`。完了とした。
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：AI は認証エラーで停止し、承認のタイミングを守った。PowerShell の plan 引数や確認コマンドで失敗して修正した場面があった。最初のカナリアでは短い算数の質問だけで全基準を満たすと判断したが、16トークンの上限に対する負荷が不足していた。追加の長文質問で不合格を検出した。また、元の Nova Lite でも MCP の意味を誤認していたため、誤認自体が出力上限16のみに起因するとは断定できない。AI は集計・変更計画の作成・適用後の確認を自動化できる一方、検証ケースの妥当性と承認判断には人の確認が必要だと学んだ。

## 片付け

- 片付けの状況：済
- applyの最後の行：Apply complete! Resources: 0 added, 0 changed, 37 destroyed.
- state用バケット：削除済み（Versions 48件、DeleteMarkers 32件を削除）
- Secrets Manager：削除済み（ResourceNotFoundExceptionで確認）
