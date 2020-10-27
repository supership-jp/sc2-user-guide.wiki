# SC2 Display Manager API 仕様(Draft)

このドキュメントは SC2 Display Manager API 仕様案です。
SC2 Display Manager API は、3 つの API と 2 つのファイル I/F で構成されています。

- 入稿 API(Order API)
- 配信 API(Delivery API)
- セグメントファイル I/F(Segment File Interfaces)

## 入稿 API(Ad Serving API)

画像やテキスト、配信期間などの設定を行う API です.

### セグメント API

セグメントは、ターゲティング時に使用するユーザー群となるオブジェクトです.

#### セグメント(一覧)

Method: `GET`
Path: `https://dm.tpocdm.com/order-api/segments`

Response:

| Response Code | Response Body |
| ------------- | ------------- |
| 200           | OK            |

#### Sample Response(OK)

```json
{
  "segments": [
    {
      "id": 1234567890,
      "name": "gender",
      "description": "性別",
      "attrs": [
        {
          "id": 2345678901,
          "name": "Male",
          "description": "男性",
          "value": "M"
        },
        {
          "id": 3456789012,
          "name": "Female",
          "description": "女性",
          "value": "F"
        }
      ]
    }
  ]
}
```

### オーダー API

オーダーは、配信の基点となるオブジェクトです.

#### オーダー(新規登録)

Method: `POST`
Path: `https://dm.tpocdm.com/order-api/orders`
Request Body Schema:
`multipart/form-data`形式で下記のパラメータが必要です.

| Path                                | Required | Type                  | Length | Description                                                                                             |
| ----------------------------------- | -------- | --------------------- | ------ | ------------------------------------------------------------------------------------------------------- |
| order                               | Yes      | application/json      |        | オーダーオブジェクト                                                                                    |
| \$.origin_id                        | -        | String                | 255    | 任意の ユニーク ID                                                                                      |
| \$.name                             | -        | String                | 255    | 任意の名称                                                                                              |
| \$.description                      | -        | String                | 255    | 任意の説明文                                                                                            |
| \$.start_at                         | Yes      | Date String(ISO 8601) | 255    | 配信開始日                                                                                              |
| \$.end_at                           | -        | Date String(ISO 8601) | 255    | 配信終了日                                                                                              |
| \$.state                            | -        | Enum String           | 255    | ステータス. ACTIVE/INACTIVE から指定.INACTIVE の場合、このオーダーは配信されない.デフォルト値は ACTIVE. |
| \$.locations                        | Yes      | Array                 | -      | ロケーションオブジェクトリスト. 配信対象とする枠の情報のリスト.                                         |
| \$.locations[N]                     | Yes      | Object                | -      | ロケーションオブジェクト.配信対象とする枠の情報.最低 1 つは必要.                                        |
| \$.locations[N].id                  | Yes      | Integer               | 255    | 配信対象の枠 ID.本システムで事前に発行したもの.                                                         |
| \$.locations[N].weight              | -        | Integer               | 10     | 配信対象の枠における本オーダーの配信ウェイト.                                                           |
| \$.creatives                        | Yes      | Array                 | -      | クリエイティブオブジェクトリスト. 配信する素材のリスト.                                                 |
| \$.creatives[N]                     | Yes      | Object                | -      | クリエイティブオブジェクト. 配信する素材.最低 1 つは必要.                                               |
| \$.creatives[N].click_url           | Yes      | Integer               | 4096   | 遷移先 URL.                                                                                             |
| \$.creatives[N].weight              | -        | Integer               | 10     | 本オーダーにおける当該クリエイティブの配信ウェイト.                                                     |
| \$.creatives[N].content             | Yes      | Object                | -      | 配信する素材の情報.                                                                                     |
| \$.creatives[N].content.advertiser  | -        | String                | 255    | 広告主名                                                                                                |
| \$.creatives[N].content.title       | -        | String                | 255    | タイトル                                                                                                |
| \$.creatives[N].content.description | -        | String                | 4096   | 説明文                                                                                                  |
| \$.creatives[N].content.cta         | -        | String                | 255    | CTA ボタンテキスト                                                                                      |
| \$.segments                         | -        | Array                 | -      | セグメントオブジェクトリスト. ターゲティング対象とするセグメントの情報のリスト.                         |
| \$.segments[N]                      | -        | Object                | -      | セグメントオブジェクト.ターゲティング対象とするセグメントの情報.                                        |
| \$.segments[N].segment_id           | -        | Integer               | 255    | 配信対象のセグメント ID.                                                                                |
| \$.segments[N].attr_id              | -        | Integer               | 10     | 配信対象の属性 ID .                                                                                     |
| image                               | Yes      | image/(jpg\|png\|gif) | 100MB  | 画像                                                                                                    |

