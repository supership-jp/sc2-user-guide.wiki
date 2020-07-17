# レコメンド API 要件整理

開発予定の API は下記 3 点の予定。また、これらの API はフロントから直接コールすることも可能だが、配信基盤にインテグレーションされ、フロントから直接コールはしない想定。

1. ユーザーベース API
2. アイテムベース API
3. カテゴリランキング API
4. 商品ランキング API

## ユーザーベース API

下記 3 種類のレコメンドに対応する API.

- 周期性レコメンド(type=cyclic)
- ユーザ軸レコメンド(閲覧)(type=user-view)
- ユーザ軸レコメンド(購買)(type=user-purchase)

リクエストパラメータ:

| 種別   | パラメータ名        | 概要                                                                                                                                                                                               |
| ------------  | ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| クエリ | data_type (必須)            | データファイル種別。事前にマスタにセットしたデータファイル種別に基づき設定。                                                                                                                    |
| クエリ | org   (必須)                | 本システムが発行する 利用契約ごとの ID                                                                                                                                                             |
| クエリ | size                | 取得件数                                                                                                                                                                                           |
| クエリ | exclude.shop_id     | レスポンスから除外するショップ ID。カンマ(,)繋ぎで複数指定可能。                                                                                                                                 |
| クエリ | include.shop_id      | レスポンスに含めるショップID。カンマ(,)繋ぎで複数指定可能。                                                                                                               |
| クエリ | exclude.category_id1 | レスポンスから除外するカテゴリ ID1。カンマ(,)繋ぎで複数指定可能。                                                                                                                                 |
| クエリ | include.category_id1  | レスポンスに含めるカテゴリID1。カンマ(,)繋ぎで複数指定可能。                                                                                                                |
| クエリ | exclude.category_id2  |レスポンスから除外するカテゴリID2。カンマ(,)繋ぎで複数指定可能。                                                                                                                                 |
| クエリ | include.category_id2   | レスポンスに含めるカテゴリID2。カンマ(,)繋ぎで複数指定可能。                                                                                                                    |
| クエリ | exclude.product_id           | レスポンスから除外する商品ID。繋ぎで複数指定可能。  
| クエリ | include.product_id| レスポンスに含める商品ID。カンマ(,)繋ぎで複数指定可能。|                                                                                                                                
| クエリ | score_min|  スコアがこれより低い商品はレスポンスしない(スコアのレンジは 0-1)  |                                                                                                                            
| クエリ | score_max           | スコアがこれより高い商品はレスポンスしない(スコアのレンジは 0-1)（socre_min以上の値を設定） |                                                                                                                                 
| クエリ | index               | 取得開始位置(デフォルト: 0)。ページング時に利用。先頭が 0 の index                                                                                                                                 |
| クエリ | sort                | 降順=desc/昇順=asc/ランダム=random                                                                                                                                                                 |
| Cookie | ss_uid                |  S4Ads 用のユーザ識別子（ex: ss_uid=16fc22081d4_805ace84-080f-4aca-b80e-b8604ffd4585）                                                                                                                                                      |
| Cookie | mid  (必須)            | メディア発行のユーザID                                                                                                             |

リクエスト:

```sh
curl "https://example.com"
```

レスポンス:

レスポンスの中身は S4Ads-Recommend-API に準拠する.
| 種別   | パラメータ名        | 概要                                                                                                                                                                                               |
| ------ | ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| クエリ | query_id           | クエリのキャッシュを取るようにしてその識別子を設定するか確認中。                                                                                                                       |
| クエリ | pageInfo             | ページ情報 (total=ヒットした総件数、count=件数、page=ページ位置、pageCount=総ページ数)                                                                                                                                                          |
| クエリ |hits(必須)     | クエリーの結果(rec_id=レコメンドID、seq_exhibit_id=ロットナンバー（商品ID）、categ_id=カテゴリID、seq_shop_id=ショップID)                                                                                                                                |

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

## アイテムベース API

下記 4 種類のレコメンドに対応する API.

- アイテム軸レコメンド(閲覧)&コンテンツベース(item-view_content)
- アイテム軸レコメンド(閲覧)&コンテンツベース(item-view_content)+カテゴリランキング(閲覧)→ **カテゴリランキングはカテゴリフィルタ機能で代用可能??**
- アイテム軸レコメンド(閲覧)&コンテンツベース&ストアフィルタ(item-view_content_filter-store)→ **ストアフィルタはショップ ID フィルタ機能で代用可能??**
- アイテム軸レコメンド(購買)&ストアフィルタ(item-purchase_filter-store)→ **ストアフィルタはショップ ID フィルタ機能で代用可能??**

