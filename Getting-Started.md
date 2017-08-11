### 1. Load dependency files
* Script - [jQuery](https://github.com/jquery/jquery) 1.11.0 or later
* Script - [tui-code-snippet](https://github.com/nhnent/tui.code-snippet) 1.2.5 or later

```html
<html>
    <head>
        ....
        <link href="tui-date-picker.css" rel="stylesheet">
    </head>
    <body>
        ....
        <script type="text/javascript" src="jquery.min.js"></script>
        <script type="text/javascript" src="tui-code-snippet.min.js"></script>
        <script type="text/javascript" src="tui-date-picker.min.js"></script>
        ....
    </body>
</html>
```

### 2. Write a wrapper element to create datepicker

```html
<div id="datepicker-wrapper"></div>
```

### 3. Create instance

```js
var instance = new tui.DatePicker('#datepicker-wrapper', {
   // options
});
```

### 4. References
* [API & Examples](https://nhnent.github.io/tui.date-picker/latest)
* [Wiki - Options](https://github.com/nhnent/tui.date-picker/wiki/Options)