以下の2種類ある

* express-jquery
* jquery

# express-jquery

1. インストール
```
npm install --save express-jquery
```
2. app.js
```js
var jquery = require('express-jquery');
app.use(jquery('/jquery'));
```
3. html
```html
<script src="/jquery"></script>
```

# jquery

1. インストール
```
npm install --save jquery
```

2. `node_modules`のjquery以下にあるjsファイルをpublicにコピー
3. html
```html
<script src="/xxx/jquery.min.js"></script>
```
app.jsのrequireは不要