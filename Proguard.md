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


 # My Default proguard file:
`# Obfuscation parameters:`

`#to keep logs readable https://www.guardsquare.com/en/proguard/manual/examples#stacktrace`

`#-dontobfuscate`

`-printmapping out.map`


`-dontpreverify`

`-repackageclasses ''`

 `-optimizations !code/simplification/arithmetic`



`-useuniqueclassmembernames`

`-renamesourcefileattribute SourceFile`

`-keepattributes SourceFile,LineNumberTable,*Annotation*`

`-allowaccessmodification`




`#to cut out logs https://www.guardsquare.com/en/proguard/manual/examples#logging`

`-assumenosideeffects class android.util.Log {`

    `public static boolean isLoggable(java.lang.String, int);`

    `public static int v(...);`

    `public static int i(...);`

    `public static int w(...);`

    `public static int d(...);`

    `public static int e(...);`

`}`



`#GREENDAO`

`-keepclassmembers class * extends org.greenrobot.greendao.AbstractDao {`

`public static java.lang.String TABLENAME;`

`}`

`-keep class **$Properties`


`# If you do not use SQLCipher:`

`-dontwarn org.greenrobot.greendao.database.**`

`# If you do not use RxJava:`

`-dontwarn rx.**`

`#GREENDAO`



`#PARCELABLE`

`-keepclassmembers class * implements android.os.Parcelable {`

    `static ** CREATOR;`

`}`

`#PARCELABLE`



`#RETROFIT`

`# Platform calls Class.forName on types which do not exist on Android to determine platform.`

`-dontnote retrofit2.Platform`

`# Platform used when running on RoboVM on iOS. Will not be used at runtime.`

`-dontnote retrofit2.Platform$IOS$MainThreadExecutor`

`# Platform used when running on Java 8 VMs. Will not be used at runtime.`

`-dontwarn retrofit2.Platform$Java8`

`# Retain generic type information for use by reflection by converters and adapters.`

`-keepattributes Signature`

`# Retain declared checked exceptions for use by a Proxy instance.`

`-keepattributes Exceptions`

`-dontwarn okio.**`



`-keep class ru.deusdigital.gazpromneft.request.** { *; }`


`#RETROFIT`
