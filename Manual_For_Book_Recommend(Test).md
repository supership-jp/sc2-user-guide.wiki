# デジコン書籍レコメンド実装マニュアル（テスト環境）

ここでは、SC2 API Connect 経由で SC2 Recommend API を呼び出す場合の実装について説明します。

SC2 API Connect API の最新の仕様および詳細については [SC2 API Connect API リファレンス](https://d33kh29z048fix.cloudfront.net/ad/index.html) をご確認ください。SC2 Recommend API の最新の仕様および詳細については [SC2 Recommend API リファレンス](https://d33kh29z048fix.cloudfront.net/rec/index.html) をご確認ください。

## テスト環境用設定

テスト環境用にプリセットされている設定内容は下記の通りです。

| 項目 | 値                            |
| ---- | ----------------------------- |
| URL  | https://api.tpocdm.de/ad-api/ |
| di   | 下に記載                      |
| org  | dcsongtest                    |

## 基本的な流れ

カテゴリ指定やソート順などの各種条件設定は、SC2 API Connect のダッシュボード上で設定するか、API 呼び出し時に指定することができます。
ダッシュボード上では、様々な設定をオンラインで変更でき、それぞれの設定はフロントの実装から隠蔽されます。
配信 ID（表示枠ごとの ID）についてはそれぞれ下記の設定がプリセット済みです。特に理由がなければ`xxxx(未定)`をご利用ください。

| 値         | 設定内容 | 説明 |
| ---------- | -------- | ---- |
| xxxx(未定) | 汎用     | -    |

### コンテンツ取得方法

必須パラメータは下記 4 点です。
最小限のパラメータで API を呼び出すと、ダッシュボードで設定された内容に沿ったレスポンスが返却されます。

| パラメータ名   | 必須 | 備考                                                                          |
| -------------- | ---- | ----------------------------------------------------------------------------- |
| di             | Yes  | 本システムが発行する表示枠ごとの ID                                           |
| pl             | Yes  | プラットフォーム識別子を数字で指定(ios_app=1/android_app=2/pc_web=3/sp_web=4) |
| org            | Yes  | 本システムが発行する 利用契約ごとの ID                                        |
| ad_type        | Yes  | コンテンツタイプ. 固定値で product と指定                                     |
| c_category_id  | -    | カテゴリ ID. 複数の場合はカンマ区切りで指定. 全角文字は URL エスケープが必要  |
| c_tag_id       | -    | タグ ID. 複数の場合はカンマ区切りで指定. 全角文字は URL エスケープが必要      |
| c_size         | -    | 取得件数                                                                      |
| sc2r.sort      | -    | ソート順. asc/desc/random から指定                                            |
| sc2r.data_type | Yes  | 使用するデータ種別. 新着順:new/人気順:fav から指定                            |

リクエスト:

```sh
curl "https://api.tpocdm.de/ad-api/?di=xxxx&pl=2&org=bookpasstest&ad_type=product"
```

レスポンス:

```json
{
  "id": "bqv4ccpa9qci2ebul680",
  "status": "success",
  "ad_type": 0,
  "num": 3,
  "list": [
    {
      "backend": "SC2-R",
      "product": {
        "id": "LT000136428001136779",
        "product_id": "LT000136428001136779",
        "title": "月刊コミックバンチ　2020年11月号 [雑誌]",
        "description": "「しょうちのすけ」「情報」「鍵が開かない」を含む、『推定少女』 の人気曲をピックアップ♪",
        "main_image_link": "https://img.bookpass.auone.jp/11d/97b/LT000136428001136779_l.jpg",
        "category_id": "季節,ムード・気分",
        "shop_id": "冬,季節のイベント"
      },
      "tracking": {
        "imp": {
          "url": "https://ev.tpocdm.de/v1/ev/?ev=imp&id=bqv4ccpa9qci2ebul680&di=di08-4&org=testOrg&tpoid=mnopqrs:req_3:DS-E:1.4:DU-C_item3:DU-C_item_version3::DU-C:8.5:10178464",
          "type": 1,
          "seq": 0
        },
        "click": {
          "rd": "https://ev.tpocdm.de/v1/ev/?id=bqv4ccpa9qci2ebul680&di=di08-4&org=testOrg&ev=rd&rd=https://stg-bookpass-recommend-beacon.team-rec.jp/beacon.gif?log=click&tracking_id=test&click_item_id=BT000011718400100101&click_master_id=pack&frame_id=1003&design_id=904&user_group_id=1&item_group_id=1004&redirecturl=https%3A%2F%2Fstg.bookpass.auone.jp%2Fpack%2Fdetail%3Fiid%3DBT000011718400100101%26did%3Dlbs_pack_sameauthor",
          "cl": [
            {
              "url": "https://ev.tpocdm.de/v1/ev/?id=bqv4ccpa9qci2ebul680&di=di08-4&org=testOrg&ev=cl",
              "type": 3,
              "seq": 0
            }
          ],
          "link": "https://example.com/item/1"
        },
        "viewables": [
          {
            "url": "https://ev.tpocdm.de/v1/ev/?ev=view&id=bqv4ccpa9qci2ebul680&di=di08-4&org=testOrg&tpoid=mnopqrs:req_3:DS-E:1.4:DU-C_item3:DU-C_item_version3::DU-C:8.5:10178464",
            "type": 2,
            "seq": 0
          }
        ],
        "events": null
      }
    }
  ]
}
```