リクエストパラメータ:

| 種別   | パラメータ名        | 概要                                                                                                                                                                                               |
| ------ | ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| クエリ | data_type           | データファイル種別。事前にマスタにセットしたデータファイル種別に基づき設定.                                                                                                                        |
| クエリ | org                 | 本システムが発行する 利用契約ごとの ID                                                                                                                                                             |
| クエリ | exclude.shop_id     | レスポンスから除外するショップ ID。カンマ(,)繋ぎで複数指定可能。                                                                                                                                 |
| クエリ | include.shop_id      | レスポンスに含めるショップID。カンマ(,)繋ぎで複数指定可能。                                                                                                               |
| クエリ | exclude.category_id1 | レスポンスから除外するカテゴリ ID1。カンマ(,)繋ぎで複数指定可能。                                                                                                                                 |
| クエリ | include.category_id1  | レスポンスに含めるカテゴリID1。カンマ(,)繋ぎで複数指定可能。                                                                                                                |
| クエリ | exclude.category_id2  |レスポンスから除外するカテゴリID2。カンマ(,)繋ぎで複数指定可能。                                                                                                                                 |
| クエリ | include.category_id2   | レスポンスに含めるカテゴリID2。カンマ(,)繋ぎで複数指定可能。                                                                                                                    |
| クエリ | exclude.product_id           | レスポンスから除外する商品ID。繋ぎで複数指定可能。  
| クエリ | include.product_id| レスポンスに含める商品ID。カンマ(,)繋ぎで複数指定可能。|                                                                                                                                
| クエリ | score_min|  スコアがこれより低い商品はレスポンスしない(スコアのレンジは 0-1)  |                                                                                                                            
| クエリ | score_max           | スコアがこれより高い商品はレスポンスしない(スコアのレンジは 0-1)（socre_min以上の値を設定） |                                                                                                                                 
| クエリ | index               | 取得開始位置(デフォルト: 0)。ページング時に利用。先頭が 0 の index                                                                                                                                 |
| クエリ | sort                | 降順=desc/昇順=asc/ランダム=random                                                                                                                                                                 |
| Cookie | ss_uid                |  S4Ads 用のユーザ識別子（ex: ss_uid=16fc22081d4_805ace84-080f-4aca-b80e-b8604ffd4585）                                                                                                                                                      |
| クエリ  | mid  (必須)            | メディア発行のユーザID                                                                                                          |
| クエリ  | shop_id           | 店舗ID                                                                                                          |
| クエリ  | product_id            | 商品ID                                                                                                          |
| クエリ  | category_id            | カテゴリID                                                                                                         |
| クエリ  | category_id1            | 第1階層カテゴリID                                                                                                          |
| クエリ  | category_id2           | 第2階層カテゴリID                                                                                                          |

リクエスト:

```sh
curl "https://example.com"
```

レスポンス:

