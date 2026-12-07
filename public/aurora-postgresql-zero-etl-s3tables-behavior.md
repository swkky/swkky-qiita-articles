---
title: 【プレビュー検証】Aurora PostgreSQL → S3 Tables ゼロ ETL の中身を覗いてみた
tags:
  - AWS
  - Aurora
  - ZeroETL
  - S3Tables
  - iceberg
private: false
updated_at: '2026-12-04T13:33:46+09:00'
id: e609aa99dcc6dfe6768d
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

:::note warn
本記事の内容は **2026 年 12 月時点** のプレビュー機能を検証した結果です。GA までに挙動が変わる可能性があります。
:::

## はじめに

2026 年 12 月 2 日に、Aurora PostgreSQL をソース、Amazon S3 Tables をターゲットにするゼロ ETL 統合がプレビューで発表されました。これまで Aurora / RDS のゼロ ETL のターゲットは Redshift だけでした。なお、MySQL については未発表です。

[Aurora PostgreSQL zero-ETL integration with Amazon S3 Tables (preview)](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-postgresql-s3-tables-preview/)

本記事では、実際に統合を作成して次の点を確認した結果をまとめます。

- 統合を作成すると、S3 Tables にどのような名前空間とテーブルが作られるか
- ソースの PostgreSQL で INSERT、UPDATE、DELETE を実行したとき、S3 Tables 側でどのような書き込みが行われ、テーブルがどのような状態になるか
- Iceberg のスナップショットに何が記録されるか

## 検証環境

| 項目 | 値 |
| --- | --- |
| ソース | Aurora PostgreSQL 16 クラスター `my-aurora-cluster` |
| ソースのテーブル | データベース `mydb`、スキーマ `sales`、テーブル `members` (主キー `member_id`) |
| ターゲット | S3 テーブルバケット `my-table-bucket` |

Aurora PostgreSQL 側のテーブル定義は次のとおりです。

```sql
CREATE TABLE sales.members (
  member_id  bigint PRIMARY KEY,
  name       text NOT NULL,
  email      text,
  rank       text,
  updated_at timestamp NOT NULL
);
```

統合を作成する前に、次の 5 行を入れておきました。

```sql
INSERT INTO sales.members (member_id, name, email, rank, updated_at) VALUES
  (1001, 'test user 1', 'user1@example.com', 'silver',   '2026-11-11 00:26:34.092157'),
  (1002, 'test user 2', 'user2@example.com', 'platinum', '2026-11-10 05:29:24.484028'),
  (1004, 'test user 4', 'user4@example.com', 'platinum', '2026-11-18 02:31:15.108927'),
  (1005, 'test user 5', 'user5@example.com', 'platinum', '2026-11-11 00:26:22.413863'),
  (1008, 'purge test',  NULL,                'bronze',   '2026-11-18 02:31:16.575934');
```

## 全体像

統合はソースの変更をまず Iceberg テーブルの `staging` ブランチに書き込み、その後 `main` ブランチに公開していました。普通にクエリして見えるのは `main` です。

```mermaid
flowchart LR
  A[("Aurora PostgreSQL<br/>mydb.sales.members")] -->|CDC| B["ゼロ ETL 統合"]
  subgraph T["S3 Tables: my-table-bucket / analytics_mydb / sales_members"]
    S["staging ブランチ<br/>(統合が書き込む)"] -->|公開| M["main ブランチ<br/>(クエリで見える)"]
  end
  B --> S
  M --> Q["Athena / Spark など"]
```

## 事前準備

### DB クラスターパラメータグループの設定

[Getting started with Aurora zero-ETL integrations](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/zero-etl.setting-up.html)

ゼロ ETL 統合のソースにする Aurora PostgreSQL クラスターには、カスタム DB クラスターパラメータグループで次の値を設定する必要があります。

| パラメータ | 値 | 内容 |
| --- | --- | --- |
| `rds.logical_replication` | `1` | 論理レプリケーションを有効にする |
| `aurora.enhanced_logical_replication` | `1` | 拡張論理レプリケーションを有効にする |
| `aurora.logical_replication_backup` | `0` | 論理レプリケーションのバックアップを無効にする |
| `aurora.logical_replication_globaldb` | `0` | グローバルデータベースでの論理レプリケーションを無効にする |

## 統合の作成

### テーブルバケットポリシー

