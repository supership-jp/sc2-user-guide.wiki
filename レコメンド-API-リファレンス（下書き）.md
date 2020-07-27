# SC2 API Connect - レコメンド API 実装マニュアル

レコメンド API は下記 5 点の API を提供する.

1. ユーザーベース API
1. アイテムベース API
1. カテゴリランキング API
1. 商品ランキング API
1. リアルタイムレコメンド

## ユーザーベース API

下記 3 種類のレコメンドに対応する API.

- 周期性レコメンド(type=cyclic)
- ユーザ軸レコメンド(閲覧)(type=user-view)
- ユーザ軸レコメンド(購買)(type=user-purchase)

リクエストパラメータ:

| 種別   | パラメータ名         | 概要                                                                                         |
| ------ | -------------------- | -------------------------------------------------------------------------------------------- |
| クエリ | data_type (必須)     | データファイル種別。事前にマスタにセットしたデータファイル種別に基づき設定。                 |
| クエリ | org (必須)           | 本システムが発行する 利用契約ごとの ID                                                       |
| クエリ | size                 | 取得件数                                                                                     |
| クエリ | exclude.shop_id      | レスポンスから除外するショップ ID。カンマ(,)繋ぎで複数指定可能。                             |
| クエリ | include.shop_id      | レスポンスに含めるショップ ID。カンマ(,)繋ぎで複数指定可能。                                 |
| クエリ | exclude.category_id  | レスポンスから除外するカテゴリ ID。カンマ(,)繋ぎで複数指定可能。                             |
| クエリ | include.category_id  | レスポンスに含めるカテゴリ ID。カンマ(,)繋ぎで複数指定可能。                                 |
| クエリ | exclude.category_id1 | レスポンスから除外するカテゴリ ID1。カンマ(,)繋ぎで複数指定可能。                            |
| クエリ | include.category_id1 | レスポンスに含めるカテゴリ ID1。カンマ(,)繋ぎで複数指定可能。                                |
| クエリ | exclude.category_id2 | レスポンスから除外するカテゴリ ID2。カンマ(,)繋ぎで複数指定可能。                            |
| クエリ | include.category_id2 | レスポンスに含めるカテゴリ ID2。カンマ(,)繋ぎで複数指定可能。                                |
| クエリ | exclude.product_id   | レスポンスから除外する商品 ID。繋ぎで複数指定可能。                                          |
| クエリ | include.product_id   | レスポンスに含める商品 ID。カンマ(,)繋ぎで複数指定可能。                                     |
| クエリ | score_min            | スコアがこれより低い商品はレスポンスしない(スコアのレンジは 0-1)                             |
| クエリ | score_max            | スコアがこれより高い商品はレスポンスしない(スコアのレンジは 0-1)（socre_min 以上の値を設定） |
| クエリ | index                | 取得開始位置(デフォルト: 0)。ページング時に利用。先頭が 0 の index                           |
| クエリ | sort                 | 降順=desc/昇順=asc/ランダム=random                                                           |
| クエリ | ss_uid               | S4Ads 用のユーザ識別子（ex: ss_uid=16fc22081d4_805ace84-080f-4aca-b80e-b8604ffd4585）        |
| クエリ | mid (必須)           | メディア発行のユーザ ID                                                                      |

リクエスト:

```sh
curl "https://r.com"
```

レスポンス:

| 種別       | パラメータ名 | 概要                                                                                                                          |
| ---------- | ------------ | ----------------------------------------------------------------------------------------------------------------------------- |
| レスポンス | query_id     | クエリのキャッシュを取るようにしてその識別子を設定するか確認中。                                                              |
| レスポンス | pageInfo     | ページ情報 (total=ヒットした総件数、count=件数、page=ページ位置、pageCount=総ページ数)                                        |
| レスポンス | hits(必須)   | クエリーの結果(rec_id=レコメンド ID、seq_exhibit_id=ロットナンバー（商品 ID）、categ_id=カテゴリ ID、seq_shop_id=ショップ ID) |

