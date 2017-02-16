# *Deprecated*

                                                          Version 1.2.0

## DatePicker 적용 방법

* Dependencies : [`jquery 1.8.3`](http://jquery.com/)이상, [`code-snippet 1.0.2`](https://github.com/nhnent/fe.code-snippet/) 이상, [`calendar 1.1.0`](https://github.com/nhnent/fe.component-calendar) 이상이 요구됩니다.
* 캘린더가 먼저 생성되어 있어야 합니다.
  * [캘린더 컴포넌트 적용 방법](https://github.com/nhnent/fe.component-calendar/wiki/%EB%8B%AC%EB%A0%A5-%EC%BB%B4%ED%8F%AC%EB%84%8C%ED%8A%B8-%EC%A0%81%EC%9A%A9%EB%B0%A9%EB%B2%95)
* 데이트피커에 관한 자세한 사항은 [API 문서](https://github.nhnent.com/pages/fe/component-date-picker/latest/)를 참고하시길 바랍니다.

-----
<br>
1. javascript 로드하기
```javascript
    <script type="text/javascript" src="lib/jquery/js/jquery.js"></script>
    <script type="text/javascript" src="lib/code-snippet/js/code-snippet.js"></script>
    <script type="text/javascript" src="lib/calendar/js/calendar.min.js"></script>
    <script type="text/javascript" src="js/datepicker.min.js"></script>
```
<br>
2. 캘린더 생성하기
```javascript
    var cal = new tui.component.Calendar({
        element: '#layer'
    });
```
<br>
3. 데이트 피커 생성하기
```javascript
    var picker = new tui.component.DatePicker({
            element: '#datePick',
            dateForm: 'yyyy년 mm월 dd일 - ',
            date: {year: 2015, month: 11, date: 17},
            selectableRanges: [
                [{year: 2015, month: 11, date: 17}, {year: 2016, month: 2, date: 15}],
                [{year: 2016, month: 4, date: 3}, {year: 2016, month:5, date: 1}],
                [{year: 2016, month: 3, date: 5}, {year: 2016, month:3, date: 17}],
                [{year: 2016, month: 2, date: 24}, {year: 2016, month:2, date: 26}]
            ],
            showAlways: true
            timePicker: new tui.component.TimePicker({
                //..options
            })
        }, cal);
```
<br>