---
title: SageMaker Unified Studio のチャットエージェントから自然言語でデータカタログを探索する
tags:
  - AWS
  - SageMakerUnifiedStudio
  - DataZone
  - Bedrock
  - datacatalog
private: false
updated_at: ''
id: null
organization_url_name: null
slide: false
ignorePublish: true
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

## はじめに

SageMaker Unified Studio（以下 SMUS）でデータカタログを整備しても、利用者にとっては「どのテーブルに目的のデータがあるのか」を探すのが依然として難しい、という課題が残ります。カタログの検索 UI はありますが、キーワード検索に近く、「在庫に関するテーブルはどれ？」「そのカラム構成は？」といった対話的な探索には向きません。

本記事では、SMUS の**チャットエージェントアプリ**から、自然言語でデータカタログのアセットを探索できる仕組みの作り方を紹介します。ポイントは次の通りです。

- SMUS のチャットエージェントアプリに **Function コンポーネント**を紐付け、独自のツール（API）を呼ばせる
- ツールの実体は **DataZone の `SearchListings` / `GetListing` API を呼ぶだけの軽量な Lambda**
- LLM・会話管理・UI・認証はすべて SMUS 側が持つので、自前で作るのはツール層だけ
- カタログを直接参照するため、**常に最新の状態**が反映される（KB のような事前同期が不要）

コード一式は GitHub で公開しています。本記事は設計と勘所の解説が中心なので、実際のコードや Terraform はリポジトリを参照してください。

https://github.com/swkky/sagemaker-unified-studio-catalog-agent

## 使用する 2 つの DataZone API

このエージェントが使うのは、DataZone（SageMaker Catalog の基盤）の 2 つの API だけです。まずこの 2 つがどういう API かを押さえておきます。

### SearchListings — アセットを検索する

`SearchListings` は、カタログに公開されたリスティング（アセットやデータプロダクト）を検索する API です。ポイントは **`searchText` に自然言語のクエリを渡せる**ことです。

- デフォルトで**セマンティック検索**が効き、意味的に近いアセットがヒットします
- クエリをダブルクォート（`"..."`）で囲むと**レキシカル検索**（キーワード完全一致）に切り替わります
- `filters` で属性やグロサリー用語による絞り込みもできます
- 結果はページングされ、件数が多い場合は `nextToken` が返ります

つまり「在庫数量に関するテーブル」のような曖昧な問いでも、意味の近いアセットを拾ってくれます。返ってくるのは名前・説明・種別・リスティング ID といった軽い情報です。

### GetListing — アセットの詳細を取得する

`GetListing` は、指定したリスティング（ある時点のアセットの記録）の詳細を取得する API です。`SearchListings` が返したリスティング ID を渡すと、そのアセットの `forms`（複数のメタデータフォームの集合）が返ります。

この `forms` の中に、カラム構成・README・ビジネス用語・クエリ情報などの詳細が入っています。種別（Glue テーブル / ビュー / Redshift など）によって格納されるフォーム名が異なるのが少し厄介ですが、そこは後述の実装で吸収します。

この 2 つを「**検索（SearchListings）→ 詳細取得（GetListing）**」の順に呼ぶのが、エージェントの基本動作になります。

## 全体の考え方

SMUS のチャットエージェントアプリは、それ自体が LLM を持つエージェントです。外部のデータや処理を呼びたいときは、次の 3 種類のコンポーネントを紐付けられます。

- **Data sources**（Knowledge Base）
- **Guardrails**
- **Functions**（外部 API を OpenAPI で呼ぶ）

このうち「カタログをリアルタイムに検索する」用途に合うのは **Functions** です。Function は **OpenAPI スキーマで定義した HTTP API** を呼び出す仕組みなので、DataZone の API を叩く HTTP エンドポイントを用意すればよいことになります。

構成は次のようになります。

