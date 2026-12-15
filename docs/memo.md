# AI 予算による Amazon Bedrock のブロック：検証メモ

AWS Billing and Cost Management の **AI コスト管理（AI cost governance）** にある **AI 予算（AI budgets）** を使い、利用額が上限に達したら Amazon Bedrock をブロックできるかを検証した記録です。

検証日: 2026-12-15

## 検証の構成

| 役割 | アカウント | 説明 |
| --- | --- | --- |
| 管理アカウント | `1111111111111111` | 組織（`o-g7g85kxvr7`）を作成。AI 予算をここで作る。**ブロックの対象外** |
| メンバーアカウント | `00000000000` | Bedrock を呼び出す側。**ブロックの対象** |

---

## ブロックルールの設定方法

### 前提条件

- **AWS Organizations が必要。** ブロックは、管理アカウントからメンバーアカウントに対して行う。単独のアカウントではブロックできない（通知だけ）。
- **管理アカウント自身はブロックされない。** Bedrock は、メンバーアカウントで使う必要がある。

### 1. 組織とメンバーアカウントを作る

```bash
# 組織を作る（すべての機能。SCP を使うために必要）
aws organizations create-organization --feature-set ALL

# メンバーアカウントを作る（未使用のメールアドレスが必要）
aws organizations create-account --email <メールアドレス> --account-name <アカウント名>
```

メンバーアカウントは、管理アカウントから `OrganizationAccountAccessRole`（組織が自動で作る管理者ロール）に切り替えて操作する。

### 2. 組織のルートで SCP を有効にする（重要）

**予算を作る前に有効にしておく。** 予算を作っても、SCP は自動では有効にならない。無効のままだと、ブロックのアクションが `EXECUTION_FAILURE` になる。

AWS の公式ドキュメント（[Blocking Amazon Bedrock usage with AI budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-action-block-bedrock.html)）の「Requirements」にも、前提条件として次のように書かれている。

> Your organization has all features turned on, and service control policies (SCPs) are turned on for the organization root.

（組織ですべての機能が有効になっていて、組織のルートで SCP が有効になっていること。）

AWS Budgets が自動で行うのは、サービスにリンクされたロールと SCP の作成だけ。SCP の機能そのものは、利用者が先に有効にしておく必要がある。

```bash
aws organizations enable-policy-type --root-id <ルート ID> --policy-type SERVICE_CONTROL_POLICY
```

ルート ID は `aws organizations list-roots` で確認できる。有効にすると `FullAWSAccess` が自動で付くので、有効にしただけでは何も制限されない。

### 3. メンバーアカウントで Bedrock を使えるようにする

新しいアカウントでは、すぐに Claude を使えないことがある。

| 問題 | 対処 |
| --- | --- |
| `Your account is currently being verified` | アカウント作成後の認証待ち。2 時間ほどで解消 |
| `Model use case details have not been submitted` | Anthropic の利用目的フォームを提出する（下記） |
| Claude 5 系が `is not available for this account`（クォータが 0） | 新しいアカウント向けの制限。Service Quotas では申請できない（初期値以下は申請不可）。AWS サポートに問い合わせる |

**Anthropic の利用目的フォーム**は、**管理アカウントで提出するとメンバーアカウントにも引き継がれた。** コンソールのボタンが見つからなかったため、CLI で提出した。

```bash
aws bedrock put-use-case-for-model-access --region ap-northeast-1 \
  --form-data "$(printf '%s' '{"companyName":"...","companyWebsite":"https://...","intendedUsers":"0","industryOption":"Technology","otherIndustryOption":"","useCases":"..."}' | base64)"
```

提出してから 15 分ほどで使えるようになった。検証では、メンバーアカウントで使えた Claude Sonnet 4.6（`jp.anthropic.claude-sonnet-4-6`）を使った。

### 4. AI 予算を作る（管理アカウントのコンソール）

Billing and Cost Management → 予算 → **AI コスト**のタブから作成した。予算名は `test-block-alert-sandbox`。

| 項目 | 設定 | 理由 |
| --- | --- | --- |
| 対象アカウント | `00000000000` | ブロックしたいメンバーアカウント |
| Identities | **Don't select identities** | 個別のユーザー・ロールを選ぶと、通知だけになる |
| Additional filters | **何も追加しない** | フィルターを付けると、通知だけになる |
| Period | Monthly | 利用額が月ごとに積み上がるので、結果が分かりやすい |
| Duration | Ongoing | 検証後も、メンバーアカウントの安全装置として使える |
| Cost metric | Estimated contracted cost | 実際の請求額に近い。クレジットは差し引かれない |
| 上限額 | $0.50 | |
| Block requests | **Block Bedrock requests にチェック** | ブロック機能の本体 |
| SCP の同意 | **チェックを付ける** | サービスにリンクされたロール `AWSServiceRoleForBudgetsActionExecution` が作られ、AWS Budgets が SCP を操作できるようになる |
| 通知先 | メールアドレス | 100% に達したときに通知される |