マネジメントコンソールで統合を作成すると、「リソースポリシーの更新が必要」と表示されました。自動修正を押すと、ターゲットのテーブルバケットに次のポリシーが付与されました。プリンシパルは `export.rds.amazonaws.com` で、`aws:SourceArn` でソースのクラスターに限定されていました。

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowRdsExportBucketLevel1",
      "Effect": "Allow",
      "Principal": { "Service": "export.rds.amazonaws.com" },
      "Action": [
        "s3tables:GetTableBucket",
        "s3tables:CreateNamespace",
        "s3tables:GetNamespace",
        "s3tables:ListNamespaces",
        "s3tables:ListTables",
        "s3tables:CreateTable"
      ],
      "Resource": "arn:aws:s3tables:ap-northeast-1:123456789012:bucket/my-table-bucket",
      "Condition": {
        "StringEquals": { "aws:SourceAccount": "123456789012" },
        "ArnLike": { "aws:SourceArn": "arn:aws:rds:ap-northeast-1:123456789012:cluster:my-aurora-cluster" }
      }
    },
    {
      "Sid": "AllowRdsExportTableLevel1",
      "Effect": "Allow",
      "Principal": { "Service": "export.rds.amazonaws.com" },
      "Action": [
        "s3tables:GetTable",
        "s3tables:GetTableData",
        "s3tables:PutTableData",
        "s3tables:GetTableMetadataLocation",
        "s3tables:UpdateTableMetadataLocation"
      ],
      "Resource": "arn:aws:s3tables:ap-northeast-1:123456789012:bucket/my-table-bucket/table/*",
      "Condition": {
        "StringEquals": { "aws:SourceAccount": "123456789012" },
        "ArnLike": { "aws:SourceArn": "arn:aws:rds:ap-northeast-1:123456789012:cluster:my-aurora-cluster" }
      }
    }
  ]
}
```

### データルール

レプリケートするテーブルと、名前空間のプレフィックスを JSON で指定します。今回はデフォルトのままで、すべてのテーブルを対象にしました。

```json
[
  {
    "Database": "*",
    "Schema": "*",
    "Table": "*",
    "Properties": { "TargetPrefix": "analytics" }
  }
]
```

## 作成された S3 Tables

### 名前空間とテーブルの名前

名前空間は「プレフィックス + `_` + データベース名」、テーブルは「スキーマ名 + `_` + テーブル名」で作られていました。

| ソース | S3 Tables |
| --- | --- |
| データベース `mydb` | 名前空間 `analytics_mydb` |
| テーブル `sales.members` | テーブル `sales_members` |

ゼロ ETL 統合作成後、Athena からは次のようにクエリできました。

```sql
SELECT * FROM "s3tablescatalog/my-table-bucket"."analytics_mydb"."sales_members";
```

### テーブルの中身

| 項目 | 内容 |
| --- | --- |
| フォーマット | Iceberg format-version 2 |
| 列 | ソースと同じ列のみ。`_op` や変更時刻のような付加列は無かった |
| パーティション | 主キーのバケット分割 (今回は `member_id` の `bucket[4]`) |
| 圧縮 | `write.parquet.compression-codec = zstd` |
| テーブルプロパティ | `integration.arn` (統合の ARN)、`source.arn` (クラスターの ARN)、`source.name` (`mydb.sales.members`) |
| ブランチ | `main` と `staging` |

作成直後に Glue Data Catalog から見たテーブル定義は次のとおりです。

```bash
aws glue get-table \
  --catalog-id 123456789012:s3tablescatalog/my-table-bucket \
  --database-name analytics_mydb \
  --name sales_members \
  --region ap-northeast-1
