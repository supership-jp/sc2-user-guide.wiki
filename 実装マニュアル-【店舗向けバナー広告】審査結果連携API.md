# 実装マニュアル - 【店舗向けバナー広告】審査結果連携API
店舗向けバナー広告において、WowAD審査システム(KCCS提供)とバナー広告の審査結果を連携するAPIについて記載します

## 認証

APIを利用するには認証が必要です。

### リクエスト方法

発行された認証トークンをAuthorizationヘッダに以下の形式で付与してください。

```
Authorization: token DM-ACCESS-TOKEN
```

curlの例
```shell
curl -H "Authorization: token DM-ACCESS-TOKEN" https://dm.tpocdm.com/order-api/v1/segments
```

### トークンの仕様

* 有効期限は永続
* トークンの無効化可能
* 権限スコープは組織単位での操作
  * 発行した組織のデータに対する全ての操作が可能

### セキュリティについて

以下の方法で担保します。

* IPホワイトリストによるアクセス制御
* トークンを用いた認証
  * 万が一トークンが流出・悪用された場合は無効化と再発行で対応してください


### 認証トークン

運用を考慮してSS側で作成の上、お知らせします。

有効期限が永続で、リフレッシュも不要なため、基本的に一度発行したら変更する必要はありません。


### 認証トークンの無効化方法

運用を考慮してSS側で対応するので、無効化が必要な場合はご連絡ください。

有効期限が永続で、リフレッシュも不要なため、有事の際にご利用いただく想定です。

## リクエストパラメータ
Method: `POST`

Path: `https://dm.tpocdm.com/order-api/v1/orders`

Request Body Schema:
`multipart/form-data`

形式で下記のパラメータが必要です.

| Path                                | Required | Type                  | Length | Description                                                                                             |
| ----------------------------------- | -------- | --------------------- | ------ | ------------------------------------------------------------------------------------------------------- |
| examination_result                               | Yes      | application/json      | -       | 審査結果オブジェクト                                                                                    |
| \$.shop_id                               | Yes      | Integer      | 1       | 店舗ID                                                                                    |
| \$.id                        | Yes        | Integer                | 20    | クリエイティブID                                                                                      |
| \$.status                             | Yes        | Enum Integer                | 1    | 1：審査OK　2:審査NG                                                                                              |
| \$.ng_description                      | -        | String                | 255    | 審査NGの場合、NG理由が返却                                                                                            |

```json
order={
    "origin_id": "1234567890",
    "name": "ディスプレイ広告_サイトトップバナー枠",
    "description": null,
    "start_at": "2020-01-01T09:00:00+0900",
    "end_at": "2020-01-31T09:00:00+0900",
    "state": "ACTIVE",
    "locations": [
        {
            "origin_id": "xxxxxxxx",
            "weight": 0.33
        },
        {
            "origin_id": "xxxxxxxx",
            "weight": 0.33
        },
        {
            "origin_id": "xxxxxxxx",
            "weight": 0.33
        }
    ],
    "creative": {
      "click_url": "http://wowma.jp/item/xxxxxxxx",
      "content": {
        "advertiser": "(店舗名)",
        "title": "(テキスト/訴求文言)",
        "description": null,
        "cta": null
      }
    },
    "segments": [
        {
            "segment_id": 1,
            "attr_id": 1
        },
        {
            "segment_id": 2,
            "attr_id": 7
        }
    ]
}
image=@banner.jpg
```

Response:

| Response Code | Response Body |
| ------------- | ------------- |
| 201           | Created       |
| 400           | Invalid Input |

#### Sample Response(OK)

```json
{
  "order": {
    "id": 1234567890,
    "origin_id": "1234567890",
    "name": "ディスプレイ広告_サイトトップバナー枠",
    "description": null,
    "start_at": "2020-01-01T00:00:00.000Z",
    "end_at": "2020-01-31T00:00:00.000Z",
    "state": "ACTIVE",
    "locations": [
      {
        "id": 1234567890, <- DMで発行
        "origin_id": "xxxxxxxx",
        "weight": 0.33
      },
      {
        "id": 2345678901, <- DMで発行
        "origin_id": "xxxxxxxx",
        "weight": 0.33
      },
      {
        "id": 3456789012, <- DMで発行
        "origin_id": "xxxxxxxx",
        "weight": 0.33
      }
    ],
    "creative": {
      "id": 1234567890,
      "click_url": "http://wowma.jp/item/xxxxxxxx",
      "content": {
        "advertiser": "(店舗名)",
        "title": "(テキスト/訴求文言)",
        "description": null,
        "cta": null
      }
    },
    "segments": [
      {
        "id": 1234567890,
        "segment_id": 1,
        "attr_id": 1
      },
      {
        "id": 1234567890,
        "segment_id": 2,
        "attr_id": 7
      }
    ]
  }
}
```

#### Sample Response(Invalid Input)

```json
{
  "errors": {
    "start_at": ["Start at can't be blank"]
  }
}
```

#### curlの例

```shell
curl -H "Authorization: token DM-ACCESS-TOKEN" -X POST "https://dm.tpocdm.com/order-api/v1/orders" -H  "accept: */*" -H  "Content-Type: multipart/form-data" -F "order={
  "origin_id": "test",
  "name": "test_order",
  "description": "test_description",
  "start_at": "2020-01-01T09:00:00+0900",
  "end_at": "2020-01-31T09:00:00+0900",
  "state": "INACTIVE",
  "locations": [
    {
      "origin_id": "origin_id1",
      "weight": 1
    },
    {
      "origin_id": "origin_id2",
      "weight": 2
    }
  ],
  "creative": {
    "click_url": "http://example.com",
    "content": {
      "advertiser": "organization",
      "title": "test_title",
      "description": "test_description",
      "cta": "test_cta"
    }
  },
  "segments": [
    {
      "segment_id": 1,
      "attr_id": 1
    }
  ]
}" -F "image=@test.png;type=image/png"
```