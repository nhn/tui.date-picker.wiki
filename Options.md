### Datepicker
* language
  * There are two supporting types by default - 'en' and 'ko'.
  * For custom texts - See the [Datepicker.localeTexts](http://nhnent.github.io/tui.component.date-picker/latest/Datepicker.html#.localeTexts)
* showAlways
  * If true, the datepicker will not close until you call "close()".
* autoClose
  * If true, Close datepicker when select date
* date
  * Date instance or Timestamp for initial date
* input
  * Set to bind input element
  * ex) `{input: '#datepicker-input', format: 'yyyy-MM-dd'}`
* type
  * Type of picker - 'date', 'month', year'
  * See [examples](http://nhnent.github.io/tui.component.date-picker/latest/tutorial-month-year-pickers.html) in API page
* selectableRanges
  * Set selectable dates of datepicker
  * 2d-Array: `[[startDate, endDate], [startDate, endDate], ...]`
* openers
  * Open buttons for toggle datepicker
  * Array of elements: ex) `['#opener1', '#opener2', ..]`
* calendar
  * See the calendar option
* timepicker
  * See the timepicker option

### Calendar


### Timepicker