```json
{
  "id": "aed917f3-afc7-4424-8872-d0333c92dfd0",
  "status": "success",
  "ad_type": 1,
  "num": 1,
  "list": [
    {
      "backend": "SC2-R",
      "raw": {
        "rec_id": "sc2r-aG9nZXwxfDF8MXwxfDI",
        "seq_exhibit_id": 1,
        "categ_id": 1,
        "seq_shop_id": 1
      },
      "product": {
        "id": "sc2r-aG9nZXwxfDF8MXwxfDI",
        "product_id": 1,
        "shop_id": 1,
        "category_id": 1
      },
      "tracking": {
        "imp": {
          "url": "https://ev.tpocdm.de/v1/ev?ev=imp&id=bsajohe4t9k8m0lg41u0&di=bw3g56m40rw006rajwh0&org=1&tpoid=1:577:368:358:1:309:1::489:1:sc2r-aG9nZXwxfDF8MXwxfDI",
          "type": 1,
          "seq": 0
        },
        "click": {
          "rd": "https://ev.tpocdm.de/v1/ev?id=bsajohe4t9k8m0lg41u0&di=bw3g56m40rw006rajwh0&org=1&tpoid=1:577:368:358:1:309:1::489:1:sc2r-aG9nZXwxfDF8MXwxfDI&ev=rd&rd=どうすんだ？？？",
          "cl": [
            {
              "url": "https://ev.tpocdm.de/v1/ev?id=bsajohe4t9k8m0lg41u0&di=bw3g56m40rw006rajwh0&org=1&tpoid=1:577:368:358:1:309:1::489:1:sc2r-aG9nZXwxfDF8MXwxfDI&ev=cl",
              "type": 3,
              "seq": 0
            }
          ]
        },
        "viewable": [
          {
            "url": "https://ev.tpocdm.de/v1/ev?ev=view&id=bsajohe4t9k8m0lg41u0&di=bw3g56m40rw006rajwh0&org=1&tpoid=1:577:368:358:1:309:1::489:1:sc2r-aG9nZXwxfDF8MXwxfDI",
            "type": 2,
            "seq": 0
          }
        ],
        "events": []
      }
    }
  ]
}
```

## アイテムベース API

下記 4 種類のレコメンドに対応する API.

- アイテム軸レコメンド(閲覧)&コンテンツベース
- アイテム軸レコメンド(閲覧)&コンテンツベース&ストアフィルタ
- アイテム軸レコメンド(購買)&ストアフィルタ

リクエストパラメータ:

| 種別   | パラメータ名         | 概要                                                                                         |
| ------ | -------------------- | -------------------------------------------------------------------------------------------- |
| クエリ | data_type            | データファイル種別。事前にマスタにセットしたデータファイル種別に基づき設定.                  |
| クエリ | org                  | 本システムが発行する 利用契約ごとの ID                                                       |
| クエリ | exclude.shop_id      | レスポンスから除外するショップ ID。カンマ(,)繋ぎで複数指定可能。                             |
| クエリ | include.shop_id      | レスポンスに含めるショップ ID。カンマ(,)繋ぎで複数指定可能。                                 |
| クエリ | exclude.category_id  | レスポンスから除外するカテゴリ ID。カンマ(,)繋ぎで複数指定可能。                             |
| クエリ | include.category_id  | レスポンスに含めるカテゴリ ID。カンマ(,)繋ぎで複数指定可能。                                 |
| クエリ | exclude.category_id1 | レスポンスから除外するカテゴリ ID1。カンマ(,)繋ぎで複数指定可能。                            |
| クエリ | include.category_id1 | レスポンスに含めるカテゴリ ID1。カンマ(,)繋ぎで複数指定可能。                                |
| クエリ | exclude.category_id2 | レスポンスから除外するカテゴリ ID2。カンマ(,)繋ぎで複数指定可能。                            |
| クエリ | include.category_id2 | レスポンスに含めるカテゴリ ID2。カンマ(,)繋ぎで複数指定可能。                                |
| クエリ | exclude.product_id   | レスポンスから除外する商品 ID。繋ぎで複数指定可能。                                          |
| クエリ | include.product_id   | レスポンスに含める商品 ID。カンマ(,)繋ぎで複数指定可能。                                     |
| クエリ | score_min            | スコアがこれより低い商品はレスポンスしない(スコアのレンジは 0-1)                             |
| クエリ | score_max            | スコアがこれより高い商品はレスポンスしない(スコアのレンジは 0-1)（socre_min 以上の値を設定） |
| クエリ | index                | 取得開始位置(デフォルト: 0)。ページング時に利用。先頭が 0 の index                           |
| クエリ | sort                 | 降順=desc/昇順=asc/ランダム=random                                                           |
| クエリ | size                 | 取得件数                                                                                     |
| クエリ | ss_uid               | S4Ads 用のユーザ識別子（ex: ss_uid=16fc22081d4_805ace84-080f-4aca-b80e-b8604ffd4585）        |
| クエリ | mid (必須)           | メディア発行のユーザ ID                                                                      |
| クエリ | shop_id              | 店舗 ID                                                                                      |
| クエリ | product_id           | 商品 ID                                                                                      |
| クエリ | category_id          | カテゴリ ID                                                                                  |
| クエリ | category_id1         | 第 1 階層カテゴリ ID                                                                         |
| クエリ | category_id2         | 第 2 階層カテゴリ ID                                                                         |

