# 実装マニュアル - Display Manager配信（テスト環境）

こちらでは、SC2 API Connect 経由で SC2 Display Manager API を呼び出す場合の実装について説明します。
また、SC2 API Connect 経由で SC2 Display Manager API を呼び出す場合の仕様に関しては、[配信APIリファレンス](https://d33kh29z048fix.cloudfront.net/ad/index.html)をご確認ください。

また、SC2 API Connect 経由で SC2 Display Manager API を呼び出す場合の仕様に関しては、下記ページをご確認ください。
https://d33kh29z048fix.cloudfront.net/ad/index.html

## テスト環境用設定

テスト環境用にプリセットされている設定内容は下記の通りです。

.2020/11/24時点

| 項目 | 値                            |
| ---- | ----------------------------- |
| URL  | https://api.tpocdm.de/ad-api/v1/|
| di   | 別途用意                      |
| org  | testOrg                       |

## SC2 Display Manager の利用方法
### 基本的な流れ
SC2 Display Manager APIで利用する共通のパラメータは下記のとおりです。
最小限のパラメータで API を呼び出すと、ダッシュボードで設定された内容に沿ったレスポンスが返却されます。

| パラメータ名 | 必須 | 概要　|
| ---- |---- |----------------------------- |
|di|Yes|本システムが発行する表示枠ごとの ID|
|pl|Yes|プラットフォーム識別子を数字で指定(ios_app=1/android_app=2/pc_web=3/sp_web=4)|
|org|Yes|本システムが発行する 利用契約ごとの ID|
|ad_type||Yes||広告タイプ（固定値: ad_type=product）|
|mid|Yes|ユーザー識別子(ex: mid=b8hpcg8hv3amvi9dol0g)|
|ad_num|-|取得したい商品件数 +最大20件|


###SC2 Display Managerのパラメータ
SC2 API Connect の配信ユニット設定および APIへのリクエストパラメータに設定することにより、
ロケーションの指定ができます。
| パラメータ名 | 必須 | 概要|
| ---- |---- |------|
|sc2dm.loc_id|-|ロケーション識別子|



リクエスト例:
```
curl -i "https://api.tpocdm.de/ad-api/?di=di08-4&pl=2&org=testOrg&ad_type=bannert&mid=0123456789"
```

レスポンス例:
```json
{
   "id": "buig4obc1osnrbnqcndg",
   "status": "success",
   "ad_type": 2,
   "num": 1,
   "list": [
      {
         "backend": "DisplayManger",
         "backend_id": "dm-stg",
         "banner": {
            "id": "272913191",
            "main_image_link": "https://www.test.com/images/a.jpg",
            "size": {
               "width": 100,
               "height": 150
            }
         },
         "tracking": {
            "imp": {
               "url": "https://ev.tpocdm.de/v1/ev..",
               "type": 1,
               "seq": 0
            },
            "click": {
               "rd": "https://ev.tpocdm.de/v1/ev?id=buig4obc..",
               "cl": [
                  {
                     "url": "https://ev.tpocdm.de/v1/ev?id=buig4obc1osnrbnq",
                     "type": 3,
                     "seq": 0
                  }
               ],
               "link": "http://localhost:9998/click/display/ads/"
            },
            "viewables": [
               {
                  "url": "https://ev.tpocdm.de/v1/ev?ev=view&id=bui",
                  "type": 2,
                  "seq": 0
               }
            ],
            "events": []
         }
      }
   ]
}
```

レスポンスはバナー型（adtype=banner）となります。

.バナー型の説明
| プロパティ | 必須 | 概要|
| ---- |---- |------|
|$.list[N].banner|YES|バナーオブジェクト|
|$.id|YES|広告ID|
|$.main_image_link|YES|バナー画像のURL|
|$.size|YES|サイズオブジェクト|
|$.size.width|YES|画像の幅|
|$.size.height|YES|画像の高さ|