アクション付きの予算は、毎月 2 つまで無料（3 つ目からは 1 つにつき 1 日 $0.10）。

### 5. 設定を確認する

```bash
# ブロックのアクションの状態（STANDBY になっていれば待機中）
aws budgets describe-budget-actions-for-budget --account-id 1111111111111111 \
  --budget-name test-block-alert-sandbox

# AWS Budgets が作った SCP（名前は AwsBudgets-<アクション ID>）
aws organizations list-policies --filter SERVICE_CONTROL_POLICY
```

---

## ブロックルールの挙動

### ブロックのしくみ

AWS Budgets は、**SCP の中身を書き換えて**ブロックのオンとオフを切り替える。SCP（`AwsBudgets-22c0d8ed-…`、タグ `budgets:managed=true`）は、待機中もメンバーアカウントに付いたまま。

**待機中**（存在しないアカウントだけを拒否するので、実質的に何も拒否しない）：

```json
{
  "Sid": "BudgetsBedrockBlock",
  "Effect": "Deny",
  "Action": ["bedrock:InvokeModel*", "bedrock:CreateModelInvocationJob", "bedrock-mantle:CreateInference"],
  "Resource": "*",
  "Condition": { "StringEquals": { "aws:PrincipalAccount": "000000000000" } }
}
```

`aws:PrincipalAccount` は、API を呼び出した人（ユーザーやロール）が所属するアカウントの ID。`000000000000` は実在するアカウントではなく、どのアカウントにも当てはまらないダミーの値。そのため、メンバーアカウントから呼び出しても条件に合わず、Deny は適用されない。

SCP を付けたままにしておけば、ブロックするときは `Condition` を消すだけで済む（この理由は今回の動きからの推測で、公式ドキュメントでは確認していない）。

**ブロック中**（`Condition` がなくなり、すべて拒否）：

```json
{
  "Sid": "BudgetsBedrockBlock",
  "Effect": "Deny",
  "Action": ["bedrock:InvokeModel*", "bedrock:CreateModelInvocationJob", "bedrock-mantle:CreateInference"],
  "Resource": "*"
}
```

### 拒否される範囲

- Bedrock の推論系の API（`InvokeModel*`、Converse / ConverseStream を含む）、バッチ推論の作成、Mantle の推論。
- **モデルの種類は関係ない。** Claude も Amazon Nova も拒否された。
- **メンバーアカウントの管理者（AdministratorAccess）でも拒否される。** SCP はアカウント内の IAM の権限より優先される。
- **管理アカウントは拒否されない。**

正常時：

```text
$ aws bedrock-runtime converse \
--model-id jp.anthropic.claude-sonnet-4-6 \
--messages '[{"role":"user","content":[{"text":"こんにちは。1 行で自己紹介して"}]}]' \
--inference-config '{"maxTokens":100}' \
--region ap-northeast-1 \
--query '[output.message.content[0].text, usage]' --output json

[
    "こんにちは！私はAIアシスタントの**Claude**です。質問への回答や文章作成など、何でもお手伝いします！😊",
    {
        "inputTokens": 23,
        "outputTokens": 48,
        "totalTokens": 71,
        "cacheReadInputTokens": 0,
        "cacheWriteInputTokens": 0
    }
]
```

拒否されたときのエラー：

```text
$ aws bedrock-runtime converse \
--model-id jp.anthropic.claude-sonnet-4-6 \
--messages '[{"role":"user","content":[{"text":"こんにちは。1 行で自己紹介して"}]}]' \
--inference-config '{"maxTokens":100}' \
--region ap-northeast-1 \
--query '[output.message.content[0].text, usage]' --output json

An error occurred (AccessDeniedException) when calling the Converse operation:
User: arn:aws:sts::00000000000:assumed-role/OrganizationAccountAccessRole/... is not authorized to perform:
bedrock:InvokeModel on resource: ...:inference-profile/jp.anthropic.claude-sonnet-4-6
with an explicit deny in a service control policy: arn:aws:organizations::11111111111:policy/o-g7g85kxvr7/service_control_policy/p-v7cqc0kz
```

