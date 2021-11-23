# 実装マニュアル CV/経由流通(テスト環境)
evserverで計測するCV/経由流通向けの機能改修について記載する。

現時点ではSC2-ADM (SC2-DM 店舗バナー対応) でのみ計測可能

## ドメイン

検証環境Domain: `ev.tpocdm.de`

本番環境Domain: `ev.tpocdm.com`

プロトコルは`https`

## 計測API仕様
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
POST https://ev.tpocdm.de/v1/cv?cv_type=bought&org=2&service=default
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

## ログフォーマット仕様
### コンバージョンログ
ファイル名: `cv.log`
| 項目 | 説明 | 型 | 必須 | 備考 |
|----|----|----|----|----|
| time | Unix Timestamp (秒) | int| ○ |  |
| id | リクエストID (SC2-APIで採番された一意なID) | string | ○ | |
| log_id | evserverで採番された一意なID | string | ○ | |
| ev | ログ種別 | string| ○ | `ev`固定 |
| org | 組織ID | string | ○ | auclは`org=2` |
| params | 未定義パラメータ格納変数 | map<string, string> | ○ | |
| params.backend | バックエンド識別子 | string | ○ | `sc2adm`固定 |
| params.service | サービス識別子 | string | ○ | ex. `default` |
| params.cv_type | コンバージョン種別 | string | ○ | `bought`固定 |
| params.mid | ユーザID (メディアで発行されたユーザ識別子) | string | ○ | ex. `2210871` |
| params.ua | ユーザエージェント (Request-Headerの値を設定) | string | ○ |  |
| params.advertiser_id | CV対象の広告主ID | string | ○ | ex. `2198456` |
| items |  商品情報の配列| array | ○ |  |
| items.id | CV対象の商品ID | string| - | ex. `14071976` |
| items.price |  商品の単価| int | - |  |
| items.quantity | 商品の個数 | int | - |  |

サンプルログ：
```
time	id	ev	org	items	params
1635748477	xxx	cv	2	[{"id": "12345", "price": 100, "quantity": 3}, {"id": "54321", "price": 120, "quantity": 1}]	{"ua":"curl/7.64.1", "mid":"mid", "service":"default", "cv_type":"bought", "advertiser_id":"39776242", "backend":"sc2adm"}
```

### 経由流通ログ
ファイル名: `distribution.log`
| 項目 | 説明 | 型 | 必須 | 備考 |
|----|----|----|----|----|
| time | Unix Timestamp (秒) | int| ○ |  |
| id | リクエストID (SC2-APIで採番された一意なID) | string | ○ | |
| log_id | evserverで採番された一意なID | string | ○ | |
| ev | ログ種別 | string| ○ | `ev`固定 |
| org | 組織ID | string | ○ | auclは`org=2` |
| params | 未定義パラメータ格納変数 | map<string, string> | ○ | |
| params.backend | バックエンド識別子 | string | ○ | `sc2adm`固定 |
| params.service | サービス識別子 | string | ○ | ex. `default` |
| params.cv_type | コンバージョン種別 | string | ○ | `bought`固定 |
| params.mid | ユーザID (メディアで発行されたユーザ識別子) | string | ○ | ex. `2210871` |
| params.ua | ユーザエージェント (Request-Headerの値を設定) | string | ○ |  |
| params.advertiser_id | CV対象の広告主ID | string | ○ | ex. `2198456` |
| items |  商品情報の配列| array | ○ |  |
| items.id | CV対象の商品ID | string| - | ex. `14071976` |
| items.price |  商品の単価| int | - |  |
| items.quantity | 商品の個数 | int | - |  |

サンプルログ：
```
time	id	ev	org	items	params
1635748477	xxx	distribution	2	[{"id": "12345", "price": 100, "quantity": 3}, {"id": "54321", "price": 120, "quantity": 1}]	{"ua":"curl/7.64.1", "mid":"mid", "service":"default", "cv_type":"bought", "advertiser_id":"39776242", "backend":"sc2adm"}
```

## 仕様概説
### 処理内容
1. ユーザが広告を閲覧する (ev: view)
1. ユーザが広告をクリックする (ev: cl or rd)
1. evserver上でクリックをDynamoDBに記録する
    1. click正当性判定で有効な場合のみ記録する (viewが保証される)
    1. clickの保持期間は7日間
1. ユーザがLPへ遷移する
1. ユーザが広告と同一店舗で商品を購入する
1. 購入時にevserverにリクエストを行う (ev: cv)
1. evserver上でコンバージョンの正当性判定を行う
    1. 判定条件
        1. 同一店舗でのclickが記録されていること
    1. 正当なコンバージョンの場合
        1. CV / 経由流通ログを記録する

![](https://user-images.githubusercontent.com/84363863/142968262-4927f765-3db3-4d76-b7c1-89bc9543024f.png)

### CV/経由流通の重複判定
- 目的：意図しない重複カウント (botやいたずらを含む) を排除する仕組み
- 課題：コンバージョンの正当性判定が通るURLが分かれば同じURLを何度でも叩けてしまう
    - コンバージョンの正当性判定はconversion_id (mid + advertiser_id) に紐づくclickがあるか否かで判定するため問題は起こりづらい。しかしclickのように一定期間内の同一パラメータでの重複を弾く仕組みが現状ないため、conversion_idが特定された場合、意図しないコンバージョン計測が行われてしまう可能性がある
- 対策：clickと同様に一定期間内の重複を防ぐ仕組みを導入する
    - 同一 conversion_id で一定期間内にきたCV/経由流通は重複とみなす
    - `一定時間=1分` と定義する (clickと同様の時間設定)