レスポンスの中身は S4Ads-Recommend-API に準拠する.
| 種別   | パラメータ名        | 概要                                                                                                                                                                                               |
| ------ | ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| クエリ | query_id           | クエリのキャッシュを取るようにしてその識別子を設定するか確認中。                                                                                                                     |
| クエリ | pageInfo             | ページ情報 (total=ヒットした総件数、count=件数、page=ページ位置、pageCount=総ページ数)                                                                                                                                                          |
| クエリ |hits(必須)    | クエリーの結果(rec_id=レコメンドID、seq_exhibit_id=ロットナンバー（商品ID）、categ_id=カテゴリID、seq_shop_id=ショップID)                                                                                                                                |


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
{}
]
}
```

## 商品ランキング API

リクエストパラメータ:

| 種別   | パラメータ名        | 概要                                                                                  |
| ------ | ------------------- | ------------------------------------------------------------------------------------- |
| クエリ | rank_term           | 集計期間（日次=D/週次=W/月次=M）          |
| クエリ | rank_type           | 集計種別(購買=PURCHASE/閲覧=VIEW)          |
| クエリ | org   (必須)                | 本システムが発行する 利用契約ごとの ID                                                                                                                                                             |
| クエリ | size                | 取得件数                                                                                                                                                                                           |
| クエリ | exclude.shop_id     | レスポンスから除外するショップ ID。カンマ(,)繋ぎで複数指定可能。                                                                                                                                 |
| クエリ | include.shop_id      | レスポンスに含めるショップID。カンマ(,)繋ぎで複数指定可能。                                                                                                               |
| クエリ | exclude.category_id1 | レスポンスから除外するカテゴリ ID1。カンマ(,)繋ぎで複数指定可能。                                                                                                                                 |
| クエリ | include.category_id1  | レスポンスに含めるカテゴリID1。カンマ(,)繋ぎで複数指定可能。                                                                                                                |
| クエリ | exclude.category_id2  |レスポンスから除外するカテゴリID2。カンマ(,)繋ぎで複数指定可能。                                                                                                                                 |
| クエリ | include.category_id2   | レスポンスに含めるカテゴリID2。カンマ(,)繋ぎで複数指定可能。                                                                                                                    |
| クエリ | exclude.product_id           | レスポンスから除外する商品ID。繋ぎで複数指定可能。  
| クエリ | include.product_id| レスポンスに含める商品ID。カンマ(,)繋ぎで複数指定可能。|                                                                                                                                
| クエリ | score_min|  スコアがこれより低い商品はレスポンスしない(スコアのレンジは 0-1)  |                                                                                                                            
| クエリ | score_max           | スコアがこれより高い商品はレスポンスしない(スコアのレンジは 0-1)（socre_min以上の値を設定） |    
| Cookie | ss_uid                |  S4Ads 用のユーザ識別子（ex: ss_uid=16fc22081d4_805ace84-080f-4aca-b80e-b8604ffd4585）                                                                                                                                                      |
| Cookie | mid  (必須)            | メディア発行のユーザID                                                                                                             |
|category_id1          | 第1階層カテゴリID                                                                                                             |
リクエスト:

```sh
curl "https://example.com"
```

レスポンス:

レスポンスの中身は S4Ads-Recommend-API に準拠する.

```json
{
  "id": "bqv4fmha9qci2ebul6a0",
  "status": "success",
  "ad_type": 0,
  "num": 3,
  "list": [
    {
      "backend": "RecommendEngine",
      "raw": "[rawの中身はproductと同一]",
      "product": {
        "id": "11873574",
        "product_id": "11873574",
        "title": "サンプル名称1",
        "description": null,
        "on_sale": false,
        "price": "0",
        "sales_price": "0",
        "discount_rate": "NaN",
        "point_value": null,
        "is_available": true,
        "main_image_link": "http://example.com/1.jpg",
        "additional_image_link": "https://example.com/1.jpg",
        "free_shipping": false,
        "shop_name": "サンプル名称1",
        "shop_id": "2183568"
      },
      "tracking": {
        "imp": {
          "url": "https://ev.tpocdm.de/v1/ev/?ev=imp&id=bqv4fmha9qci2ebul6a0&di=di08-4&org=testOrg&tpoid=mnopqrs:req_3:DS-E:1.4:DU-C_item3:DU-C_item_version3::DU-C:8.5:11873574",
          "type": 1,
          "seq": 0
        },
        "click": {
          "rd": "https://ev.tpocdm.de/v1/ev/?id=bqv4fmha9qci2ebul6a0&di=di08-4&org=testOrg&ev=rd&rd=https://e.s4p.jp/e?p=c3NfZXZfAQBzgwQZwd3eEgVrhRKLxgHmynTGUE69VAwC1_QyIZTYLBu6CuRUlpFfPLkA55kdwPzv26WnFXkHmsDpmIRgpNbHb52O-G4G7WQmWMwc2ySxmvXMHJSxCpqXdBOeMpiwqoIU9-LObM4gR0JX0HXrElrM3h1CjXshdzjEfE9cJo0QfYVnqhJs230ZeDu3SkcxlYhyKnBo_aVX1xFOskTsyeCPLNDPKBxocCdEubqgAkVvHPW5D6USqUEp1c92OtJ57YKhT2KqOVAztGeTaQP5lQoVigVutv6pHJpwsHgDEf2qsUMDHWlqqcKcMQ-7FWYfbZkSwRhswFyq2gZjl9Msfke2VzhfyZT2HIvPphEDlD-1fx7M5Pbv6jJhwFUYN7yGEibkZM_EUhIM7Q",
          "cl": [
            {
              "url": "https://ev.tpocdm.de/v1/ev/?id=bqv4fmha9qci2ebul6a0&di=di08-4&org=testOrg&ev=cl",
              "type": 3,
              "seq": 0
            }
          ],
          "link": "https://example.com/item/1"
        },
        "viewables": [
          {
            "url": "https://ev.tpocdm.de/v1/ev/?ev=view&id=bqv4fmha9qci2ebul6a0&di=di08-4&org=testOrg&tpoid=mnopqrs:req_3:DS-E:1.4:DU-C_item3:DU-C_item_version3::DU-C:8.5:11873574",
            "type": 2,
            "seq": 0
          }
        ],
        "events": null
      }
    }
  ]
}
```

## カテゴリランキング（閲覧） API

リクエストパラメータ:

| 種別   | パラメータ名        | 概要                                                                                  |
| ------ | ------------------- | ------------------------------------------------------------------------------------- |
| クエリ | data_type           | データファイル種別。事前にマスタにセットしたデータファイル種別に基づき設定.           |
| クエリ | org                 | 本システムが発行する 利用契約ごとの ID                                                |
| クエリ | size                | 取得件数                                                                              |
| クエリ | exclude.category_id | レスポンスから除外するカテゴリ ID。カンマ(,)つなぎで複数指定可能。                    |
| クエリ | filter.category_id  | カテゴリ ID が等しくなる商品だけをレスポンスに含む。カンマ(,)つなぎで複数指定可能。   |
| クエリ | index               | 取得開始位置(デフォルト: 0)。ページング時に利用。先頭が 0 の index                    |
| Cookie | tpou                | ユーザー識別子(ex: tpou=b8hpcg8hv3amvi9dol0g)                                         |
| Cookie | ss_uid              | S4Ads 用のユーザ識別子（ex: ss_uid=16fc22081d4_805ace84-080f-4aca-b80e-b8604ffd4585） |

リクエスト:

```sh
curl "https://example.com"
```

レスポンス:

レスポンスの中身は S4Ads-Recommend-API に準拠する.

```json
{
  "id": "bqv4fmha9qci2ebul6a0",
  "status": "success",
  "ad_type": 0,
  "num": 3,
  "list": [
    {
      "backend": "RecommendEngine",
      "raw": "[rawの中身はcategoryと同一]",
      "category": {
        "id": "1234"
      },
      "tracking": {
        "imp": {
          "url": "https://ev.tpocdm.de/v1/ev/?ev=imp&id=bqv4fmha9qci2ebul6a0&di=di08-4&org=testOrg&tpoid=mnopqrs:req_3:DS-E:1.4:DU-C_item3:DU-C_item_version3::DU-C:8.5:11873574",
          "type": 1,
          "seq": 0
        },
        "click": {
          "rd": "https://ev.tpocdm.de/v1/ev/?id=bqv4fmha9qci2ebul6a0&di=di08-4&org=testOrg&ev=rd&rd=https://e.s4p.jp/e?p=c3NfZXZfAQBzgwQZwd3eEgVrhRKLxgHmynTGUE69VAwC1_QyIZTYLBu6CuRUlpFfPLkA55kdwPzv26WnFXkHmsDpmIRgpNbHb52O-G4G7WQmWMwc2ySxmvXMHJSxCpqXdBOeMpiwqoIU9-LObM4gR0JX0HXrElrM3h1CjXshdzjEfE9cJo0QfYVnqhJs230ZeDu3SkcxlYhyKnBo_aVX1xFOskTsyeCPLNDPKBxocCdEubqgAkVvHPW5D6USqUEp1c92OtJ57YKhT2KqOVAztGeTaQP5lQoVigVutv6pHJpwsHgDEf2qsUMDHWlqqcKcMQ-7FWYfbZkSwRhswFyq2gZjl9Msfke2VzhfyZT2HIvPphEDlD-1fx7M5Pbv6jJhwFUYN7yGEibkZM_EUhIM7Q",
          "cl": [
            {
              "url": "https://ev.tpocdm.de/v1/ev/?id=bqv4fmha9qci2ebul6a0&di=di08-4&org=testOrg&ev=cl",
              "type": 3,
              "seq": 0
            }
          ],
          "link": "https://example.com/item/1"
        },
        "viewables": [
          {
            "url": "https://ev.tpocdm.de/v1/ev/?ev=view&id=bqv4fmha9qci2ebul6a0&di=di08-4&org=testOrg&tpoid=mnopqrs:req_3:DS-E:1.4:DU-C_item3:DU-C_item_version3::DU-C:8.5:11873574",
            "type": 2,
            "seq": 0
          }
        ],
        "events": null
      }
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
