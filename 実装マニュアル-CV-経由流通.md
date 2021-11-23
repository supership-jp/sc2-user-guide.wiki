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
| 項目 | 型 | 必須                            |
| ---- | ----　| ----------------------------- |
| backend | string | ○ |