# DatePicker Options
```javascript
    var datePicker = new DatePicker({
        element: '#input-datepicker',
        dateForm: 'yyyy년 mm월 dd일',
        date: {
            year: 2015,
            month: 5,
            date: 26
        },
        selectableClassName: 'mySelectableClass',
        selectedClassName: 'selected',
        startDate: {
            year: 2014,
            month: 5,
            date: 25
        },
        endDate: {
            year: 2016,
            month: 5,
            date: 27
        },
        openers: [],
        pos: {x: 100, y: 100, zIndex: 9999},
        timePicker: new ne.component.TimePicker()
    }, cal);
```

1. `element`: 인풋 엘리먼트를 지정합니다.

2. `dateForm`: 날짜 표현 형식을 지정합니다.(yyyy/yy/y/dd/d/mm/m) 지정하지 않으면 'yyyy-mm-dd'입니다.

3. `date`: 기본값 날짜를 지정합니다. 지정하지 않으면 오늘 날짜 입니다.

5. `selectableClassName`: 선택 가능한 날짜에 입힐 css 클래스를 지정합니다. 지정하지 않으면 'selectableClass'입니다.

6. `selectedClassName`: 

7. `startDate`: 선택 가능한 날짜의 시작 날짜를 지정합니다. 해당 날짜의 다음 날짜부터 선택할 수 있습니다. 지정하지 않으면 1900년 1월 1일 입니다.

8. `endDate`: 선택 가능한 날짜의 마지막 날짜를 지정합니다. 해당 날짜의 이전 날짜까지 선택할 수 있습니다. 지정하지 않으면 3000년 1월 1일 입니다.

9. `openers`: 오픈 버튼을 등록합니다. 배열로 등록을 하여야 합니다. ex) `['#btn1', '#btn2']`

10. `pos`: 레이어의 위치값 및 zindex를 지정합니다. ex) `{x: 100, y: 100, zIndex: 8888}`

11. `timePicker`: 타임피커 객체를 주입합니다.

---
# TimePicker Options

```javascript
    var timePicker = new ne.component.TimePicker({
        defaultHour: 0,
        defaultMinute: 0,
        inputElement: '#input',   // 데이트피커에 주입할 땐 인풋 엘리먼트는 설정하지 않아도 됩니다.
        hourStep: 1,
        minuteStep: 1,
        hourExclusion: [],
        minuteExclusion: [],
        showMeridian: true,
        position: {x: 0, y: 0}    // 데이트피커에 주입할 땐 포지션은 설정하지 않습니다.
    });
```

1. `defaultHour`, `defaultMinute` : 기본 시간 값

2. `inputElement` : 데이트피커에 주입 하려는 경우에는 input element를 지정하지 않아도 됩니다.

3. `hourStep`, `minuteStep` : 시각/분 증가/감소 값을 설정합니다.

4. `hourExclusion`, `minuteExclusion` : 배열로 지정합니다. 증가/감소 도중 해당 값이 포함된 경우에는 건너 뜁니다. ex) [11, 13]

5. `showMeridian` : 12시간 형식 AM/PM을 설정합니다.

6. `position` : 타임피커 엘리먼트의 위치를 지정합니다. 데이트피커에 주입할 땐 설정하지 않습니다.


* 참고<br>
  데이트피커에 주입된 경우,<br>
  ***datepicker가 `open`이 된 상태에서*** `setHour`, `setMinute`, `setTime` 메서드를 통해서 선택한 시간을 조정 할 수 있습니다.
