Здесь будет собрано вики по Android разработке.

## SQLite
### Как посмотреть текущую версию БД на устройстве с помощью SQL запроса?
`PRAGMA user_version`  
_http://stackoverflow.com/a/3711985/6825904_

## UI штучки
### Как выровнять TextView по нижнему краю в LinearLayout:
задать в LinearLayout
android:baselineAligned="false"

http://stackoverflow.com/a/13366783/6825904

### Как спрятать клавиатуру:
// Check if no view has focus:
View view = this.getCurrentFocus();
if (view != null) {  
    InputMethodManager imm = (InputMethodManager)getSystemService(Context.INPUT_METHOD_SERVICE);
    imm.hideSoftInputFromWindow(view.getWindowToken(), 0);
}
http://stackoverflow.com/questions/1109022/close-hide-the-android-soft-keyboard

### Как перейти на следующее поле
android:imeOptions="actionNext"
http://stackoverflow.com/q/26444429/6825904
#### Про ime: https://developer.android.com/training/keyboard-input/style.html
ime is called twice sometimes: https://www.google.by/search?q=onEditorAction+is+called+twice&rlz=1C1AVNE_ruBY665BY666&oq=onEditorAction+is+called+twice&aqs=chrome..69i57j0.4787j0j7&sourceid=chrome&ie=UTF-8

###Анимация кнопок, selector-ов
http://chrisjenx.com/custom-selector-fade-animations/

Еще анимация кнопок: http://trickyandroid.com/simple-ripple-reveal-elevation-tutorial/

##JAVA
Малоизвестные особенности Java: https://habrahabr.ru/post/133237/

##Как добавить в приложение начальную уже заполненную БД?
http://stackoverflow.com/questions/513084/how-to-ship-an-android-application-with-a-database

##Coordinator layout, Toolbar scroll flags
https://habrahabr.ru/post/270121/
http://saulmm.github.io/mastering-coordinator

###Loaders
##Как cast лоадеры
Loader loader = getLoaderManager().getLoader(0);

PatientLoader patientLoader = (PatientLoader) loader;

или

Loader<?> loader = getLoaderManager().getLoader(0);

PatientLoader ch = (PatientLoader)loader;

http://qubanshi.cc/questions/682543/why-cant-you-directly-cast-type-in-java

###Dialogs
##Разные типы диалогов
https://www.codeofaninja.com/2011/07/android-alertdialog-example.html

###Ссылки про стили и дизайн
http://stackoverflow.com/questions/23155465/in-which-ui-component-s-should-filters-and-or-sorting-be-used

###ThreadPool example
https://github.com/Polurival/ImageDownloader/blob/master/app/src/main/java/com/github/polurival/imagedownloader/data/managers/DownloadManager.java

###Vector Drawable
https://habrahabr.ru/company/rambler-co/blog/267073/