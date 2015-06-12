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
    var timePicker = datePicker.getTimePicker();

    // 시간 조정
    timePicker.setHour(13);
    timePicker.setMinute(30);
    timePicker.setTime(13, 30);

    // 시간 간격 조정
    timePicker.setHourStep(2);
    timePicker.setMinuteStep(2);

    // 제외 시간 지정 및 해제
    timePicker.addHourExclusion(14);
    timePicker.addMinuteExclusion(36);

    timePicker.removeHourExclusion(14);
    timePicker.removeMinuteExclusion(36);
```

타임피커 객체는 `datePicker.getTimePicker` 메서드로 받을 수 있습니다.

***datepicker가 `open`이 된 상태에서*** `setHour`, `setMinute`, `setTime` 메서드를 통해서 선택한 시간을 조정 할 수 있습니다.

`setHourStep`, `setMinuteStep` 메서드를 통해서 타임피커에서 up/down 시에 변경될 값의 차이를 지정할 수 있습니다.

`addHourExclusion`, `addMinuteExclusion`, `removeHourExclusion`, `removeMinuteExclusion`을 통해 선택 불가능한 시간을 지정할 수 있고 또 해제 할 수 있습니다.