```

```json
{
    "Table": {
        "Name": "sales_members",
        "DatabaseName": "analytics_mydb",
        "Owner": "",
        "CreateTime": "2026-12-03T13:46:55.734000+09:00",
        "UpdateTime": "2026-12-03T13:47:41.695000+09:00",
        "Retention": 0,
        "StorageDescriptor": {
            "Columns": [
                {
                    "Name": "member_id",
                    "Type": "bigint",
                    "Parameters": {
                        "iceberg.field.current": "true",
                        "iceberg.field.id": "1",
                        "iceberg.field.optional": "false"
                    }
                },
                {
                    "Name": "name",
                    "Type": "string",
                    "Parameters": {
                        "iceberg.field.current": "true",
                        "iceberg.field.id": "2",
                        "iceberg.field.optional": "false"
                    }
                },
                {
                    "Name": "email",
                    "Type": "string",
                    "Parameters": {
                        "iceberg.field.current": "true",
                        "iceberg.field.id": "3",
                        "iceberg.field.optional": "true"
                    }
                },
                {
                    "Name": "rank",
                    "Type": "string",
                    "Parameters": {
                        "iceberg.field.current": "true",
                        "iceberg.field.id": "4",
                        "iceberg.field.optional": "true"
                    }
                },
                {
                    "Name": "updated_at",
                    "Type": "timestamp",
                    "Parameters": {
                        "iceberg.field.current": "true",
                        "iceberg.field.id": "5",
                        "iceberg.field.optional": "false"
                    }
                }
            ],
            "Location": "s3://<テーブル ID>--table-s3",
            "InputFormat": "",
            "OutputFormat": "",
            "Compressed": false,
            "NumberOfBuckets": 0,
            "SortColumns": [],
            "StoredAsSubDirectories": false
        },
        "ViewOriginalText": "",
        "ViewExpandedText": "",
        "TableType": "customer",
        "Parameters": {
            "createdBy": "123456789012",
            "s3TableArn": "arn:aws:s3tables:ap-northeast-1:123456789012:bucket/my-table-bucket/table/<テーブル UUID>",
            "ownerAccountId": "123456789012",
            "metadata_location": "s3://<テーブル ID>--table-s3/metadata/00001-<UUID>.metadata.json",
            "format": "ICEBERG",
            "warehouse_location": "s3://<テーブル ID>--table-s3",
            "client.region": "ap-northeast-1",
            "table_type": "ICEBERG"
        },
        "CreatedBy": "",
        "IsRegisteredWithLakeFormation": true,
        "CatalogId": "123456789012:s3tablescatalog/my-table-bucket",
        "VersionId": "<バージョン ID>",
        "FederatedTable": {
            "Identifier": "sales_members",
            "DatabaseIdentifier": "analytics_mydb",
            "ConnectionName": "aws:s3tables",
            "ConnectionType": "aws:s3tables"
        },
        "IsMultiDialectView": false,
        "IsMaterializedView": false
    }
}
```

## 初回同期のスナップショット

初回同期では、既存の 5 行が 1 つの `overwrite` スナップショットとして書き込まれていました。

```sql
SELECT committed_at, snapshot_id, parent_id, operation, summary
FROM "sales_members$snapshots"
ORDER BY committed_at;
```

| 項目 | 値 |
| --- | --- |
| operation | `overwrite` |
| added-data-files | 2 |
| added-records | 5 |
| total-delete-files | 0 |
| iceberg-version | Apache Iceberg 1.7.1 (2 回目以降の書き込みは 1.11.0) |

## ソースの操作ごとの挙動

初回同期の時点で、ソースのテーブルには `member_id` が 1001、1002、1004、1005、1008 の 5 行がありました。ここに、存在しない `member_id = 9001` の行を新しく INSERT し、同じ行に対して UPDATE と DELETE を順に実行しました。最後の DELETE で、ソースは元の 5 行に戻っています。

| 順番 | ソースで実行した操作 | 操作後のソースの 9001 |
| --- | --- | --- |
| 1 | `INSERT` で 9001 を新規追加 | あり |
| 2 | `UPDATE` で rank を別の値に変更 | あり (rank が変わった) |
| 3 | `UPDATE` で同じ値を再設定 (値を変えない UPDATE) | あり (変化なし) |
| 4 | `DELETE` で 9001 を削除 | なし |

各操作で PostgreSQL 側で実行した SQL は次のとおりです。操作ごとに 1 トランザクションで実行し、S3 Tables 側の main に反映されたことを確認してから次の操作に進みました。

```sql
-- 1. INSERT
INSERT INTO sales.members (member_id, name, email, rank, updated_at)
VALUES (9001, 'test user 9001', 'user9001@example.com', 'bronze', now());

-- 2. UPDATE (rank を変更)
UPDATE sales.members SET rank = 'silver', updated_at = now() WHERE member_id = 9001;

-- 3. 値を変えない UPDATE (同じ値を再設定)
UPDATE sales.members SET rank = 'silver' WHERE member_id = 9001;

-- 4. DELETE
DELETE FROM sales.members WHERE member_id = 9001;
```

### equality delete とは

Iceberg v2 では、行の削除や更新を、データファイルを書き換えずに「削除ファイル」を追加して表現できます。削除ファイルには次の 2 種類があります。

| 種類 | 削除の指定方法 | 例 |
| --- | --- | --- |
| position delete | ファイルのパスと行の位置 | `data-001.parquet` の 3 行目を削除 |
| equality delete | 列の値 | `member_id = 9001` の行を削除 |

equality delete は、それより前に書かれたデータファイルのうち、指定した値に一致する行を読み取り時に除外します。書き込み側は古い行がどのファイルにあるかを調べなくて済むため、CDC のような細かい更新の取り込みでよく使われます。その代わり、読み取り時に除外の処理が必要になり、古い行もファイルに物理的に残ります。

### 書き込みの方式

検証では、統合はすべての操作を「equality delete + 新しい行」で書き込んでいました。INSERT でも、同じ主キーの行を消す equality delete が付いていました。

```mermaid
flowchart TB
  subgraph I["INSERT"]
    I1["equality delete<br/>member_id = 9001"] --- I2["データファイル<br/>9001 の新しい行"]
  end
  subgraph U["UPDATE (値を変えない UPDATE も同じ)"]
    U1["equality delete<br/>member_id = 9001"] --- U2["データファイル<br/>9001 の更新後の行"]
  end
  subgraph D["DELETE"]
    D1["equality delete<br/>member_id = 9001"]
  end
