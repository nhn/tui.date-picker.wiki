                                                   Version 2.0

## Datepicker

### 1. CSS / Script 로드
* Script - jQuery 1.8.3 이상
* Script - tui-code-snippet 1.2.1 이상

```html
<html>
<head>
    ....
    <link href="tui-component-datepicker.css" rel="stylesheet">
</head>
<body>
    ....
    <script type="text/javascript" src="https://cdnjs.cloudflare.com/ajax/libs/jquery/1.8.3/jquery.min.js"></script>
    <script type="text/javascript" src="https://cdn.rawgit.com/nhnent/tui.code-snippet/1.2.1/code-snippet.js"></script>
    <script type="text/javascript" src="../dist/tui-component-datepicker.js"></script>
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
[API 페이지](https://nhnent.github.io/tui.component.date-picker/latest)에서 Datepicker의 API와 옵션, Examples를 참고한다.