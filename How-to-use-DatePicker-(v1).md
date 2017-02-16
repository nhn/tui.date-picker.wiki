# *Deprecated*

                                                          Version 1.2.0

## Getting started

* Dependencies
  * More than<br>
    - [`jquery 1.8.3`](http://jquery.com/)<br>
    - [`code-snippet 1.0.4`](https://github.com/nhnent/fe.code-snippet/)<br>
    - [`calendar 1.1.0`](https://github.com/nhnent/fe.component-calendar)

* You should create the Calendar instance first.<br>
  - [How to use Calendar](https://github.com/nhnent/fe.component-calendar/wiki/%EB%8B%AC%EB%A0%A5-%EC%BB%B4%ED%8F%AC%EB%84%8C%ED%8A%B8-%EC%A0%81%EC%9A%A9%EB%B0%A9%EB%B2%95)

* Read more<br>
  - [API-documentation](https://github.nhnent.com/pages/fe/component-date-picker/latest/)

-----
<br>
1. Load javascript files.
```javascript
    <script type="text/javascript" src="lib/jquery/js/jquery.js"></script>
    <script type="text/javascript" src="lib/code-snippet/js/code-snippet.js"></script>
    <script type="text/javascript" src="lib/calendar/js/calendar.min.js"></script>
    <script type="text/javascript" src="js/datepicker.min.js"></script>
```
<br>
2. Create Calendar instance.
```javascript
    var cal = new tui.component.Calendar({
        element: '#layer'
    });
```
<br>
3. Create DatePicker instance.
```javascript
    var picker = new tui.component.DatePicker({
            element: '#datePick',
            dateForm: 'yyyy, mm, dd - ', // ex) "2015, 01, 12 - 00:00"
            date: {year: 2015, month: 11, date: 17},
            selectableRanges: [
                [{year: 2015, month: 11, date: 17}, {year: 2016, month: 2, date: 15}],
                [{year: 2016, month: 4, date: 3}, {year: 2016, month:5, date: 1}],
                [{year: 2016, month: 3, date: 5}, {year: 2016, month:3, date: 17}],
                [{year: 2016, month: 2, date: 24}, {year: 2016, month:2, date: 26}]
            ],
            showAlways: false,
            useTouchEvent: true,
            timePicker: new tui.component.TimePicker({
                //..TimePicker options
            })
        }, cal);
```
<br>