```

| ソースの操作 | operation | 追加された行 | 追加された equality delete | main で見える結果 |
| --- | --- | --- | --- | --- |
| INSERT | `overwrite` | 1 | 1 | 9001 が 1 行増えた |
| UPDATE | `overwrite` | 1 (更新後の行) | 1 | 9001 が更新後の値になった |
| 値を変えない UPDATE | `overwrite` | 1 | 1 | 見た目は変わらなかった |
| DELETE | `delete` | 0 | 1 | 9001 が消えた |

### ソースから main に見えるまでの時間

各操作は、まず `staging` にスナップショットが作られ、別のスナップショット ID で `main` に公開されていました。

| 操作 | ソースのコミット | staging | main に公開 | ソースから main まで |
| --- | --- | --- | --- | --- |
| INSERT | 05:38:47 | 05:39:53 | 05:39:54 | 約 67 秒 |
| UPDATE | 05:44:25 | 05:45:53 | 05:47:53 | 約 3 分 28 秒 |
| 値を変えない UPDATE | 05:51:40 | 05:52:53 | 05:52:53 | 約 74 秒 |
| DELETE | 05:55:22 | 05:56:53 | 05:58:53 | 約 3 分 31 秒 |

## スナップショットの中身

### スナップショットの一覧

`$snapshots` メタデータテーブルで、スナップショットごとの summary を確認しました。staging のスナップショットも混ざるため、`$history` と結合して main の系列かどうか (`is_current_ancestor`) を付けています。

```sql
SELECT s.committed_at, s.snapshot_id, s.parent_id,
       h.is_current_ancestor AS on_main,
       s.operation,
       s.summary['added-records'] AS add_rec,
       s.summary['added-equality-deletes'] AS add_eq,
       s.summary['integration.insert_total'] AS ins,
       s.summary['integration.update_total'] AS upd,
       s.summary['integration.delete_total'] AS del,
       s.summary['integration.checkpoint_id'] AS ckpt,
       s.summary['integration.last_source_commit_ts_ms'] AS src_ts
FROM "sales_members$snapshots" s
JOIN "sales_members$history" h ON s.snapshot_id = h.snapshot_id
ORDER BY s.committed_at;
```

結果は次のとおりです。時刻は UTC で、`src_ts` は読みやすいように UTC の時刻に換算した値を括弧で併記しています。

| committed_at | snapshot_id | parent_id | on_main | operation | add_rec | add_eq | ins | upd | del | ckpt | src_ts |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 04:47:41.590 | 3651303624479529228 | | true | overwrite | 5 | | | | | | |
| 05:39:53.554 | 7031929723838493474 | 3651303624479529228 | false | overwrite | 1 | 1 | 1 | 0 | 0 | 56 | 1796276327000 (05:38:47) |
| 05:39:54.024 | 8370555015175964117 | 3651303624479529228 | true | overwrite | 1 | 1 | 1 | 0 | 0 | 56 | 1796276327000 (05:38:47) |
| 05:45:53.675 | 7743129984597987442 | 7031929723838493474 | false | overwrite | 1 | 1 | 1 | 1 | 0 | 62 | 1796276665000 (05:44:25) |
| 05:47:53.622 | 8493794405296117796 | 8370555015175964117 | true | overwrite | 1 | 1 | 1 | 1 | 0 | 62 | 1796276665000 (05:44:25) |
| 05:52:53.568 | 75230637239805630 | 7743129984597987442 | false | overwrite | 1 | 1 | 1 | 2 | 0 | 69 | 1796277100000 (05:51:40) |
| 05:52:53.907 | 3325149557692664404 | 8493794405296117796 | true | overwrite | 1 | 1 | 1 | 2 | 0 | 69 | 1796277100000 (05:51:40) |
| 05:56:53.481 | 6718514539899643120 | 75230637239805630 | false | delete | | 1 | 1 | 2 | 1 | 73 | 1796277322000 (05:55:22) |
| 05:58:53.602 | 1110636334407559590 | 3325149557692664404 | true | delete | | 1 | 1 | 2 | 1 | 73 | 1796277322000 (05:55:22) |

1 行目が初回同期で、その後はソースの操作 1 回につき `on_main = false` (staging) と `on_main = true` (main) のスナップショットが 2 つずつ作られていました。

### main と staging の系列

`parent_id` をたどると、staging と main はそれぞれ別の系列になっていました。staging は 1 つ前の staging を親にし、main は 1 つ前の main を親にしています。分かれる起点は初回同期のスナップショットです。

```mermaid
flowchart LR
  M0["初回同期<br/>3651…"] --> M1["INSERT<br/>8370…"] --> M2["UPDATE<br/>8493…"] --> M3["値を変えない UPDATE<br/>3325…"] --> M4["DELETE<br/>1110…"]
  M0 --> S1["INSERT<br/>7031…"] --> S2["UPDATE<br/>7743…"] --> S3["値を変えない UPDATE<br/>7523…"] --> S4["DELETE<br/>6718…"]
  subgraph main["main ブランチ (on_main = true)"]
    M0
    M1
    M2
    M3
    M4
  end
  subgraph staging["staging ブランチ (on_main = false)"]
    S1
    S2
    S3
    S4
  end
