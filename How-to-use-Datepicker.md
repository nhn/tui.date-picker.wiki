                                                   Version 2.0

## Datepicker

### 1. Load css/scripts
* Script - [jQuery](https://github.com/jquery/jquery) 1.8.3 or later
* Script - [tui-code-snippet](https://github.com/nhnent/tui.code-snippet) 1.2.1 or later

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

### 2. Write a wrapper element to create datepicker

```html
<div id="datepicker-wrapper"></div>
```

### 3. Create datepicker

```js
var datepicker = new tui.component.Datepicker('#datepicker-wrapper', {
   //... Datepicker options
});
```

### 4. More..
* [API & Examples](https://nhnent.github.io/tui.component.date-picker/latest)
* [Wiki - Options](https://github.com/nhnent/tui.component.date-picker/wiki/Options)