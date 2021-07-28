# 実装マニュアル - 【店舗向けバナー広告】審査結果連携API
店舗向けバナー広告において、WowAD審査システム(KCCS提供)とバナー広告の審査結果を連携するAPIについて記載します

## リクエストパラメータ
Method: `POST`

Path: `https://dm.tpocdm.com/order-api/v1/orders`

Request Body Schema:
`multipart/form-data`

形式で下記のパラメータが必要です.

| Path                                | Required | Type                  | Length | Description                                                                                             |
| ----------------------------------- | -------- | --------------------- | ------ | ------------------------------------------------------------------------------------------------------- |
| order                               | Yes      | application/json      |        | オーダーオブジェクト                                                                                    |
| \$.origin_id                        | -        | String                | 255    | wowma広告プロモID                                                                                      |
| \$.name                             | -        | String                | 255    | 任意の名称                                                                                              |
| \$.description                      | -        | String                | 255    | 任意の説明文                                                                                            |