```

各ブランチの先頭は `$refs` で確認できます。

DELETE の後に実行した結果は次のとおりです。main と staging は、それぞれ上の一覧で各系列の最後のスナップショットを指していました。

```sql
SELECT name, type, snapshot_id FROM "sales_members$refs";
```

| name | type | snapshot_id |
| --- | --- | --- |
| staging | BRANCH | 6718514539899643120 |
| main | BRANCH | 1110636334407559590 |

### summary に入っていた統合独自のキー

一覧の `ins` から `src_ts` までの列は、統合が summary に書き込んでいた独自のキーです。初回同期のスナップショットには入っていませんでした。

| 列 | summary のキー | 内容 |
| --- | --- | --- |
| ins | `integration.insert_total` | INSERT の累積件数 |
| upd | `integration.update_total` | UPDATE の累積件数 |
| del | `integration.delete_total` | DELETE の累積件数 |
| ckpt | `integration.checkpoint_id` | 統合のチェックポイント番号。増え続けるが連番ではない (56、62、69、73) |
| src_ts | `integration.last_source_commit_ts_ms` | ソースでコミットした時刻 (エポックミリ秒) |

<!-- 一覧から読み取れたことは次のとおりです。

- 累積件数は、1 つ前の main のスナップショットとの差を取ると、その回の操作の件数になる。例えば値を変えない UPDATE では `upd` が 1 から 2 に増えていた。INSERT と UPDATE は `add_rec` と `add_eq` が同じ形 (1 と 1) なので、区別するにはこの差を見る
- DELETE のスナップショットには、削除された主キーの値が入っていなかった。どの行が消えたかを知るには、equality delete ファイルの列統計を見るか、前後のデータを比べる必要がある
- `src_ts` は、ソースのコミットから S3 Tables に見えるまでの遅延の計測や、データの鮮度の監視に使えそう -->

## まとめ

| 観点 | 検証で確認した挙動 |
| --- | --- |
| 作られたテーブル | 名前空間 `<プレフィックス>_<DB 名>`、テーブル `<スキーマ名>_<テーブル名>`。Iceberg v2、列はソースと同じ、主キーでバケット分割 |
| 書き込み方式 | すべての操作を equality delete で表現していた。INSERT と UPDATE は `overwrite`、DELETE は `delete` |
| ブランチ | `staging` に書いてから `main` に公開していた。`$snapshots` を見るときは main の系列に絞る |
| 反映の遅延 | ソースのコミットから main まで約 1 分から 3 分半 |
| summary | `integration.last_source_commit_ts_ms`、`checkpoint_id`、操作別の累積件数が入っていた。DELETE された主キーは入っていなかった |

## 参考リンク

- [Aurora PostgreSQL zero-ETL integration with Amazon S3 Tables (preview)](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-postgresql-s3-tables-preview/)
- [Amazon Aurora のゼロ ETL 統合](https://docs.aws.amazon.com/ja_jp/AmazonRDS/latest/AuroraUserGuide/zero-etl.html)
- [Getting started with Aurora zero-ETL integrations](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/zero-etl.setting-up.html)
- [Iceberg Table Spec (Row-level Deletes)](https://iceberg.apache.org/spec/#row-level-deletes)
