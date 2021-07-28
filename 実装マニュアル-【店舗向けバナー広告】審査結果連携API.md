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
| shop_id                               | Yes      | application/json      |        | 店舗ID                                                                                    |
| id                        | Yes        | String                | 255    | クリエイティブID                                                                                      |
| status                             | Yes        | String                | 255    | 1：審査OK　　2:審査NG                                                                                              |
| ng_description                      | -        | String                | 255    | 審査NGの場合、NG理由が返却                                                                                            |