Sample:

```json
order={
    "origin_id": "1234567890",
    "name": "ディスプレイ広告_サイトトップバナー枠",
    "description": null,
    "start_at": "2020-01-01 09:00:00+0900",
    "end_at": "2020-01-31 09:00:00+0900",
    "state": "ACTIVE",
    "locations": [
        {
            "id": "xxxxxxxx",
            "weight": 0.33
        },
        {
            "id": "xxxxxxxx",
            "weight": 0.33
        },
        {
            "id": "xxxxxxxx",
            "weight": 0.33
        }
    ],
    "creatives": [
        {
            "click_url": "http://wowma.jp/item/xxxxxxxx",
            "weight": 0.33,
            "content": {
                "advertiser": "(店舗名)",
                "title": "(テキスト/訴求文言)",
                "description": null,
                "cta": null
            }
        }
    ],
    "segments": [
        {
            "segment_id": "gender",
            "attr_id": "M"
        },
        {
            "segment_id": "age",
            "attr_id": "1"
        }
    ]
}
image=@banner.jpg
```

Response:

| Response Code | Response Body |
| ------------- | ------------- |
| 200           | OK            |
| 400           | Invalid Input |

#### Sample Response(OK)

```json
{
  "order": {
    "id": 1234567890,
    "origin_id": "1234567890",
    "name": "ディスプレイ広告_サイトトップバナー枠",
    "description": null,
    "start_at": "2020-01-01 09:00:00+0900",
    "end_at": "2020-01-31 09:00:00+0900",
    "state": "ACTIVE",
    "locations": [
      {
        "id": 1234567890,
        "location_id": "xxxxxxxx",
        "weight": 0.33
      },
      {
        "id": 2345678901,
        "location_id": "xxxxxxxx",
        "weight": 0.33
      },
      {
        "id": 3456789012,
        "location_id": "xxxxxxxx",
        "weight": 0.33
      }
    ],
    "creatives": [
      {
        "id": 1234567890,
        "click_url": "http://wowma.jp/item/xxxxxxxx",
        "weight": 0.33,
        "content": {
          "advertiser": "(店舗名)",
          "title": "(テキスト/訴求文言)",
          "description": null,
          "cta": null
        }
      }
    ],
    "segments": [
      {
        "id": 1234567890,
        "segment_id": "gender",
        "attr_id": "M"
      },
      {
        "id": 1234567890,
        "segment_id": "age",
        "attr_id": "1"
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

#### オーダー(取得)

Method: `GET`
Path: `https://dm.tpocdm.com/order-api/orders/{ID}`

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
    "start_at": "2020-01-01 09:00:00+0900",
    "end_at": "2020-01-31 09:00:00+0900",
    "state": "ACTIVE",
    "locations": [
      {
        "id": "xxxxxxxx",
        "weight": 0.33
      },
      {
        "id": "xxxxxxxx",
        "weight": 0.33
      },
      {
        "id": "xxxxxxxx",
        "weight": 0.33
      }
    ],
    "creatives": [
      {
        "click_url": "http://wowma.jp/item/xxxxxxxx",
        "weight": 0.33,
        "content": {
          "advertiser": "(店舗名)",
          "title": "(テキスト/訴求文言)",
          "description": null,
          "cta": null,
          "image": {
            "url": "https://image.tpocdm.com/image/xxxxxx.jpg"
          }
        }
      }
    ],
    "segments": [
      {
        "id": 1234567890,
        "segment_id": "gender",
        "attr_id": "M"
      },
      {
        "id": 1234567890,
        "segment_id": "age",
        "attr_id": "1"
      }
    ]
  }
}
```

#### オーダー(編集)

Method: `PUT`
Path: `https://dm.tpocdm.com/order-api/orders/{ID}`
Request Body Schema:
`multipart/form-data`形式で下記のパラメータが必要です.更新するカラムのみに値をセットします. 更新しないカラムには何もセットしないでください.

