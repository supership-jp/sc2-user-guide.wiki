# SC2 Display Manager API 仕様

このドキュメントは SC2 Display Manager API 仕様案です.  
SC2 Display Manager API は、以下の機能を持っています.

- 入稿 API(Order API)
- 配信 API(Delivery API)
- セグメント API(Segment API)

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


## 入稿 API(Ad Serving API)

画像やテキスト、配信期間などの設定を行う API です.

### ステータスコードの扱い

200系は正常、400,500系はエラーとして扱ってください。

レスポンスステータスの仕様は、RFCに準拠しており、サービス固有のステータスコードはございません。

[参考](https://developer.mozilla.org/ja/docs/Web/HTTP/Status)

### セグメント API

セグメントは、ターゲティング時に使用するユーザー群となるオブジェクトです.

[こちら](https://github.com/supership-jp/sc2-user-guide/wiki/SC2-DM-SegmentAPI)の仕様をご参照ください.

* [セグメントの仕様](https://github.com/supership-jp/sc2-user-guide/wiki/SC2-DM-SegmentAPI#%E3%82%BF%E3%83%BC%E3%82%B2%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0%E9%85%8D%E4%BF%A1%E7%94%A8%E3%81%AE%E3%82%BB%E3%82%B0%E3%83%A1%E3%83%B3%E3%83%88%E5%AE%9A%E7%BE%A9)
* [一覧取得API](https://github.com/supership-jp/sc2-user-guide/wiki/SC2-DM-SegmentAPI#%E4%B8%80%E8%A6%A7)

### オーダー API

オーダーは、配信の基点となるオブジェクトです.

#### オーダー(新規登録)

Method: `POST`
Path: `https://dm.tpocdm.com/order-api/v1/orders`
Request Body Schema:
`multipart/form-data`形式で下記のパラメータが必要です.

| Path                                | Required | Type                  | Length | Description                                                                                             |
| ----------------------------------- | -------- | --------------------- | ------ | ------------------------------------------------------------------------------------------------------- |
| order                               | Yes      | application/json      |        | オーダーオブジェクト                                                                                    |
| \$.origin_id                        | -        | String                | 255    | wowma広告プロモID                                                                                      |
| \$.name                             | -        | String                | 255    | 任意の名称                                                                                              |
| \$.description                      | -        | String                | 255    | 任意の説明文                                                                                            |
| \$.start_at                         | Yes      | Date String(ISO 8601) | 255    | 配信開始日                                                                                              |
| \$.end_at                           | -        | Date String(ISO 8601) | 255    | 配信終了日                                                                                              |
| \$.state                            | -        | Enum String           | 255    | ステータス. ACTIVE/INACTIVE から指定.INACTIVE の場合、このオーダーは配信されない.デフォルト値は ACTIVE. |
| \$.locations                        | -        | Array                 | -      | ロケーションオブジェクトリスト. 配信対象とする枠の情報のリスト.                                         |
| \$.locations[N]                     | -        | Object                | -      | ロケーションオブジェクト.配信対象とする枠の情報.                                        |
| \$.locations[N].origin_id                  | -        | String               | 255    | wowma広告の表示用ID.配信対象の枠を示す.                                                |
| \$.locations[N].weight              | -        | Integer               | 10     | 配信対象の枠における本オーダーの配信ウェイト.                                                           |
| \$.creative                     | Yes      | Object                | -      | クリエイティブオブジェクト. 配信する素材.                                               |
| \$.creative.click_url           | Yes      | String               | 4096   | 遷移先 URL.                                                                                             |
| \$.creative.content             | Yes      | Object                | -      | 配信する素材の情報.                                                                                     |
| \$.creative.content.advertiser  | -        | String                | 255    | 広告主名                                                                                                |
| \$.creative.content.title       | -        | String                | 255    | タイトル                                                                                                |
| \$.creative.content.description | -        | String                | 4096   | 説明文                                                                                                  |
| \$.creative.content.cta         | -        | String                | 255    | CTA ボタンテキスト                                                                                      |
| \$.segments                         | -        | Array                 | -      | セグメントオブジェクトリスト. ターゲティング対象とするセグメントの情報のリスト.                         |
| \$.segments[N]                      | -        | Object                | -      | セグメントオブジェクト.ターゲティング対象とするセグメントの情報.                                        |
| \$.segments[N].segment_id           | -        | Integer               | 255    | 配信対象のセグメント ID.                                                                                |
| \$.segments[N].attr_id              | -        | Integer               | 10     | 配信対象の属性 ID .                                                                                     |
| image                               | Yes      | image/(jpg\|jpeg\|png\|gif) | 100MB  | 画像                                                                                                    |

Sample:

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
  "start_at": "2020-01-01T09:00:00.000+0900",
  "end_at": "2020-01-31T09:00:00.000+0900",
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

#### オーダー(取得)

Method: `GET`
Path: `https://dm.tpocdm.com/order-api/v1/orders/{ID}`

Response:

| Response Code | Response Body   |
| ------------- | --------------- |
| 200           | OK              |
| 404           | Order Not Found |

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
        "id": 1234567890,
        "origin_id": "xxxxxxxx",
        "weight": 0.33
      },
      {
        "id": 2345678901,
        "origin_id": "xxxxxxxx",
        "weight": 0.33
      },
      {
        "id": 3456789012,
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
        "cta": null,
        "image": {
          "url": "https://image.tpocdm.com/image/xxxxxx.jpg"
        }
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

#### curlの例
```shell
curl -H "Authorization: token DM-ACCESS-TOKEN" https://dm.tpocdm.com/order-api/v1/orders/{ID}
```

#### オーダー(編集)

Method: `PUT`
Path: `https://dm.tpocdm.com/order-api/v1/orders/{ID}`
Request Body Schema:
`multipart/form-data`形式で下記のパラメータが必要です.更新するカラムのみに値をセットします. 更新しないカラムには何もセットしないでください.

| Path                                | Required | Type                         | Length | Description                                                                                             |
| ----------------------------------- | -------- | ---------------------------- | ------ | ------------------------------------------------------------------------------------------------------- |
| order                               | Yes      | application/json             |        | オーダーオブジェクト                                                                                    |
| \$.origin_id                        | -        | String                       | 255    | wowma広告プロモID                                                                                     |
| \$.name                             | -        | String                       | 255    | 任意の名称                                                                                              |
| \$.description                      | -        | String                       | 255    | 任意の説明文                                                                                            |
| \$.start_at                         | -        | Date String(ISO 8601)        | 255    | 配信開始日                                                                                              |
| \$.end_at                           | -        | Date String(ISO 8601)        | 255    | 配信終了日                                                                                              |
| \$.state                            | -        | Enum String                  | 255    | ステータス. ACTIVE/INACTIVE から指定.INACTIVE の場合、このオーダーは配信されない.デフォルト値は ACTIVE. |
| \$.locations                        | -        | Array                        | -      | ロケーションオブジェクトリスト. 配信対象とする枠の情報のリスト.                                         |
| \$.locations[N]                     | -        | Object                       | -      | ロケーションオブジェクト.配信対象とする枠の情報.                                        |
| \$.locations[N].id         | -        | Integer                      | 255    | 配信対象の枠と本オーダーを紐付ける情報の ID.登録時に返却される.                                                        |
| \$.locations[N].origin_id                  | -        | String                      | 255    | wowma広告の表示用ID.配信対象の枠を示す.                                       |
| \$.locations[N].weight              | -        | Integer                      | 10     | 配信対象の枠における本オーダーの配信ウェイト.                                                           |
| \$.creative                     | -        | Object                       | -      | クリエイティブオブジェクト. 配信する素材.                                               |
| \$.creative.id                  | -        | Integer                      | 4096   | クリエイティブオブジェクトと本オーダーを紐付ける ID. オーダー登録時に返却されるものを利用する.          |
| \$.creative.click_url           | -        | String                      | 4096   | 遷移先 URL.                                                                                             |
| \$.creative.content             | -        | Object                       | -      | 配信する素材の情報.                                                                                     |
| \$.creative.content.advertiser  | -        | String                       | 255    | 広告主名                                                                                                |
| \$.creative.content.title       | -        | String                       | 255    | タイトル                                                                                                |
| \$.creative.content.description | -        | String                       | 4096   | 説明文                                                                                                  |
| \$.creative.content.cta         | -        | String                       | 255    | CTA ボタンテキスト                                                                                      |
| \$.segments                         | -        | Array                        | -      | セグメントオブジェクトリスト. ターゲティング対象とするセグメントの情報のリスト.                         |
| \$.segments[N]                      | -        | Object                       | -      | セグメントオブジェクト.ターゲティング対象とするセグメントの情報.                                        |
| \$.segments[N].id           | -        | Integer                      | 255    | SC2-DMで払い出した ID.                                                                                |
| \$.segments[N].segment_id           | -        | Integer                      | 255    | 配信対象のセグメント ID.                                                                                |
| \$.segments[N].attr_id              | -        | Integer                      | 10     | 配信対象の属性 ID .                                                                                     |
| image                               | -        | Binary image/(jpg\|jpeg\|png\|gif) | 100MB  | 画像                                                                                                    |

Sample Requests:

配信を停止する場合

```
order={
  "state": "INACTIVE"
}
```

画像を差し替える場合

```json
image=@xxx.png
```

配信終了日を変更し、クリエイティブのタイトルを変更する場合

```
order={
  "start_at": "2020-02-01T12:00:00+0900",
  "creative": {
    "id": 2345,
    "content": {
      "title": "変更後のタイトル"
    }
  }
}
```

Response:

| Response Code | Response Body   |
| ------------- | --------------- |
| 201           | Created         |
| 404           | Order Not Found |
| 422           | Invalid Input   |

#### Sample Response(OK)

```json
{
  "order": {
    "id": 1234567890,
    "origin_id": "1234567890",
    "name": "ディスプレイ広告_サイトトップバナー枠",
    "description": null,
    "start_at": "2020-02-01T03:00:00.000Z",
    "end_at": "2020-02-31T00:00:00.000Z",
    "state": "ACTIVE",
    "locations": [
      {
        "id": 1234567890,
        "origin_id": "xxxxxxxx",
        "weight": 0.33
      },
      {
        "id": 2345678901,
        "origin_id": "xxxxxxxx",
        "weight": 0.33
      },
      {
        "id": 3456789012,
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
        "cta": null,
        "image": {
          "url": "https://image.tpocdm.com/image/xxxxxx.jpg"
        }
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