```text
ユーザー ( SMUS チャット UI )
   │  ※ LLM ・会話管理・認証・UI は SMUS 側が担当
   ▼
SMUS チャットエージェントアプリ ( Function コンポーネント )
   │  OpenAPI で 2 つのツールを定義
   ▼
API Gateway ( HTTP API 、API key 認証 )
   ▼
Lambda ( ツール専用 )
   ▼
DataZone SearchListings / GetListing ( 対象ドメイン限定・読み取り専用 )
```

用意するツールは次の 2 つです。エージェントは「まず `searchListings` で候補を探し、有力なものを `getListingDetail` で深掘りする」という 2 段階で動きます。

| ツール | 役割 |
| --- | --- |
| `searchListings` | 自然言語でアセットを検索し、候補一覧（名前・説明・種別・listing_id）を返す |
| `getListingDetail` | listing_id を指定し、カラム構成・README・SQL の FROM 句・ビジネス属性などの詳細を返す |

## ツール層の実装のポイント

コードの全文はリポジトリにありますが、設計上のポイントだけ紹介します。

### LLM を持たない「薄い」ツールにする

SMUS のチャットアプリ自体が LLM・会話管理・UI・認証を持っています。したがって自作する Lambda は、**DataZone を叩いて結果を JSON で返すだけ**の薄いツールに徹します。ここに LLM ループを実装する必要はありません。この割り切りが構成を大きくシンプルにします。

### スキーマの格納先フォームを決め打ちしない

`GetListing` が返す `forms` は、アセットの種別によってスキーマの格納先フォーム名が変わります（`GlueViewForm` / `GlueTableForm` / `RedshiftTableForm` など）。特定の名前を決め打ちすると、種別が違うアセットで取りこぼします。

そこで「**columns 配列を持つフォームを自動検出する**」方式にすると、種別が混在しても堅牢に拾えます。

```python
KNOWN_SCHEMA_FORMS = ("GlueViewForm", "GlueTableForm", "RedshiftTableForm")

def find_schema_form(forms):
    # 既知のフォームを優先
    for name in KNOWN_SCHEMA_FORMS:
        f = as_dict(forms.get(name))
        if f.get("columns"):
            return f
    # フォールバック: columns を持つ任意のフォーム
    for _, raw in forms.items():
        f = as_dict(raw)
        if isinstance(f.get("columns"), list) and f["columns"]:
            return f
    return {}
```

### 有用なメタデータも一緒に返す

`GetListing` の `forms` には、スキーマ以外にも回答品質を上げるメタデータが含まれています。これらも抽出して返すと、エージェントの説明が具体的になります。

- **README**（`AssetCommonDetailsForm.readMe`）: 更新頻度・利用ガイド・クエリ例など
- **カラムのビジネス名・説明**（`ColumnBusinessMetadataForm`）
- **SQL の FROM 句**（`QueryProfile.fromClause`）: 完全修飾テーブル名。クエリ方法を尋ねられたときに提示できる
- **ビジネス属性**（個人情報分類・データオーナー・更新頻度など）: カスタムメタデータフォームに格納

:::note info
ビジネス属性を格納するカスタムメタデータフォームの名前は環境ごとに異なります。リポジトリの実装では、そのフォーム名を環境変数で設定できるようにして、環境に依存しないようにしています。
:::

### レスポンスサイズに注意する

SMUS の Function にはレスポンスサイズの上限（20K 未満）があります。README や大量のカラムを持つアセットでは超えることがあるため、上限を超える場合は README を短縮したりカラムを間引いたりして収めるトリム処理を入れておくと安全です。

## SMUS への登録

### OpenAPI スキーマ

Function コンポーネントには OpenAPI スキーマを登録します。SMUS の Function にはいくつか制約があります。

- OpenAPI 3.0.0
- すべての operation・parameter に `description` が必須
- 認証は API key / Bearer / Basic のいずれか
- パラメータは query / path のみ（cookie / header は不可）

スキーマの全文はリポジトリの `smus/openapi-schema.yaml` にあります。`servers.url` をデプロイした API のエンドポイントに置き換えて使います。

