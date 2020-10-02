# SOViewability

- viewabile 判定用の汎用 js SDK

## I/F

- 全項目が optional です。
- el が指定されていない場合は soviewability.js の直前の element が拾われます。
- url は最初の一回のみ叩かれます。
- callback は都度呼び出しされます。
- soViewabilityParams は js の呼び出しよりも先に定義されている必要があります。

```javascript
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
## ブラウザ標準の IntersectionObserver で計測するケース

- 下記対応ブラウザを参照
  - https://caniuse.com/#search=intersectionObserver
- 対応 Browser
  - Android
    - FireFox,Chrome
  - iOS
    - Safari,FireFox
  - Mac
    - Chrome,FireFox,Safari
  - Windows
    - Chrome,FireFox,Edge

## measured とならないケース(ブラウザ標準の IntersectionObserver で計測するケースを満たしていない場合)

- Internet Explorer の 6 から 8
- Android の 4 未満
- iOS の 8 未満
- Element が取得できない
- 下記 3 つの条件を同時に満たす - window.top に貼られていない - Friendly iFrame ではない - SafeFrame ではない
- iFrame の中にあり、その iFrame が縦横いずれかにおいて 10px 以上の Scroll をしている
- Element の offsetParent のネストの深さが 200 以上のとき
- Element を指定しない、かつ、本 js から対象 Element の間の要素数が 100 に達したとき - 例：対象 Element の間に改行が 100 あるとき

## 正常に計測されないことが想定されるケース

- 広告表示領域に transform がかけられている場合
- 広告の上に他の表示領域を被せている場合
