Здесь будет собрано вики по Android разработке.

## SQLite
### Как посмотреть текущую версию БД на устройстве с помощью SQL запроса?
`PRAGMA user_version`  
_http://stackoverflow.com/a/3711985/6825904_

## UI штучки
### Как спрятать клавиатуру:
`// Check if no view has focus:`
`View view = this.getCurrentFocus();`
`if (view != null) {  `
    `InputMethodManager imm = (InputMethodManager)getSystemService(Context.INPUT_METHOD_SERVICE);`
    `imm.hideSoftInputFromWindow(view.getWindowToken(), 0);`
`}`
http://stackoverflow.com/questions/1109022/close-hide-the-android-soft-keyboard


