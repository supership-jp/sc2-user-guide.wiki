# 実装マニュアル CV/経由流通(テスト環境)
evserverで計測するCV/経由流通向けの機能改修について記載する。

現時点ではSC2-ADM (SC2-DM 店舗バナー対応) でのみ計測可能

## ドメイン

検証環境Domain: `ev.tpocdm.de`

本番環境Domain: `ev.tpocdm.com`

プロトコルは`https`

## リクエストパラメータ
2021/11/22時点

### 基礎仕様
Method: `POST`

Path: `/v1/cv?`

Request Body Schema:
`application/json`

### パラメータ
| 項目 | 値                            |
| ---- | ----------------------------- |
| URL  | https://ev.tpocdm.de/v1/cv? |
| cv_type  | bought |
| org  | 2 |
| service  | default |

### Bodyパラメータ
| 項目 | 説明 | 型 | 必須 | 備考 |
|----|----|----|----|----|
| backend | バックエンド識別子 | string | ○ | `sc2adm` 固定 |
| mid | ユーザーID (メディアで発行されたユーザ識別子) | string | ○ | ex. `2210871` |
| advertiser_id |  CV対象の広告主ID | string | ○ | ex. `2198456` |
| items | 商品情報の配列 | array | - | - |
| items.id | CV対象の商品ID | string | - | ex. `14071976` |
| items.price | 商品の単価 | int | ○ | - |
| items.quantity | 商品の個数 | int | ○ | - |

### Request Sample
```
POST https://ev.tpocdm.de/v1/cv?cv_type=bought&org=1&service=default
```

```json
{
  "backend": "sc2adm",
  "mid": "2210871",
  "advertiser_id": "2198456",
  "items": [
    {
      "id": "12345",
      "price": 120,
      "quantity": 3
    },
    {
      "id": "54321",
      "price": 100,
      "quantity": 2
    }
  ]
}
```

### Response

| Response Code | Status |
| ------------- | ------------- |
| 200           | OK       |
| 400           | Bad Request |
| 401           | Unauthorized |
| 404           | Not Found |
| 500           | Internal Server Error |

一般的なHTTPステータスコードに準拠します。([参考](https://developer.mozilla.org/ja/docs/Web/HTTP/Status))