### 発動までの時間（実測）

| 時刻 | 出来事 |
| --- | --- |
| 19:23〜19:30 | Claude Sonnet 4.6 を 10 回呼び出した（1 回あたり出力 4,000 トークン） |
| 19:29 ごろ | 実際の利用額が $0.50 を超えたとみられる |
| 19:31:27 | SCP は待機中のまま |
| **19:41:28** | **SCP が「すべて拒否」に変わった** |
| 19:41:35 | Bedrock の呼び出しが `AccessDeniedException` になった |

**上限を超えてから 10〜15 分ほどでブロックされた。** SCP の確認は 10 分ごとだったので、実際の発動時刻は 19:31〜19:41 の間。

### 上限の超過は防げない

- 上限 $0.50 に対して、予算に記録された利用額は **$0.665**。
- ブロックされるまでの 10〜15 分の利用分は、通常どおり請求される。
- 発動前に始まった処理（実行中のリクエスト）は止まらない。

**上限は「絶対に超えない額」ではなく、「この額を超えたら止める額」として設定する。** 大量に使う環境では、遅れている間の超過額を見込んで低めに設定する。

### ブロックの解除

- **自動**：予算の期間がリセットされると解除される（画面の説明より）。Monthly なら翌月 1 日の 0:00 UTC（日本時間の午前 9 時）。**未検証。**
- **上限を引き上げる**：**解除された（検証済み）。** 利用額 $0.665 の状態で上限を $0.50 → $1.00 に変更すると、手動の操作（`REVERSE` / `RESET` や SCP の編集）なしで、次のようになった。
  - アクションの状態が自動で `STANDBY`（待機中）に戻った
  - SCP が待機中の中身（`aws:PrincipalAccount` が `000000000000` の条件付き）に戻った
  - メンバーアカウントで Bedrock を呼び出せるようになった
  - 待機中に戻るので、利用額が新しい上限（$1.00）に達すると、またブロックされる
  - 変更してから解除されるまでの時間は測っていない
- **ブロックの設定を外す、予算を削除する**：**未検証。**

### 注意：手動の操作でブロックが発動する

`aws budgets execute-budget-action` の実行タイプによって、次のように動いた。

| 実行タイプ | 動き |
| --- | --- |
| `RETRY_BUDGET_ACTION` | **利用額に関係なく、その場でブロックを発動する**（失敗したアクションのやり直し＝ブロックの実行） |
| `REVERSE_BUDGET_ACTION` | ブロックを取り消す。SCP は待機中の中身に戻る。状態は `REVERSE_SUCCESS` |
| `RESET_BUDGET_ACTION` | アクションを待機状態（`STANDBY`）に戻す |

最初に SCP が無効だったためアクションが `EXECUTION_FAILURE` になり、SCP を有効にしたあとで `RETRY_BUDGET_ACTION` を実行した。すると、利用額 $0.001 の時点でブロックが発動した。`REVERSE_BUDGET_ACTION` → `RESET_BUDGET_ACTION` の順に実行して、待機状態に戻した。

**SCP を有効にしてから予算を作れば、この手順は不要。**

### アクションの状態の移り変わり（今回）

```text
EXECUTION_FAILURE（SCP が無効）
  → RETRY → EXECUTION_SUCCESS（ブロック中）
  → REVERSE → REVERSE_SUCCESS
  → RESET → STANDBY（待機中）
  → 上限超過 → EXECUTION_SUCCESS（ブロック中）
  → 上限を $1.00 に引き上げ → STANDBY（待機中）
```

---

## 未検証の項目

- 予算の期間リセット（翌月 1 日）で、自動的に解除されるか
- 予算の上限を引き上げてから、解除されるまでの時間
- 予算を削除したとき、SCP が消えるか、残るか
- 上限到達の通知メールが届くタイミング

## 参考

- [Blocking Amazon Bedrock usage with AI budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-action-block-bedrock.html)（ブロックの前提条件）
- [Service-linked roles for Budgets actions](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-actions-SLR.html)
- [Announcing AI cost governance in AWS Billing and Cost Management](https://aws.amazon.com/blogs/aws-cloud-financial-management/ai-cost-governance/)
- [AI cost governance](https://aws.amazon.com/aws-cost-management/ai-cost-governance/)
- [Managing your costs with AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)
- [Enable Anthropic Claude models on Amazon Bedrock - RunsOn](https://runs-on.com/tips/enable-anthropic-claude-models-on-amazon-bedrock/)（利用目的フォームの CLI での提出方法）