リクエスト:

```sh
curl "https://example.com"
```

レスポンス:

レスポンスの中身は S4Ads-Recommend-API に準拠する.
| 種別 | パラメータ名 | 概要 |
| ------ | ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| レスポンス | query_id | クエリのキャッシュを取るようにしてその識別子を設定するか確認中。 |
| レスポンス | pageInfo | ページ情報 (total=ヒットした総件数、count=件数、page=ページ位置、pageCount=総ページ数) |
| レスポンス |hits(必須) | クエリーの結果(rec_id=レコメンド ID、seq_exhibit_id=ロットナンバー（商品 ID）、categ_id=カテゴリ ID、seq_shop_id=ショップ ID) |

```json
{
  "query_id": "string",
  "pageInfo": {
    "total": 0,
    "count": 0,
    "page": 0,
    "pageCount": 0
  },
  "hits": [
    {
      "rec_id": "sc2r-aG9nZXwxfDF8MXwxfDI",
      "seq_exhibit_id": 1,
      "categ_id": 1,
      "seq_shop_id": 1
    }
  ]
}
```

## 商品ランキング API

リクエストパラメータ:

| 種別   | パラメータ名         | 概要                                                                                         |
| ------ | -------------------- | -------------------------------------------------------------------------------------------- |
| クエリ | rank_term            | 集計期間（日次=D/週次=W/月次=M）                                                             |
| クエリ | rank_type            | 集計種別(購買=PURCHASE/閲覧=VIEW)                                                            |
| クエリ | org (必須)           | 本システムが発行する 利用契約ごとの ID                                                       |
| クエリ | size                 | 取得件数                                                                                     |
| クエリ | exclude.shop_id      | レスポンスから除外するショップ ID。カンマ(,)繋ぎで複数指定可能。                             |
| クエリ | include.shop_id      | レスポンスに含めるショップ ID。カンマ(,)繋ぎで複数指定可能。                                 |
| クエリ | exclude.category_id  | レスポンスから除外するカテゴリ ID。カンマ(,)繋ぎで複数指定可能。                             |
| クエリ | include.category_id  | レスポンスに含めるカテゴリ ID。カンマ(,)繋ぎで複数指定可能。                                 |
| クエリ | exclude.category_id1 | レスポンスから除外するカテゴリ ID1。カンマ(,)繋ぎで複数指定可能。                            |
| クエリ | include.category_id1 | レスポンスに含めるカテゴリ ID1。カンマ(,)繋ぎで複数指定可能。                                |
| クエリ | exclude.category_id2 | レスポンスから除外するカテゴリ ID2。カンマ(,)繋ぎで複数指定可能。                            |
| クエリ | include.category_id2 | レスポンスに含めるカテゴリ ID2。カンマ(,)繋ぎで複数指定可能。                                |
| クエリ | exclude.product_id   | レスポンスから除外する商品 ID。繋ぎで複数指定可能。                                          |
| クエリ | include.product_id   | レスポンスに含める商品 ID。カンマ(,)繋ぎで複数指定可能。                                     |
| クエリ | score_min            | スコアがこれより低い商品はレスポンスしない(スコアのレンジは 0-1)                             |
| クエリ | score_max            | スコアがこれより高い商品はレスポンスしない(スコアのレンジは 0-1)（socre_min 以上の値を設定） |
| クエリ | ss_uid               | S4Ads 用のユーザ識別子（ex: ss_uid=16fc22081d4_805ace84-080f-4aca-b80e-b8604ffd4585）        |
| クエリ | mid (必須)           | メディア発行のユーザ ID                                                                      |
| クエリ | category_id1         | 第 1 階層カテゴリ ID                                                                         |

