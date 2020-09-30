# SOViewability
​
- viewabile判定用の汎用jsリポジトリ
​
## 環境
​
- 2017年6月現在の動画リワードjsと同様
	- https://github.com/ad-generation-development/adgplayer-js
- Qiita
	- http://qiita.com/darquro/items/32515c31ce56a9b92704
​
## I/F
​
- 全項目がoptionalです。(自動スタートの場合)
- elが指定されていない場合はsoviewability.jsの直前のelementが拾われます。
- urlは最初の一回のみ叩かれます。
- callbackは都度呼び出しされます。
- soViewabilityParamsはjsの呼び出しよりも先に定義されている必要があります。
​
``` html
<script type="text/javascript">
var soViewabilityParams = soViewabilityParams || [];
soViewabilityParams.push({
  el: document.getElementById('adarea'), // viweable判定対象のElement optional
  inviewUrl: 'http://hoge/inviewurl', // inview時に叩くurl（optional）
  outviewUrl: 'http://hoge/outviewurl', // outview時に叩くurl（optional）
  measuredUrl: 'http://hoge/measuredurl', // measured impression時に叩くurl（optional）
  excludeUrl: 'http://hoge/excludeurl', // measured impressionじゃないときに叩くurl（optional）
  inviewCallback: function() {}, // inview時のcallback（optional）
  outviewCallback: function() {}, // outview時のcallback（optional）
  measuredCallback: function() {}, // measured impression時のコールバック（optional）
  excludeCallback: function() {}, // measured impressionじゃないときのコールバック（optional）
});
</script>
<script src="/assets/soviewability.js"></script>
```
​
### 手動スタートモード
- isManualStart: true　を指定する必要があります。
- manualStartId に任意のIDを指定する必要があります。同一ページ内に複数枠ある場合は、それぞれ別々のIDを指定してください。
​
``` html
<script type="text/javascript">
var soViewabilityParams = soViewabilityParams || [];
soViewabilityParams.push({
  el: document.getElementById('adarea'), // viweable判定対象のElement optional
  inviewUrl: 'http://hoge/inviewurl', // inview時に叩くurl（optional）
  outviewUrl: 'http://hoge/outviewurl', // outview時に叩くurl（optional）
  measuredUrl: 'http://hoge/measuredurl', // measured impression時に叩くurl（optional）
  excludeUrl: 'http://hoge/excludeurl', // measured impressionじゃないときに叩くurl（optional）
  inviewCallback: function() {}, // inview時のcallback（optional）
  outviewCallback: function() {}, // outview時のcallback（optional）
  measuredCallback: function() {}, // measured impression時のコールバック（optional）
  excludeCallback: function() {}, // measured impressionじゃないときのコールバック（optional）
  isManualStart: true, // 手動起動モード指定 手動モードの時は必須 (optional)
  manualStartId: 'adarea1', // 枠ユニークID、手動スタートの識別IDとして使用の為必須 (optional)
});
</script>
<script src="/assets/soviewability.js"></script>
​
<!-- 任意のタイミングで下記を実行 -->
<script type="text/javascript">
  window.soViewability.{manualStartId}.start();
  // {manualStartId}には上記パラメータ設定時に指定したmanualStartIdを入力
</script>
​
```
​
## ブラウザ標準のIntersectionObserverで計測するケース
- 下記対応ブラウザを参照
  - https://caniuse.com/#search=intersectionObserver
- 対応Browser
  - Android
    - FireFox,Chrome
  - iOS
    - Safari,FireFox
  - Mac
    - Chrome,FireFox,Safari
  - Windows
    - Chrome,FireFox,Edge
​
​
## measuredとならないケース(ブラウザ標準のIntersectionObserverで計測するケースを満たしていない場合)
​
- Internet Explorerの6から8
- Androidの4未満
- iOSの8未満
- Elementが取得できない
- 下記3つの条件を同時に満たす
	- window.topに貼られていない
	- Friendly iFrameではない
	- SafeFrameではない
- iFrameの中にあり、そのiFrameが縦横いずれかにおいて10px以上のScrollをしている
- ElementのoffsetParentのネストの深さが200以上のとき
- Elementを指定しない、かつ、本jsから対象Elementの間の要素数が100に達したとき
	- 例：対象Elementの間に改行が100あるとき
​
​
​
## 正常に計測されないことが想定されるケース
​
- 広告表示領域にtransformがかけられている場合
- 広告の上に他の表示領域を被せている場合
​
## コマンド
​
```
# 依存モジュールインストール
$ npm install
​
# ビルド
$ npm run build
​
# サーバー起動
$ npm run start
​
# テスト実行
$ npm run test
```
​
## 端末で確認したいときの方法
​
- PCのipの確認
​
```
# ip確認
$ ifconfig
----- 省略 -----
inet 192.168.1.7 netmask 0xffffff00 broadcast 192.168.1.255
----- 省略 -----
```
​
- ./package.jsonを書き換える(scripts.startの内容に--host以降を加える)
​
```
"start": "NODE_MINIFY=1 webpack-dev-server --host 192.168.1.7",
```
​
- npm run startでWebサーバ起動
​
```
$ npm run start
----- 省略 -----
Project is running at http://192.168.1.7:8080/
----- 省略 -----
```
​
- http://192.168.1.7:8080/ で同一ネットワーク内から接続することができるようになります。