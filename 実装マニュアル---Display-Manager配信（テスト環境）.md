# 実装マニュアル - Display Manager配信（テスト環境）
SC2 Display Manager APIの最新の仕様および、詳細については [SC2 Display Manager API](https://docs.tpocdm.de/dmserver/index.html) をご確認ください。
こちらでは、SC2 API Connect 経由で SC2 Display Manager API を呼び出す場合の実装について説明します。
また、SC2 API Connect 経由で SC2 Display Manager API を呼び出す場合の仕様に関しては、[配信APIリファレンス](https://d33kh29z048fix.cloudfront.net/ad/index.html)をご確認ください。


## テスト環境用設定

テスト環境用にプリセットされている設定内容は下記の通りです。

2020/11/24時点

| 項目 | 値                            |
| ---- | ----------------------------- |
| URL  | https://api.tpocdm.de/ad-api/v1/|
| di   | 別途用意                      |
| org  | testOrg                       |

## SC2 Display Manager の利用方法
### 基本的な流れ
SC2 Display Manager APIで利用する共通のパラメータは下記のとおりです。
最小限のパラメータで API を呼び出すと、ダッシュボードで設定された内容に沿ったレスポンスが返却されます。<br>
`※広告枠を特定するために使う、display_idは管理画面(配信ユニット)で設定できます。`

| パラメータ名 | 必須 | 概要　|
| ---- |---- |----------------------------- |
|di|Yes|本システムが発行する表示枠ごとの ID|
|pl|Yes|プラットフォーム識別子を数字で指定(ios_app=1/android_app=2/pc_web=3/sp_web=4)|
|org|Yes|本システムが発行する 利用契約ごとの ID|
|ad_type|Yes|広告タイプ（固定値: ad_type=banner）|
|mid|Yes|ユーザー識別子(ex: mid=b8hpcg8hv3amvi9dol0g)|
|width|Yes|画像の幅(ex: width=320)|
|height|Yes|画像の高さ(ex:height=100|

リクエスト例:
```
curl -i "https://api.tpocdm.de/ad-api/?di=di08-4&pl=2&org=testOrg&pl=1&ad_type=banner&mid=0123456789&width=320&height=100"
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
         "backend_id": "dm-stg",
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
      "rd": "https://ev.tpocdm.de/v1/ev/?id=bqv4hdha9qci2ebul6b0&di=di08-4&org=testOrg&ev=rd&rd=https://e.s4p.jp/e?p=c3NfZXZfAQAxulLxSlU8WM1Mb126qej-wgJ9j6Wc3GZAn8BQuq4zNjwEtEnxXeYdprwPkThwwzXDNC7YYlSIB8edW_MpXmdMTq_lxnkRxtwznNUxAiova_oIhniw_4Gc1SFcPP-xDkWRE8-J5QRJnHu5OPtwmMuvdXgt9_l9jjH5-iCESz_-sysN512tDGaq37FNcf-6Oubxq76sP1-1PhDlAsymywvPqfPHwiDOton0fB4ZLeOBk085OmJmSOmW29Dbt7AWxuK-vidKkJ9YTOh-K9Dal3Q3iZGaIpDJxZ6ocko0G4Z2rA-2YB0EZsbkoaZ9Zz8dmBvUkrqRELP45Ot-3LequQMTvsCqPh_a2aj2ChQZYHyd79BLsPI_mCoRDmIchXqPJ39hHayAWUQKXw",
      "cl": [
        {
          "url": "https://ev.tpocdm.de/v1/ev/?id=bqv4hdha9qci2ebul6b0&di=di08-4&org=testOrg&ev=cl",
          "type": 3,
          "seq": 0
        }
      ],
      "link": "https://example.com/item/1"
    },
    "viewables": [
      {
        "url": "https://ev.tpocdm.de/v1/ev/?ev=view&id=bqv4hdha9qci2ebul6b0&di=di08-4&org=testOrg&tpoid=mnopqrs:req_3:DS-E:1.4:DU-C_item3:DU-C_item_version3::DU-C:8.5:11873554",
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
curl "https://ev.tpocdm.de/v1/ev/?ev=imp&id=bqv4hdha9qci2ebul6b0&di=di08-4&org=testOrg&tpoid=mnopqrs:req_3:DS-E:1.4:DU-C_item3:DU-C_item_version3::DU-C:8.5:11873554"
```

#### クリックの計測

クリックの計測については、`tracking.click.rd` の URL に対して 遷移するように実装してください。

```html
<a
  href="https://ev.tpocdm.de/v1/ev/?id=bqv4hdha9qci2ebul6b0&di=di08-4&org=testOrg&ev=rd&rd=https://e.s4p.jp/e?p=c3NfZXZfAQAxulLxSlU8WM1Mb126qej-wgJ9j6Wc3GZAn8BQuq4zNjwEtEnxXeYdprwPkThwwzXDNC7YYlSIB8edW_MpXmdMTq_lxnkRxtwznNUxAiova_oIhniw_4Gc1SFcPP-xDkWRE8-J5QRJnHu5OPtwmMuvdXgt9_l9jjH5-iCESz_-sysN512tDGaq37FNcf-6Oubxq76sP1-1PhDlAsymywvPqfPHwiDOton0fB4ZLeOBk085OmJmSOmW29Dbt7AWxuK-vidKkJ9YTOh-K9Dal3Q3iZGaIpDJxZ6ocko0G4Z2rA-2YB0EZsbkoaZ9Zz8dmBvUkrqRELP45Ot-3LequQMTvsCqPh_a2aj2ChQZYHyd79BLsPI_mCoRDmIchXqPJ39hHayAWUQKXw"
  >商品ページへ</a
>
```

リダイレクトが許可されないアプリ内での実装などにおいては、`tracking.click.cl.[].url`の URL に対して GET リクエストを実行してください。この URL は配列として複数返却される可能性がありますので、すべての URL に対して GET リクエストを実行してください。その際、Cookie の送信を有効にしてください（XML HTTP Request の場合: xhr.withCredentials = true）。

```sh
curl "https://ev.tpocdm.de/v1/ev/?id=bqv4hdha9qci2ebul6b0&di=di08-4&org=testOrg&ev=cl"
```

#### ビューアブルインプレッションの計測

ビューアブルインプレッション（= コンテンツの 50%以上が 1 秒以上画面に表示されている状態）の計測については、`tracking.viewable.url` の URL に対して GET リクエストを実行してください。その際、Cookie の送信を有効にしてください（XML HTTP Request の場合: xhr.withCredentials = true）。

```sh
curl "https://ev.tpocdm.de/v1/ev/?ev=imp&id=bqv4hdha9qci2ebul6b0&di=di08-4&org=testOrg&tpoid=mnopqrs:req_3:DS-E:1.4:DU-C_item3:DU-C_item_version3::DU-C:8.5:11873554"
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
      "https://ev.tpocdm.de/v1/ev/?ev=imp&id=bqv4hdha9qci2ebul6b0&di=di08-4&org=testOrg&tpoid=mnopqrs:req_3:DS-E:1.4:DU-C_item3:DU-C_item_version3::DU-C:8.5:11873554",
  });
</script>
<script src="https://i.socdm.com/sdk/js/soviewability.min.js" />
```
