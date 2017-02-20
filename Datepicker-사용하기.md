                                                   Version 2.0

## Datepicker

### 1. CSS / Script 로드
* Script - [jQuery](https://github.com/jquery/jquery) 1.8.3 이상
* Script - [tui-code-snippet](https://github.com/nhnent/tui.code-snippet) 1.2.1 이상

```html
<html>
<head>
    ....
    <link href="tui-component-datepicker.css" rel="stylesheet">
</head>
<body>
    ....
    <script type="text/javascript" src="jquery.min.js"></script>
    <script type="text/javascript" src="code-snippet.js"></script>
    <script type="text/javascript" src="tui-component-datepicker.min.js"></script>
    ....
</body>
</html>
```

### 2. Datepicker가 그려질 Wrapper 엘리먼트

```html
<div id="datepicker-wrapper"></div>
```

### 3. Datepicker 생성

```js
var datepicker = new tui.component.Datepicker('#datepicker-wrapper', {
   //... 데이트피커 옵션
});
```

### 4. 좀 더 알아보기
* [API & Examples](https://nhnent.github.io/tui.component.date-picker/latest)
* [Wiki - Options](https://github.com/nhnent/tui.component.date-picker/wiki/Options)