リクエスト:

```sh
curl "https://example.com"
```

レスポンス:

レスポンスの中身は S4Ads-Recommend-API に準拠する.
| 種別 | パラメータ名 | 概要 |
| ------ | ------------------- | ------------------------------------------------------------------------------------- |
| レスポンス | query_id | クエリのキャッシュを取るようにしてその識別子を設定するか確認中。 |
| レスポンス | pageInfo | ページ情報 (total=ヒットした総件数、count=件数、page=ページ位置、pageCount=総ページ数)|
| レスポンス |hits(必須) | クエリーの結果(rec_id=レコメンド ID、seq_exhibit_id=ロットナンバー（商品 ID）、categ_id=カテゴリ ID、seq_shop_id=ショップ ID) |

```json
{
  "query_id": "string",
  "hits": [
    {
      "rec_id": "sc2r-aG9nZXwxfDF8MXwxfDI",
      "seq_exhibit_id": 1,
      "categ_id": 1,
      "seq_shop_id": 1
    }
  ]
}
```

## カテゴリランキング（閲覧） API

リクエストパラメータ:

| 種別   | パラメータ名 | 概要                                                                                  |
| ------ | ------------ | ------------------------------------------------------------------------------------- |
| クエリ | org (必須)   | 本システムが発行する 利用契約ごとの ID                                                |
| クエリ | size         | 取得件数                                                                              |
| クエリ | ss_uid       | S4Ads 用のユーザ識別子（ex: ss_uid=16fc22081d4_805ace84-080f-4aca-b80e-b8604ffd4585） |
| クエリ | mid (必須)   | メディア発行のユーザ ID                                                               |
| クエリ | category_id1 | 第 1 階層カテゴリ ID                                                                  |

リクエスト:

```sh
curl "https://example.com"
```

レスポンス:

レスポンスの中身は S4Ads-Recommend-API に準拠する.
| 種別 | パラメータ名 | 概要 |
| ------ | ------------------- | ------------------------------------------------------------------------------------- |
| クエリ | query_id | クエリのキャッシュを取るようにしてその識別子を設定するか確認中。 |
| クエリ |hits(必須) | クエリーの結果(rec_id=レコメンド ID、categ_id=カテゴリ ID) |

```json
{
  "query_id": "string",
  "hits": [
    {
      "rec_id": "sc2r-aG9nZXwxfDF8MXwxfDI",
      "categ_id": 1
    }
  ]
}
```

## リアルタイムレコメンド

リクエストパラメータ:

