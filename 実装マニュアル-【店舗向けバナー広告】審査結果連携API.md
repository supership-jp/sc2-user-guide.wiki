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

Path: `エンドポイントが決定次第記載`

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

Sample:

```json
examination_result={
    "shop_id":"100",
    "id":"1",
    "status":"2",
    "ng_description":"広告クリエイティブに紐づけられているカテゴリが不正です"
}
```

Response:

| Response Code | Response Body |
| ------------- | ------------- |
| 201           | Created       |
| 400           | Invalid Input |
| 404           | Not Found |

#### Sample Response(OK)

```json
}
    examination_result={
        "shop_id":"100",
        "id":"1",
        "status":"2",
        "ng_description":"広告クリエイティブに紐づけられているカテゴリが不正です"
    }
}
```

#### Sample Response(Invalid Input)

```json
{
  "errors": {
    "shop_id": ["shop_id can't be blank"]
  }
}
```


#### Sample Response(Not Found)

```json
{
  "errors": {
    "shop_id": ["shop_id can't found"]
  }
}
```

#### curlの例

```shell
curl -H "Authorization: token DM-ACCESS-TOKEN" -X POST "エンドポイントが決定次第記載" -H  "accept: */*" -H  "Content-Type: multipart/form-data" -F examination_result={
    "shop_id":"100",
    "id":"12345",
    "status":"1"
}"
```