### Datepicker
* language (default 'en')
  * There are two supporting types by default - 'en' and 'ko'.
  * For custom texts - See the [Datepicker.localeTexts](http://nhnent.github.io/tui.component.date-picker/latest/Datepicker.html#.localeTexts)
  * If set both calendar-language and datepicker-language, will apply datepicker-language first.
* showAlways (default false)
  * If true, the datepicker will not close until you call "close()".
* autoClose (default true)
  * If true, Close datepicker when select date
* date (nullable)
  * Date instance or Timestamp for initial date
* input
  * Set to bind input element
  * ex) `{input: '#datepicker-input', format: 'yyyy-MM-dd'}`
  * See the [Date-Time text format](#date-time-text-format)
* type (default 'date')
  * Type of picker - 'date', 'month', year'
  * See [examples](http://nhnent.github.io/tui.component.date-picker/latest/tutorial-month-year-pickers.html) in API page
* selectableRanges
  * Set selectable dates of datepicker
  * 2d-Array: `[[startDate1, endDate1], [startDate2, endDate2], ...]`
* openers
  * Bind buttons to auto toggle(open-close) datepicker
  * Array of elements: ex) `['#opener1', '#opener2', ..]`
* calendar
  * See the [calendar option](#calendar)
* timepicker
  * See the [timepicker option](#timepicker)

### Calendar
* language (default 'en')
  * There are two supporting types by default - 'en' and 'ko'.
  * For custom texts - See the [Calendar.localeTexts](http://nhnent.github.io/tui.component.date-picker/latest/Calendar.html#.localeTexts)
* showToday (default true)
  * If true, calendar shows today
* showJumpButtons
  * If true, 'date'-type calendar shows jump buttons (prev-year, next-year)
* date
  * Date instance for initial date
* type
  * Type of calendar - 'date', 'month', 'year'

### Timepicker
* initialHour (default 0)
* initialMinute (default 0)
* showMeridiem (default true)
  * If true, shows 'AM'/'PM' selector.
* inputType (defalult selectbox)
  * Input types 'selectbox' or 'spinbox'

---

### Date-Time text format
|Format|Desc|Example|
|---|---|---|
|yyyy/YYYY|Full Year|2016, 2017, 2018, ...|
|y/yy/Y/YY|Year|16, 17, 18, ...|
|M|||
|MM|||
|MMM|||
|MMMM|||
|d|||
|dd|||
|D|||
|DD|||
|h/H|||
|hh/HH|||
|m|||
|mm|||
|A|||
|a|||