| 種別   | パラメータ名         | 概要                                                                                         |
| ------ | -------------------- | -------------------------------------------------------------------------------------------- |
| クエリ | data_type            | データファイル種別。事前にマスタにセットしたデータファイル種別に基づき設定.                  |
| クエリ | org                  | 本システムが発行する 利用契約ごとの ID                                                       |
| クエリ | size                 | 取得件数                                                                                     |
| クエリ | exclude.shop_id      | レスポンスから除外するショップ ID。カンマ(,)繋ぎで複数指定可能。                             |
| クエリ | include.shop_id      | レスポンスに含めるショップ ID。カンマ(,)繋ぎで複数指定可能。                                 |
| クエリ | exclude.category_id  | レスポンスから除外するカテゴリ ID。カンマ(,)繋ぎで複数指定可能。                             |
| クエリ | include.category_id  | レスポンスに含めるカテゴリ ID。カンマ(,)繋ぎで複数指定可能。                                 |
| クエリ | exclude.category_id1 | レスポンスから除外するカテゴリ ID1。カンマ(,)繋ぎで複数指定可能。                            |
| クエリ | include.category_id1 | レスポンスに含めるカテゴリ ID1。カンマ(,)繋ぎで複数指定可能。                                |
| クエリ | exclude.category_id2 | レスポンスから除外するカテゴリ ID2。カンマ(,)繋ぎで複数指定可能。                            |
| クエリ | include.category_id2 | レスポンスに含めるカテゴリ ID2。カンマ(,)繋ぎで複数指定可能。                                |
| クエリ | exclude.product_id   | レスポンスから除外する商品 ID。繋ぎで複数指定可能。                                          |
| クエリ | include.product_id   | レスポンスに含める商品 ID。カンマ(,)繋ぎで複数指定可能。                                     |
| クエリ | score_min            | スコアがこれより低い商品はレスポンスしない(スコアのレンジは 0-1)                             |
| クエリ | score_max            | スコアがこれより高い商品はレスポンスしない(スコアのレンジは 0-1)（socre_min 以上の値を設定） |
| クエリ | index                | 取得開始位置(デフォルト: 0)。ページング時に利用。先頭が 0 の index                           |
| クエリ | sort                 | 降順=desc/昇順=asc/ランダム=random                                                           |
| クエリ | ss_uid               | S4Ads 用のユーザ識別子（ex: ss_uid=16fc22081d4_805ace84-080f-4aca-b80e-b8604ffd4585）        |
| クエリ | mid (必須)           | メディア発行のユーザ ID                                                                      |
| クエリ | shop_id              | 店舗 ID                                                                                      |
| クエリ | product_id           | 商品 ID                                                                                      |
| クエリ | category_id          | カテゴリ ID                                                                                  |
| クエリ | category_id1         | 第 1 階層カテゴリ ID                                                                         |
| クエリ | category_id2         | 第 2 階層カテゴリ ID                                                                         |
| クエリ | weight               | 重み (score への履歴の影響度合い)                                                            |

リクエスト:

```sh
curl "https://example.com"
```

レスポンス:

レスポンスの中身は S4Ads-Recommend-API に準拠する.
| 種別 | パラメータ名 | 概要 |
| ------ | ------------------- | ------------------------------------------------------------------------------------- |
| レスポンス | query_id | クエリのキャッシュを取るようにしてその識別子を設定するか確認中。 |
| レスポンス |hits(必須) | クエリーの結果(rec_id=レコメンド ID、seq_exhibit_id=ロットナンバー（商品 ID）、categ_id=カテゴリ ID、seq_shop_id=ショップ ID) |

```json
{
  "query_id": "string",
  "hits": [
    {
      "rec_id": "sc2r-aG9nZXwxfDF8MXwxfDI",
      "seq_exhibit_id": 1,
      "categ_id": 1,
      "seq_shop_id": 1
    }
  ]
}
```

## データファイル一覧

### 商品情報（共通）

| Column No | 論理名       | 型     |
| --------- | ------------ | ------ |
| 0         | 商品 ID      | Int    |
| 1         | カテゴリ ID  | Int    |
| 2         | カテゴリ ID1 | Int    |
| 3         | カテゴリ ID2 | Int    |
| 4         | 店舗 ID      | Int    |
| 5         | スコア       | Double |

### [type=cyclic]周期性レコメンド