:::note warn
日本語の `description` に半角コロン（`:`）を含めると、YAML パーサーがマッピングの区切りと誤認識してスキーマ検証に失敗することがあります。`description` はダブルクォートで囲んでおくと安全です。
:::

### Function コンポーネントとチャットアプリの作成

SMUS のプロジェクトで、次の流れで登録します（画面操作なので手動です）。

1. Generative AI → AI apps → Asset gallery → My components から **Function を作成**
   - スキーマ: 上記の OpenAPI を import
   - 認証: API keys（ヘッダ名 `x-api-key`、値はデプロイ時に生成した API key）
2. **Build chat agent app** でチャットアプリを作成
   - Model: Function とデータをサポートするモデル（Claude Sonnet 系など）
   - Functions: 作成した Function を紐付け
   - System instruction: 下記のプロンプト

### システムプロンプトの例

ツールの役割と 2 段階のフローを明記するのがポイントです。

```text
あなたはデータカタログ検索アシスタントです。SageMaker Catalog に公開されているアセットを自然言語で探索し、ユーザーが求めるデータを見つけて説明します。

利用できるツール:
- searchListings: 自然言語のクエリでアセットを検索し、候補の一覧と listing_id を得る。
- getListingDetail: listing_id を指定して、そのアセットの詳細（カラム構成、データベース名など）を取得する。

回答の手順:
1. ユーザーの質問から検索意図を読み取り、searchListings で候補を検索する。
2. 結果が的外れ、または少なすぎる場合は、言い換えたクエリで再検索する。
3. 有力な候補が見つかったら、その listing_id で getListingDetail を呼び、詳細を取得する。
4. 候補が複数あり区別が必要な場合は、上位の候補それぞれの詳細を取得して比較する。

回答のガイドライン:
- 回答では表を使わず、項目の列挙は箇条書きで示す。
- 検索や詳細の結果に無い情報を推測で補わない。見つからない場合はその旨を伝える。
```

アプリを保存したら、「Share」でユーザーやグループに共有します。共有すると SMUS がアプリをデプロイし、共有されたユーザーはチャット UI からカタログを検索できるようになります。

## デプロイ

インフラ（Lambda・API Gateway・API key・IAM）は Terraform で定義しています。リポジトリを clone し、対象の DataZone ドメイン ID を設定して `terraform apply` するだけです。詳細な手順はリポジトリの README を参照してください。

https://github.com/swkky/sagemaker-unified-studio-catalog-agent

IAM 権限は `datazone:SearchListings` / `datazone:GetListing` を対象ドメインに限定した読み取り専用にしてあります。

## 制約と注意点

この構成にはいくつかの制約があります。利用者に周知しておくとよいでしょう。

- **メタデータ（カタログ情報）の検索専用**であり、テーブルの実データ（レコード）は返しません。実データを見るには SQL Editor 等で別途クエリを実行します。
- **カタログに公開され、メタデータが整備されたアセット**が探索対象です。メタデータが乏しいアセットは、ヒットしにくかったり情報が少なくなったりします。探索の精度はメタデータの整備状況に依存します。
- 費用の大半は **LLM の推論（従量課金）** です。1 回の質問あたり数円程度が目安で、利用量に比例します。

## おわりに

SMUS のチャットエージェントアプリに Function を紐付けることで、自前で UI や認証、会話管理を作り込むことなく、自然言語でデータカタログを探索できる仕組みを構築できました。ツールの実体は DataZone の 2 つの API（`SearchListings` / `GetListing`）を呼ぶだけの軽量な Lambda で、カタログを直接参照するため常に最新の状態が反映されます。

カタログのメタデータ（README、カラム説明、ビジネス用語、個人情報分類など）を整備しておくほど、この探索エージェントの回答も具体的で有用になります。データカタログの整備とセットで取り組むと効果的です。

コード一式は以下のリポジトリで公開しています。

https://github.com/swkky/sagemaker-unified-studio-catalog-agent
