# 実装マニュアル - 【店舗向けバナー広告】審査結果連携API
店舗向けバナー広告において、WowAD審査システム(KCCS提供)とバナー広告の審査結果を連携するAPIについて記載します

## リクエストパラメータ
Method: `POST`

Path: `https://dm.tpocdm.com/order-api/v1/orders`

Request Body Schema:
`multipart/form-data`

形式で下記のパラメータが必要です.

| Params |                             |
| ---- | ----------------------------- |
| URL  | https://api.tpocdm.de/ad-api/v1/|
| di   | 別途用意                      |
| org  | wowma                         |