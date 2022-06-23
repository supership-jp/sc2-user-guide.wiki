# 目次

1. [実装マニュアル - 店舗向け Display Manager配信（テスト環境）](https://github.com/supership-jp/sc2-user-guide/wiki/%E5%AE%9F%E8%A3%85%E3%83%9E%E3%83%8B%E3%83%A5%E3%82%A2%E3%83%AB-%E5%BA%97%E8%88%97%E5%90%91%E3%81%91-Display-Manager%E9%85%8D%E4%BF%A1%EF%BC%88%E3%83%86%E3%82%B9%E3%83%88%E7%92%B0%E5%A2%83%EF%BC%89#%E5%AE%9F%E8%A3%85%E3%83%9E%E3%83%8B%E3%83%A5%E3%82%A2%E3%83%AB---%E5%BA%97%E8%88%97%E5%90%91%E3%81%91-display-manager%E9%85%8D%E4%BF%A1%E3%83%86%E3%82%B9%E3%83%88%E7%92%B0%E5%A2%83)
1. [本番環境用設定](https://github.com/supership-jp/sc2-user-guide/wiki/%E5%AE%9F%E8%A3%85%E3%83%9E%E3%83%8B%E3%83%A5%E3%82%A2%E3%83%AB-%E5%BA%97%E8%88%97%E5%90%91%E3%81%91-Display-Manager%E9%85%8D%E4%BF%A1%EF%BC%88%E3%83%86%E3%82%B9%E3%83%88%E7%92%B0%E5%A2%83%EF%BC%89#%E6%9C%AC%E7%95%AA%E7%92%B0%E5%A2%83%E7%94%A8%E8%A8%AD%E5%AE%9A)
1. [テスト環境用設定](https://github.com/supership-jp/sc2-user-guide/wiki/%E5%AE%9F%E8%A3%85%E3%83%9E%E3%83%8B%E3%83%A5%E3%82%A2%E3%83%AB-%E5%BA%97%E8%88%97%E5%90%91%E3%81%91-Display-Manager%E9%85%8D%E4%BF%A1%EF%BC%88%E3%83%86%E3%82%B9%E3%83%88%E7%92%B0%E5%A2%83%EF%BC%89#%E3%83%86%E3%82%B9%E3%83%88%E7%92%B0%E5%A2%83%E7%94%A8%E8%A8%AD%E5%AE%9A)
1. [SC2 Display Manager(店舗向け) の利用方法](https://github.com/supership-jp/sc2-user-guide/wiki/%E5%AE%9F%E8%A3%85%E3%83%9E%E3%83%8B%E3%83%A5%E3%82%A2%E3%83%AB-%E5%BA%97%E8%88%97%E5%90%91%E3%81%91-Display-Manager%E9%85%8D%E4%BF%A1%EF%BC%88%E3%83%86%E3%82%B9%E3%83%88%E7%92%B0%E5%A2%83%EF%BC%89#sc2-display-manager%E5%BA%97%E8%88%97%E5%90%91%E3%81%91-%E3%81%AE%E5%88%A9%E7%94%A8%E6%96%B9%E6%B3%95)
1. [基本的な流れ](https://github.com/supership-jp/sc2-user-guide/wiki/%E5%AE%9F%E8%A3%85%E3%83%9E%E3%83%8B%E3%83%A5%E3%82%A2%E3%83%AB-%E5%BA%97%E8%88%97%E5%90%91%E3%81%91-Display-Manager%E9%85%8D%E4%BF%A1%EF%BC%88%E3%83%86%E3%82%B9%E3%83%88%E7%92%B0%E5%A2%83%EF%BC%89#%E5%9F%BA%E6%9C%AC%E7%9A%84%E3%81%AA%E6%B5%81%E3%82%8C)
1. [コンテンツの表示（バナー型の説明)](https://github.com/supership-jp/sc2-user-guide/wiki/%E5%AE%9F%E8%A3%85%E3%83%9E%E3%83%8B%E3%83%A5%E3%82%A2%E3%83%AB-%E5%BA%97%E8%88%97%E5%90%91%E3%81%91-Display-Manager%E9%85%8D%E4%BF%A1%EF%BC%88%E3%83%86%E3%82%B9%E3%83%88%E7%92%B0%E5%A2%83%EF%BC%89#%E3%82%B3%E3%83%B3%E3%83%86%E3%83%B3%E3%83%84%E3%81%AE%E8%A1%A8%E7%A4%BA%E3%83%90%E3%83%8A%E3%83%BC%E5%9E%8B%E3%81%AE%E8%AA%AC%E6%98%8E)
1. [各種計測およびクリック時の処理について](https://github.com/supership-jp/sc2-user-guide/wiki/%E5%AE%9F%E8%A3%85%E3%83%9E%E3%83%8B%E3%83%A5%E3%82%A2%E3%83%AB-%E5%BA%97%E8%88%97%E5%90%91%E3%81%91-Display-Manager%E9%85%8D%E4%BF%A1%EF%BC%88%E3%83%86%E3%82%B9%E3%83%88%E7%92%B0%E5%A2%83%EF%BC%89#%E5%90%84%E7%A8%AE%E8%A8%88%E6%B8%AC%E3%81%8A%E3%82%88%E3%81%B3%E3%82%AF%E3%83%AA%E3%83%83%E3%82%AF%E6%99%82%E3%81%AE%E5%87%A6%E7%90%86%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)
1. [インプレッションの計測](https://github.com/supership-jp/sc2-user-guide/wiki/%E5%AE%9F%E8%A3%85%E3%83%9E%E3%83%8B%E3%83%A5%E3%82%A2%E3%83%AB-%E5%BA%97%E8%88%97%E5%90%91%E3%81%91-Display-Manager%E9%85%8D%E4%BF%A1%EF%BC%88%E3%83%86%E3%82%B9%E3%83%88%E7%92%B0%E5%A2%83%EF%BC%89#%E3%82%A4%E3%83%B3%E3%83%97%E3%83%AC%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E8%A8%88%E6%B8%AC)
1. [クリックの計測](https://github.com/supership-jp/sc2-user-guide/wiki/%E5%AE%9F%E8%A3%85%E3%83%9E%E3%83%8B%E3%83%A5%E3%82%A2%E3%83%AB-%E5%BA%97%E8%88%97%E5%90%91%E3%81%91-Display-Manager%E9%85%8D%E4%BF%A1%EF%BC%88%E3%83%86%E3%82%B9%E3%83%88%E7%92%B0%E5%A2%83%EF%BC%89#%E3%82%AF%E3%83%AA%E3%83%83%E3%82%AF%E3%81%AE%E8%A8%88%E6%B8%AC)
1. [ビューアブルインプレッションの計測](https://github.com/supership-jp/sc2-user-guide/wiki/%E5%AE%9F%E8%A3%85%E3%83%9E%E3%83%8B%E3%83%A5%E3%82%A2%E3%83%AB-%E5%BA%97%E8%88%97%E5%90%91%E3%81%91-Display-Manager%E9%85%8D%E4%BF%A1%EF%BC%88%E3%83%86%E3%82%B9%E3%83%88%E7%92%B0%E5%A2%83%EF%BC%89#%E3%83%93%E3%83%A5%E3%83%BC%E3%82%A2%E3%83%96%E3%83%AB%E3%82%A4%E3%83%B3%E3%83%97%E3%83%AC%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E8%A8%88%E6%B8%AC)

# 実装マニュアル - 店舗向け Display Manager配信（テスト環境）
こちらでは、SC2 API Connect 経由でSC2 Display Manager API (店舗向け) を呼び出す場合の実装について説明します。

## 本番環境用設定

本番環境用にプリセットされている設定内容は下記の通りです。

2021/11/24時点

| 項目 | 値                            |
| ---- | ----------------------------- |
| URL  | https://api.tpocdm.com/ad-api/|
| di   | 別途用意                      |
| org  |testOrg                         |

## テスト環境用設定

テスト環境用にプリセットされている設定内容は下記の通りです。

2021/11/24時点

| 項目 | 値                            |
| ---- | ----------------------------- |
| URL  | https://api.tpocdm.de/ad-api/|
| di   | 別途用意                      |
| org  |testOrg                         |

## SC2 Display Manager(店舗向け) の利用方法
### 基本的な流れ
SC2 Display Manager API(店舗向け)で利用する共通のパラメータは下記のとおりです。
最小限のパラメータで API を呼び出すと、ダッシュボードで設定された内容に沿ったレスポンスが返却されます。<br>
`※広告枠を特定するために使う、display_idは管理画面(配信ユニット)で設定できます。`

| パラメータ名 | 必須 | 概要　|
| ---- |---- |----------------------------- |
|di|Yes|本システムが発行する表示枠ごとの ID|
|pl|Yes|プラットフォーム識別子を数字で指定(ios_app=1/android_app=2/pc_web=3/sp_web=4)|
|org|Yes|testOrg|
|ad_type|Yes|広告タイプ（固定値: ad_type=banner）|
|mid|Yes|ユーザー識別子(ex: mid=0123456789)|
|sc2dm.include_category_id|-|配信対象のカテゴリーID(ex: 1,2,5,7,10)|
|sc2dm.exclude_category_id|-|配信除外のカテゴリーID(ex: 1,2,5,7,10)|
|sc2dm.boost_category_id|-|配信優先対象のカテゴリーID(ex: 1,2,5,7,10)|
|ref:|-|付与したいパラメーターを指定(ex: ref:aaaa=1)|

※sc2dm.include_category_id、sc2dm.exclude_category_idはどちらかのみしか指定できません

※ref:のパラメーターの記載を7/27に追加

※カテゴリーリクエストには`sc2dm.`プレフィックスを付与すること(参考: https://docs.tpocdm.de/adserver/index.html)

また、店舗バナーを管理画面上で設定する際には、下記の値の設定が必須となります。<br>
こちらは、SC2 API Connect の配信ユニット設定でのみ設定すべきパラメータとなります。

| 設定項目名   |  入力値                                      |
| -------------- |  ----------------------------------------- |
| service |  default

リクエスト例:
```
curl -i "https://api.tpocdm.de/ad-api/?di=di08-4&pl=2&org=testOrg&pl=1&ad_type=banner&mid=0123456789&sc2dm.include_category_id=1,2,5&dm.boost_category_id=2&ref:aaaa=1"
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
         "backend": "Dmserver",
         "backend_id": "sc2-adm-stg",
         "raw": null,
         "banner": {
            "id": "272913191",
            "main_image_link": "https://www.test.com/images/a.jpg",
            "size": {
               "width": 320,
               "height": 100
            }
         },
         "tracking": {
            "imp": {
               "url": "https://ev.tpocdm.de/ev..",
               "type": 1,
               "seq": 0
            },
            "click": {
               "rd": "https://ev.tpocdm.de/ev?id=buig4obc...?aaaa=1",
               "cl": [
                  {
                     "url": "https://ev.tpocdm.de/ev?id=buig4obc...?aaaa=1",
                     "type": 3,
                     "seq": 1
                  }
               ],
               "link": "http://localhost:9998/click/display/ads/"
            },
            "viewables": [
               {
                  "url": "https://ev.tpocdm.de/ev?ev=view&id=bui",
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

## コンテンツの表示（バナー型の説明)
bannerオブジェクトの項目は下記の通り対応しています。
下記の対応表を参考に、表示に利用する項目を適宜置き換えて実装ください。
| プロパティ | 概要|
| ---- |------|
|$.list[N].banner|バナーオブジェクト|
|$.id|広告ID|
|$.main_image_link|バナー画像のURL|
|$.size|サイズオブジェクト|
|$.size.width|画像の幅|
|$.size.height|画像の高さ|

### 各種計測およびクリック時の処理について

レスポンスには、`tracking`オブジェクトが含まれます。

`tracking`オブジェクト:

```json
{
  "tracking": {
    "imp": {
      "url": "https://ev.tpocdm.de/v1/ev/?ev=imp&id=bqv4hdha9qci2ebul6b0&di=di08-4&org=testOrg&tpoid=mnopqrs:req_3:DS-E:1.4:DU-C_item3:DU-C_item_version3::DU-C:8.5:11873554",
      "type": 1,
      "seq": 0
    },
    "click": {
      "rd": "https://ev.tpocdm.de/ev/?id=bqv4hdha9qci2ebul6b0&di=di08-4&org=testOrg&ev=rd&rd=https://e.s4p.jp/e?p=c3NfZXZfAQAxulLxSlU8WM1Mb126qej-wgJ9j6Wc3GZAn8BQuq4zNjwEtEnxXeYdprwPkThwwzXDNC7YYlSIB8edW_MpXmdMTq_lxnkRxtwznNUxAiova_oIhniw_4Gc1SFcPP-xDkWRE8-J5QRJnHu5OPtwmMuvdXgt9_l9jjH5-iCESz_-sysN512tDGaq37FNcf-6Oubxq76sP1-1PhDlAsymywvPqfPHwiDOton0fB4ZLeOBk085OmJmSOmW29Dbt7AWxuK-vidKkJ9YTOh-K9Dal3Q3iZGaIpDJxZ6ocko0G4Z2rA-2YB0EZsbkoaZ9Zz8dmBvUkrqRELP45Ot-3LequQMTvsCqPh_a2aj2ChQZYHyd79BLsPI_mCoRDmIchXqPJ39hHayAWUQKXw",
      "cl": [
        {
          "url": "https://ev.tpocdm.de/ev/?id=bqv4hdha9qci2ebul6b0&di=di08-4&org=testOrg&ev=cl",
          "type": 3,
          "seq": 0
        }
      ],
      "link": "https://example.com/item/1"
    },
    "viewables": [
      {
        "url": "https://ev.tpocdm.de/ev/?ev=view&id=bqv4hdha9qci2ebul6b0&di=di08-4&org=testOrg&tpoid=mnopqrs:req_3:DS-E:1.4:DU-C_item3:DU-C_item_version3::DU-C:8.5:11873554",
        "type": 2,
        "seq": 0
      }
    ],
    "events": null
  }
}
```

`tracking`オブジェクトの項目は下記の通り対応しています。対応表を参考に、計測に利用する項目を適宜置き換えて実装ください。
（今後、他 API も統合する場合は対応表が更新されます。）

| カラム名(tracking) | カラム名(raw) | 説明                                   |
| ------------------ | ------------- | -------------------------------------- |
| click.link         | hits[].url    | プレーンな遷移先 URL                   |
| click.rd           | hits[].rd_url | リダイレクト URL                       |
| click.cl           | hits[].ev_url | クリック計測ビーコン URL. 主にアプリ用 |
| imp.url            | -             | インプレッション計測 URL               |
| viewable.url       | -             | ビューアブルインプレッション計測 URL   |

#### インプレッションの計測

インプレッション（= コンテンツの描画）の計測については、`tracking.imp.url` の URL に対して GET リクエストを実行してください。その際、Cookie の送信を有効にしてください（XML HTTP Request の場合: xhr.withCredentials = true）。

```sh
curl "https://ev.tpocdm.de/ev/?ev=imp&id=bqv4hdha9qci2ebul6b0&di=di08-4&org=testOrg&tpoid=mnopqrs:req_3:DS-E:1.4:DU-C_item3:DU-C_item_version3::DU-C:8.5:11873554"
```

#### クリックの計測

クリックの計測については、`tracking.click.rd` の URL に対して 遷移するように実装してください。

```html
<a
  href="https://ev.tpocdm.de/ev/?id=bqv4hdha9qci2ebul6b0&di=di08-4&org=testOrg&ev=rd&rd=https://e.s4p.jp/e?p=c3NfZXZfAQAxulLxSlU8WM1Mb126qej-wgJ9j6Wc3GZAn8BQuq4zNjwEtEnxXeYdprwPkThwwzXDNC7YYlSIB8edW_MpXmdMTq_lxnkRxtwznNUxAiova_oIhniw_4Gc1SFcPP-xDkWRE8-J5QRJnHu5OPtwmMuvdXgt9_l9jjH5-iCESz_-sysN512tDGaq37FNcf-6Oubxq76sP1-1PhDlAsymywvPqfPHwiDOton0fB4ZLeOBk085OmJmSOmW29Dbt7AWxuK-vidKkJ9YTOh-K9Dal3Q3iZGaIpDJxZ6ocko0G4Z2rA-2YB0EZsbkoaZ9Zz8dmBvUkrqRELP45Ot-3LequQMTvsCqPh_a2aj2ChQZYHyd79BLsPI_mCoRDmIchXqPJ39hHayAWUQKXw"
  >商品ページへ</a
>
```

リダイレクトが許可されないアプリ内での実装などにおいては、`tracking.click.cl.[].url`の URL に対して GET リクエストを実行してください。この URL は配列として複数返却される可能性がありますので、すべての URL に対して GET リクエストを実行してください。その際、Cookie の送信を有効にしてください（XML HTTP Request の場合: xhr.withCredentials = true）。

```sh
curl "https://ev.tpocdm.de/ev/?id=bqv4hdha9qci2ebul6b0&di=di08-4&org=testOrg&ev=cl"
```

#### ビューアブルインプレッションの計測

ビューアブルインプレッション（= コンテンツの 50%以上が 1 秒以上画面に表示されている状態）の計測については、`tracking.viewable.url` の URL に対して GET リクエストを実行してください。その際、Cookie の送信を有効にしてください（XML HTTP Request の場合: xhr.withCredentials = true）。

```sh
curl "https://ev.tpocdm.de/ev/?ev=imp&id=bqv4hdha9qci2ebul6b0&di=di08-4&org=testOrg&tpoid=mnopqrs:req_3:DS-E:1.4:DU-C_item3:DU-C_item_version3::DU-C:8.5:11873554"
```

WEB サイトにおけるビューアブルインプレッションの検知については、専用の Javascript SDK をご利用頂けます。

Javascript SDK のドキュメントはこちら →[[SOViewability]]

例として、HTMLElement(id=target)の viewablity を検知する場合、下記のように実装します。

```html
<div id="target">viewability check 300x250</div>
<script type="text/javascript">
  var soViewabilityParams = soViewabilityParams || [];
  soViewabilityParams.push({
    el: document.getElementById("adarea"), // viweable判定対象のElement optional
    inviewUrl:
      "https://ev.tpocdm.de/ev/?ev=imp&id=bqv4hdha9qci2ebul6b0&di=di08-4&org=testOrg&tpoid=mnopqrs:req_3:DS-E:1.4:DU-C_item3:DU-C_item_version3::DU-C:8.5:11873554",
  });
</script>
<script src="https://i.socdm.com/sdk/js/soviewability.min.js" />
```


### ステータスコード
status code | status | 結果 | 説明
-- | -- | -- | --
200 | success | 正常 | 距離順クーポンのリストがレスポンスされる
204 | no ad | 正常 | No Ad (広告レスポンスが0件)
400 | error | 異常 | Bad request
408 | error | 異常 | Request Timeout
500 | error | 異常 | Internal Server Error
503 | error | 異常 | Server Unavailable

　