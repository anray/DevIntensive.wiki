https://habrahabr.ru/post/262501/

Конфигурация по умолчанию, которую использует Android framework, находится по адресу 
**SDK_HOME/tools/proguard/proguard-android.txt**

Вы можете определить свои собственные правила для конфигурации ProGuard, поместив их в файл 
**my-project/app/proguard-rules.pro**


Если *NotFound ошибка при работе приложения: Проверьте файл **app/build/outputs/proguard/release/usage.txt** на предмет упоминания не найденного объекта. 
Если он был переименован, его имя есть в файле **app/build/outputs/proguard/release/mapping.txt**

Для того, чтобы защитить нужные классы и методу от удаления ProGuard'ом, добавьте в его конфигурацию опцию keep:

`-keep class com.futurice.project.MyClass { *; }`

`-keep class com.futurice.project.folfer.** { *; }` - все классы в папке

Для защиты от переименования используйте опцию keepnames:

`-keepnames class com.futurice.project.MyClass { *; }`