# DatePicker 적용 방법

* Dependencies : [`jquery 1.8.3`](http://jquery.com/)이상, [`code-snippet 1.0.0`](https://github.com/nhnent/fe.code-snippet/) 이상, [`calendar 1.0.1`](https://github.com/nhnent/fe.component-calendar) 이상이 요구됩니다.
* 캘린더가 먼저 생성되어 있어야 합니다.
  * [캘린더 컴포넌트 적용 방법](https://github.com/nhnent/fe.component-calendar/wiki/%EB%8B%AC%EB%A0%A5-%EC%BB%B4%ED%8F%AC%EB%84%8C%ED%8A%B8-%EC%A0%81%EC%9A%A9%EB%B0%A9%EB%B2%95)
* 데이트피커에 관한 자세한 사항은 [API 문서](https://github.nhnent.com/pages/fe/component-date-picker/1.1.0/)를 참고하시길 바랍니다.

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
    /**
     * Calendar 생성
     * @type {ne.component.Calendar}
     * @see {https://github.nhnent.com/pages/fe/component-calendar/1.0.1/}
     */
    var cal = new ne.component.Calendar($('#layer'));
```
<br>
3. 데이트 피커 생성하기
```javascript
    /**
     * Date Picker 생성
     * 형식 - yyyy년 mm월 dd일
     * 표시 날짜(기본값) - 2015년 01월 01일
     * 인풋 엘리먼트 - '#datePick'
     * 시작 날짜 - 2012년 1월 17일
     * 타임피커 포함여부 - 포함
     */
    var picker = new ne.component.DatePicker({
            dateForm: 'yyyy년 mm월 dd일 - ',
            date: {
                year: 2015,
                month: 1,
                date: 1
            },
            element: document.getElementById('datePick'),
            startDate: {year:2012, month:1, date:17},
            withTimePicker: true
        },
        cal);
```
<br>
![image](https://github.nhnent.com/github-enterprise-assets/0000/0161/0000/0496/2bdd2aac-03ef-11e5-9a70-ace0f62a1b62.png)
