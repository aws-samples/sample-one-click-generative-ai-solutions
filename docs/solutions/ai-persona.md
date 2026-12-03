# AI ペルソナシステム

[AI ペルソナシステム](https://github.com/aws-samples/sample-ai-persona) は、Amazon Bedrock を活用し、AIペルソナの構築と、そのAIペルソナをもとにペルソナ同士の議論、インタビューそしてアンケート調査などを通じて商品企画やマーケティング戦略立案のためのインサイトを生成するためのサンプル実装です。

## 主な機能

### 🎙️ インタビュー

AIペルソナとの議論・対話を通じてインサイトを発見します。

- **ペルソナ生成**: インタビュー、調査レポート、レビュー、購買データなど多様なデータ＋自然言語の指示でAIペルソナを自動生成
- **ペルソナ管理**: ペルソナの編集・削除、長期記憶（AgentCore Memory）、知識・外部データの管理
- **議論モード**: 簡易議論（3-5分）、しっかり議論（5-15分）、インタビュー（リアルタイム）の3モード
- **議論結果**: インサイト確認（信頼度スコア付き）、カスタムカテゴリー、過去議論の検索、レポート生成

### 📊 アンケート調査

最大1万人のAIペルソナに大規模アンケートを実施します。

- **ペルソナデータ設定**: オープンデータセットや自社顧客データ（CSV）のアップロード
- **テンプレート管理**: 選択式・自由記述・スケール評価の質問作成、画像添付
- **アンケート開始**: ペルソナデータソース選択、属性フィルタ、サンプリング数、アンケートジョブ開始
- **結果表示**: CSVダウンロード、ビジュアル分析（棒グラフ）、AIインサイトレポート

## 対象ユースケース

- **商品企画**: AIペルソナとの議論を通じた新商品のアイデア検証
- **マーケティング戦略**: ターゲット顧客の反応シミュレーション
- **顧客調査**: 大規模アンケートによる市場調査の効率化

## AWS へのデプロイ

次のボタンからデプロイできます。AWS へログイン後クリックしてください。v1.0.0 以降の AI ペルソナシステムをデプロイします。

<div class="solution-card__actions">
  <div class="solution-card__deployment">
    <select class="region-selector">
      <option value="ap-northeast-1">東京</option>
      <option value="us-east-1">バージニア</option>
    </select>
    <a href="https://ap-northeast-1.console.aws.amazon.com/cloudformation/home#/stacks/create/review?stackName=AIPersonaDeploymentStack&templateURL=https://aws-ml-jp.s3.ap-northeast-1.amazonaws.com/asset-deployments/AIPersonaDeploymentStack.yaml" class="deployment-button md-button" target="_blank">
      <i class="fa-solid fa-rocket"></i>　Deploy
    </a>
  </div>
</div>

CloudFront 用の WAF のスタックは、Region の指定にかかわらず us-east-1 に作られます。

### パラメーター設定

デプロイする際に、以下のパラメータを設定できます。

* **NotificationEmailAddress**
    * デプロイの開始・終了を通知するメールアドレスです
    * このアドレスで最初の管理者ユーザー（`role:admin`）が作られ、Amazon Cognito から仮パスワードのメールが届きます
* **Region** (デフォルト: ap-northeast-1)
    * デプロイ先のリージョンです（ap-northeast-1, us-east-1）
* **InferenceScope** (デフォルト: global)
    * Amazon Bedrock の推論の範囲です。`global` はグローバル推論プロファイルを、`jp` は国内（東京・大阪）の推論プロファイルだけを使います
    * `jp` は Region が ap-northeast-1 のときだけ指定できます
* **EnableWaf** (デフォルト: true)
    * CloudFront に AWS WAF を有効化します（レートリミット・マネージドルールによる保護）
    * AllowedIpAddresses を指定した場合は、この値にかかわらず WAF が有効になります
* **AllowedIpAddresses**
    * アクセス可能な IPv4 アドレスを CIDR 形式で指定します（カンマ区切り、例: 203.0.113.0/24,198.51.100.1/32）
* **AllowVpcBpaExclusion** (デフォルト: false)
    * アカウントで VPC Block Public Access (BPA) が有効な場合だけ関係します
    * `true` にすると、内部 ALB のサブネットを BPA の除外にしてデプロイします（CloudFront の VPC オリジンに必要です）。このサブネットはインターネットゲートウェイへの経路を持たず、ALB は CloudFront からの接続だけを受け付けます
    * `false` のまま BPA が有効なアカウントにデプロイすると、AWS リソースを作る前に停止し、理由をメールで通知します
* **Version** (デフォルト: main)
    * デプロイするブランチ・タグ・コミットです（v1.0.0 以降。例: main, v1.0.0）

!!! warning "セキュリティに関する注意点"

    本番環境で使用する場合は、`AllowedIpAddresses` でアクセス可能な IP アドレスを制限することを推奨します。

    IP 制限を設定しない場合は Public Access 可能な状態でデプロイされます。セルフサインアップはできないため、ログインには管理者が Amazon Cognito で作ったユーザーが必要です。

## デプロイ後の設定

### 最初のログイン

1. デプロイ完了通知メールに記載されたアプリケーション URL を開きます
2. NotificationEmailAddress と、Amazon Cognito から届いた仮パスワードでログインし、新しいパスワードを設定します

### ユーザー管理

利用者の権限は Amazon Cognito のグループで決まります。

| グループ | 意味 |
|---|---|
| `role:admin` | 管理者。すべてのデータと設定を扱えます |
| `role:member` | 一般の利用者。自分のデータと、共有されたデータを扱えます |

1. デプロイ完了通知メールに記載されたユーザー管理コンソール URL にアクセスします
2. ユーザーを作成し（「E メールで招待を送信」、ユーザー名とメールアドレスにメールアドレスを入力）、`role:admin` か `role:member` のグループに追加します
3. どちらのグループにも入っていないユーザーは、ログインしても「利用権限がまだありません」の画面になります

詳しくは [利用者・ロール・グループの管理](https://github.com/aws-samples/sample-ai-persona/blob/main/docs/user_management.md) を参照してください。

### 環境の削除

DynamoDB・S3・Cognito などのデータを持つリソースは、スタックを削除しても残ります。削除の手順は [環境の削除](https://github.com/aws-samples/sample-ai-persona/blob/main/cdk/README.md#環境の削除) を参照してください。

## 詳細情報

詳細な技術情報や開発ガイドについては、[GitHub リポジトリ](https://github.com/aws-samples/sample-ai-persona)をご参照ください。
