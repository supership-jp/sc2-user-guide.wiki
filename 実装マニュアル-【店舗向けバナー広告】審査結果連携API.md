# 実装マニュアル - 【店舗向けバナー広告】審査結果連携API
店舗向けバナー広告において、WowAD審査システム(KCCS提供)とバナー広告の審査結果を連携するAPIについて記載します

## 認証

APIを利用するには認証が必要です。

### リクエスト方法

発行された認証トークンをAuthorizationヘッダに以下の形式で付与してください。

#### 開発環境トークン
```
Authorization:token $2b$10$4RPUtG4XiJizG3PzeIPF3.82BHs9561sUk53BQif.UPZVjBthnTEi        
```

#### 本番環境トークン
```
Authorization:token $2b$10$4MpNOS1g8n65.YuicEQjk.hKI8C6hqxDfBiIwMxyufhtP2jdUlgmW
```

curlの例
```shell
curl -L -X POST 'https://dm.tpocdm.de/order-api/v1/creative/examination' \
-H 'accept: application/json' \
-H 'Authorization: token $2b$10$4RPUtG4XiJizG3PzeIPF3.82BHs9561sUk53BQif.UPZVjBthnTEi' \
-H 'Content-Type: application/json' \
-d '{
  "id": 764,
  "shop_id": "2200719",
  "status": 1
}'
```

### トークンの仕様

* 有効期限は永続
* トークンの無効化可能
* 権限スコープは組織単位での操作
  * 発行した組織のデータに対する全ての操作が可能

### セキュリティについて

以下の方法で担保します。

* トークンを用いた認証
  * 万が一トークンが流出・悪用された場合は無効化と再発行で対応してください


### 認証トークン

運用を考慮してSS側で作成の上、お知らせします。

有効期限が永続で、リフレッシュも不要なため、基本的に一度発行したら変更する必要はありません。


### 認証トークンの無効化方法

運用を考慮してSS側で対応するので、無効化が必要な場合はご連絡ください。

有効期限が永続で、リフレッシュも不要なため、有事の際にご利用いただく想定です。

## ドメイン

検証環境Domain: `dm.tpocdm.de`

本番環境Domain: `dm.tpocdm.com`

プロトコルは`https`

## リクエストパラメータ
Method: `POST`

Path: `/order-api/v1/creative/examination`

Request Body Schema:
`application/json`

形式で下記のパラメータが必要です.

| Path                                | Required | Type                  | Length | Description                                                                                             |
| ----------------------------------- | -------- | --------------------- | ------ | ------------------------------------------------------------------------------------------------------- |
| shop_id                               | Yes      | String      | 20       | 店舗ID                                                                                    |
| id                        | Yes        | Integer                | 20    | クリエイティブID                                                                                      |
| status                             | Yes        | Enum Integer                | 1    | 1：審査OK　2:審査NG                                                                                              |
| ng_description                      | -        | String                | 8000    | 審査NGの場合、NG理由を返却。複数行ある場合は\nで改行。                                                                                      |

Sample:

```json
{
  "shop_id": "100",
  "id": 1,
  "status": 2,
  "ng_description": "広告クリエイティブに紐づけられているカテゴリが不正です。\n遷移先が不正です。"
}
```

Response:

| Response Code | Status |
| ------------- | ------------- |
| 201           | Created       |
| 400           | Bad Request |
| 401           | Unauthorized |
| 404           | Not Found |
| 500           | Internal Server Error |

一般的なHTTPステータスコードに準拠します。([参考](https://developer.mozilla.org/ja/docs/Web/HTTP/Status))

レスポンス

| Path                                | Required | Type                  | Length | Description                                                                                             |
| ----------------------------------- | -------- | --------------------- | ------ | ------------------------------------------------------------------------------------------------------- |
| shop_id                               | Yes      | String      | 20       | 店舗ID                                                                                    |
| id                        | Yes        | Integer                | 20    | クリエイティブID                                                                                      |
| status                             | Yes        | Enum Integer                | 1    | 1：審査OK　2:審査NG                                                                                              |
| ng_description                      | -        | String                | 8000    | 審査NGの場合、NG理由を返却。複数行ある場合は\nで改行。                                                                                      |

#### Sample Response(201 Created)

```json
{
  "id": 1,
  "shop_id": "100",
  "status": 2,
  "ng_description": "広告クリエイティブに紐づけられているカテゴリが不正です。\n遷移先が不正です。"
}
```

エラーレスポンス
| Path                                | Required | Type                  | Description                                                                                             |
| ----------------------------------- | -------- | --------------------- | ------------------------------------------------------------------------------------------------------- |
| statusCode                              | Yes      | Integer       | ステータスコード                                                                                    |
| error                        | Yes        | String                 | エラー名 |
| message                             | Yes        | String \| Array    | エラーメッセージ。バリデーションエラーの場合はArray。                                                                                              |
| message[n].target                             | No        | Object    | バリデーション対象のリクエストデータ                                                                                              |
| message[n].property                             | No        | String    | バリデーション対応のキー名                                                                                             |
| message[n].children                             | No        | Array    | ネストしたキーで発生したバリデーションエラー情報。今回は常に空。                                                                                            |
| message[n].constraints                             | No        | Object    | バリデーションエラー名とエラーメッセージ。                                                                                            |


#### Sample Response(Bad Request)

```json
{
  "statusCode": 400,
  "error": "Bad Request",
  "message": [
    {
      "target": {
        "shop_id": ""
      },
      "property": "shop_id",
      "children": [],
      "constraints": {
        "isNotEmpty": "shop_id must be empty"
      }
    }
  ]
}
```

#### Sample Response(Not Found)

```json
{
  "statusCode": 404,
  "error": "Not Found",
  "message": "creative not found"
}
```

#### curlの例

```shell
curl -H "Authorization: token DM-ACCESS-TOKEN" -X POST "https://sample.adm.tpocdm.de/order-api/v1/creative/examination" -H  "accept: */*" -H  "Content-Type: application/json" 
{
    "shop_id":"100",
    "id": 12345,
    "status": 1
}"
```