| Path                                | Required | Type                         | Length | Description                                                                                             |
| ----------------------------------- | -------- | ---------------------------- | ------ | ------------------------------------------------------------------------------------------------------- |
| order                               | Yes      | application/json             |        | オーダーオブジェクト                                                                                    |
| \$.origin_id                        | -        | String                       | 255    | 任意の ユニーク ID                                                                                      |
| \$.name                             | -        | String                       | 255    | 任意の名称                                                                                              |
| \$.description                      | -        | String                       | 255    | 任意の説明文                                                                                            |
| \$.start_at                         | -        | Date String(ISO 8601)        | 255    | 配信開始日                                                                                              |
| \$.end_at                           | -        | Date String(ISO 8601)        | 255    | 配信終了日                                                                                              |
| \$.state                            | -        | Enum String                  | 255    | ステータス. ACTIVE/INACTIVE から指定.INACTIVE の場合、このオーダーは配信されない.デフォルト値は ACTIVE. |
| \$.locations                        | -        | Array                        | -      | ロケーションオブジェクトリスト. 配信対象とする枠の情報のリスト.                                         |
| \$.locations[N]                     | -        | Object                       | -      | ロケーションオブジェクト.配信対象とする枠の情報.最低 1 つは必要.                                        |
| \$.locations[N].id                  | -        | Integer                      | 255    | 配信対象の枠と本オーダーを紐付ける情報の ID.登録時に返却される.                                         |
| \$.locations[N].location_id         | -        | Integer                      | 255    | 配信対象の枠 ID.本システムで事前に発行したもの.                                                         |
| \$.locations[N].weight              | -        | Integer                      | 10     | 配信対象の枠における本オーダーの配信ウェイト.                                                           |
| \$.creatives                        | -        | Array                        | -      | クリエイティブオブジェクトリスト. 配信する素材のリスト.                                                 |
| \$.creatives[N]                     | -        | Object                       | -      | クリエイティブオブジェクト. 配信する素材.最低 1 つは必要.                                               |
| \$.creatives[N].id                  | -        | Integer                      | 4096   | クリエイティブオブジェクトと本オーダーを紐付ける ID. オーダー登録時に返却されるものを利用する.          |
| \$.creatives[N].click_url           | -        | Integer                      | 4096   | 遷移先 URL.                                                                                             |
| \$.creatives[N].weight              | -        | Integer                      | 10     | 本オーダーにおける当該クリエイティブの配信ウェイト.                                                     |
| \$.creatives[N].content             | -        | Object                       | -      | 配信する素材の情報.                                                                                     |
| \$.creatives[N].content.advertiser  | -        | String                       | 255    | 広告主名                                                                                                |
| \$.creatives[N].content.title       | -        | String                       | 255    | タイトル                                                                                                |
| \$.creatives[N].content.description | -        | String                       | 4096   | 説明文                                                                                                  |
| \$.creatives[N].content.cta         | -        | String                       | 255    | CTA ボタンテキスト                                                                                      |
| \$.segments                         | -        | Array                        | -      | セグメントオブジェクトリスト. ターゲティング対象とするセグメントの情報のリスト.                         |
| \$.segments[N]                      | -        | Object                       | -      | セグメントオブジェクト.ターゲティング対象とするセグメントの情報.                                        |
| \$.segments[N].segment_id           | -        | Integer                      | 255    | 配信対象のセグメント ID.                                                                                |
| \$.segments[N].attr_id              | -        | Integer                      | 10     | 配信対象の属性 ID .                                                                                     |
| image                               | -        | Binary image/(jpg\|png\|gif) | 100MB  | 画像                                                                                                    |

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
  "start_at": "2020-02-01 12:00:00+0900",
  "creatives": [
    {
      "id": 2345,
      "content": {
        "title": "変更後のタイトル"
      }
    }
  ]
}
```

Response:

| Response Code | Response Body   |
| ------------- | --------------- |
| 200           | OK              |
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
    "start_at": "2020-01-01 09:00:00+0900",
    "end_at": "2020-01-31 09:00:00+0900",
    "state": "ACTIVE",
    "locations": [
      {
        "id": "xxxxxxxx",
        "weight": 0.33
      },
      {
        "id": "xxxxxxxx",
        "weight": 0.33
      },
      {
        "id": "xxxxxxxx",
        "weight": 0.33
      }
    ],
    "creatives": [
      {
        "click_url": "http://wowma.jp/item/xxxxxxxx",
        "weight": 0.33,
        "content": {
          "advertiser": "(店舗名)",
          "title": "(テキスト/訴求文言)",
          "description": null,
          "cta": null,
          "image": {
            "url": "https://image.tpocdm.com/image/xxxxxx.jpg"
          }
        }
      }
    ],
    "segments": [
      {
        "id": 1234567890,
        "segment_id": "gender",
        "attr_id": "M"
      },
      {
        "id": 1234567890,
        "segment_id": "age",
        "attr_id": "1"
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

## セグメントファイル I/F

ターゲティング配信に用いるユーザーセグメントデータは、所定の形式でファイルを配置頂くことで連携が可能です.
連携が必要なファイルは下記の 2 種類です.

- セグメントマスタ
- ユーザーリスト

### セグメントマスタ

セグメントマスタは、全てのセグメントを網羅したデータです.
例として性別および年代でのターゲティングを行う場合、セグメントマスタは下記のようになります.

| Path                    | Required | Type   | Length | Description            |
| ----------------------- | -------- | ------ | ------ | ---------------------- |
| \$.origin_id            | Yes      | String | 255    | 任意のユニーク ID      |
| \$.description          | -        | String | 255    | 任意の説明文           |
| \$.attrs                | Yes      | Array  | -      | 任意の属性リスト       |
| \$.attrs[N]             | Yes      | Object | -      | 任意の属性オブジェクト |
| \$.attrs[N].origin_id   | Yes      | String | 255    | 属性ごとにユニーク ID  |
| \$.attrs[N].description | -        | String | 255    | 属性ごとの説明文       |

```json
{
  "origin_id": "gender",
  "description": "性別",
  "attrs": [
    {
      "origin_id": "M",
      "description": "男性"
    },
    {
      "origin_id": "F",
      "description": "女性"
    }
  ]
}
{
  "origin_id": "age",
  "description": "年代",
  "attrs": [
    {
      "origin_id": "1",
      "description": "10代"
    },
    {
      "origin_id": "2",
      "description": "20代",
    },
    {
      "origin_id": "3",
      "description": "30代",
    }
  ]
}
```

実際には 1 行につき 1 つの json オブジェクトとなる必要があります.
ファイルの制約は下記のとおりです.

- \$.origin_id は全レコード（ファイル全体）につきユニークである必要があります.
- \$.attrs.origin_id は、1 レコード（行）ごとにユニークである必要があります.
- 全ての値は文字列型です. 例えば\$.attrs.origin_id に配列をセットするなどはできません.

### ユーザーリスト

ユーザーリストは、あるユーザー ID に対してセグメントを付与するための情報です.
例として 2 つのユーザー ID へ性別および年代を設定する場合、下記のようになります.

```json
{
  "id": "1111",
  "id_type": "mid",
  "attrs": [
    {
      "segment_id": "gender",
      "attr_id": "M"
    },
    {
      "segment_id": "age",
      "attr_id": "2"
    },
  ]
}
{
  "id": "2222",
  "id_type": "mid",
  "attrs": [
    {
      "segment_id": "gender",
      "attr_id": "F"
    },
    {
      "segment_id": "age",
      "attr_id": "1"
    },
  ]
}
```

実際には 1 行につき 1 つの json オブジェクトとなる必要があります.
このとき、設定内容は下記のとおりです.

- ユーザー ID: 1111 は 20 代男性
- ユーザー ID: 2222 は 10 代女性

`id_type` は下記から選択します. 基本的には `mid` を利用します.

- `mid`: 任意の ID（ハッシュ化した会員 ID 等）
- `idfa`: iOS の IDFA
- `anid`: Google Advertising ID
- `3pc`: 3rd party cookie を用いた任意の ID

ファイルの制約は下記のとおりです.

- \$.mid は全レコード（ファイル全体）につきユニークである必要があります.同一の mid が 2 つ存在する場合, より後のものが採用されます.
- \$.attrs.segment_id は 1 レコード（行）ごとにユニークである必要があります.同一の \$.attrs.segment_id が 2 つ存在する場合, より後のものが採用されます.

### ファイルの配置方法

ファイルの格納先は下記のとおりです.
json ファイルは gzip 圧縮してください.
アクセス情報は別途ご連絡します.

```
s3://[未定]/[アカウントごとに固有のID]/[日付]/[任意の文字列].json.gz
```

### 取り込み方法

S3 の PUT event を検知して、ファイルが配置された直後に取り込み処理が開始されます.
ファイルサイズにより、取り込み開始から 1-3 時間後に配信に適用される前提で設計されています.