| Column No | 論理名   | 　型                                     |
| --------- | -------- | ---------------------------------------- |
| 0         | 会員 ID  | Int                                      |
| 1         | 商品情報 | Array[Array[Int,Int,Int,Int,Int,Double]] |
| 2         | 作成日   | Date                                     |

### [type=user-view]ユーザ軸レコメンド(閲覧)

| Column No | 論理名   | 　型                                     |
| --------- | -------- | ---------------------------------------- |
| 0         | 会員 ID  | Int                                      |
| 1         | 商品情報 | Array[Array[Int,Int,Int,Int,Int,Double]] |
| 2         | 作成日   | Date                                     |

### [type=user-purchase]ユーザ軸レコメンド(購買)

| Column No | 論理名   | 　型                                     |
| --------- | -------- | ---------------------------------------- |
| 0         | 会員 ID  | Int                                      |
| 1         | 商品情報 | Array[Array[Int,Int,Int,Int,Int,Double]] |
| 2         | 作成日   | Date                                     |

### [type=item-view_content] アイテム軸レコメンド(閲覧)&コンテンツベース

| Column No | 論理名                 | 　型                                     |
| --------- | ---------------------- | ---------------------------------------- |
| 0         | 会員 ID                | Int                                      |
| 1         | カテゴリ ID            | Int                                      |
| 2         | カテゴリ ID(第 1 階層) | Int                                      |
| 3         | カテゴリ ID(第 2 階層) | Int                                      |
| 4         | 店舗 ID                | Int                                      |
| 5         | 商品情報               | Array[Array[Int,Int,Int,Int,Int,Double]] |
| 6         | 作成日                 | Date                                     |

### [type=item-view_content_filter-store] アイテム軸レコメンド(閲覧)&コンテンツベース&ストアフィルタ

**API のフィルタ機能が十分であれば割愛可能？**

| Column No | 論理名                 | 　型                                     |
| --------- | ---------------------- | ---------------------------------------- |
| 0         | 会員 ID                | Int                                      |
| 1         | カテゴリ ID            | Int                                      |
| 2         | カテゴリ ID(第 1 階層) | Int                                      |
| 3         | カテゴリ ID(第 2 階層) | Int                                      |
| 4         | 店舗 ID                | Int                                      |
| 5         | 商品情報               | Array[Array[Int,Int,Int,Int,Int,Double]] |
| 6         | 作成日                 | Date                                     |

### [type=item-purchase_filter-store] アイテム軸レコメンド(購買)&コンテンツベース&ストアフィルタ

**API のフィルタ機能が十分であれば割愛可能？**

| Column No | 論理名                 | 　型                                     |
| --------- | ---------------------- | ---------------------------------------- |
| 0         | 会員 ID                | Int                                      |
| 1         | カテゴリ ID            | Int                                      |
| 2         | カテゴリ ID(第 1 階層) | Int                                      |
| 3         | カテゴリ ID(第 2 階層) | Int                                      |
| 4         | 店舗 ID                | Int                                      |
| 5         | 商品情報               | Array[Array[Int,Int,Int,Int,Int,Double]] |
| 6         | 作成日                 | Date                                     |

### [category-view-ranking] カテゴリランキング(閲覧)

| Column No | 論理名      | 　型 |
| --------- | ----------- | ---- |
| 0         | 会員 ID     | Int  |
| 1         | カテゴリ ID | Int  |
| 2         | ランク      | Int  |
| 4         | 作成日      | Date |

### [ranking] ランキング

| Column No | 論理名                   | 　型                                     |
| --------- | ------------------------ | ---------------------------------------- |
| 0         | 集計期間(日次/週次/月次) | Int                                      |
| 1         | 集計種別(購買/閲覧)      | Int                                      |
| 0         | 会員 ID                  | Int                                      |
| 1         | カテゴリ ID              | Int                                      |
| 5         | 商品情報                 | Array[Array[Int,Int,Int,Int,Int,Double]] |
| 4         | 作成日                   | Date                                     |
