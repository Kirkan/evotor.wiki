## Установка IDE
> Рассмотрены примеры установки Android Studio для Windows 10 x86

Установите последнюю версию Oracle JDK [http://www.oracle.com/technetwork/java/javase/downloads/index.html](http://www.oracle.com/technetwork/java/javase/downloads/index.html). Перейдите по ссылке и нажмите Download напротив JDK. Затем выберите свою платформу (например Windows x86) и примите лицензионное соглашение отметив флажок Accept License Agreement

Для импорта проекта из системы контроля версий GitHub установите последнюю версию [Git](https://git-scm.com/) для своей платформы.

Скачайте последнюю сборку Android Studio для своей платформы, доступную по адресу [https://developer.android.com/studio/index.html](https://developer.android.com/studio/index.html).
> Для успешной компиляции проекта, версия Android Studio должна быть не ниже 3.0

При первом запуске Android Studio выберите в Мастере установки **Custom** и на втором экране мастера измените путь **Android SDK** на **C:\Android**. Далее следуйте подсказкам Мастера установки.

Добавьте дополнительно две переменные среды:
```
Path = ПУТЬ_К_КАТАЛОГУ_platform-tools, например C:\Android\android-sdk\platform-tools
JAVA_HOME = ПУТЬ_К_КАТАЛОГУ_JDK, например C:\Program Files (x86)\Java\jdk1.8.0_112
```
Перезагрузите компьютер.

## Сборка проекта
1. Запустите Android Studio и выберите на начальном экране **Checkout project from Version Control**.
2. В выпадающем списке выберите **GitHub** и укажите данные своего аккаунта GitHub
3. Укажите путь к репозиторию https://github.com/Kirkan/evotor.git
4. Нажмите **Clone**
5. Выбираем **YES** в диалоге **Checkout From Version Control** и в следующем диалоговом окне отмечаем флажок **Use local gradle distribution** и указываем путь к дистрибутиву Gradle (например C:/Program Files/Android/Android Studio/gradle/gradle-4.1), который поставляется с Android Studio.
6. При запросе IDE на установку недостающих компонентов SDK рекомендуется ответить положительно.

#### Если у вас возникает ошибка **_Error: CreateProcess error=216_**

При установке на машинах с x86 архитектурой отключите использование встроенного JDK. Для этого откройте **File - Project Structure** снимите флажок **Use embedded JDK** и укажите путь к 32-bit JDK, которое установлено ранее.

После установки Android Studio, отключите функцию **Instant Run** [https://developer.android.com/studio/run/index.html#instant-run](https://developer.android.com/studio/run/index.html#instant-run). Для этого откройте **Settings - Build, Execution, Deployment - Instant Run** и снимите флажок с **Enable Instant Run to hot swap code/resource changes on deploy**

После импорта структура проекта выглядит следующим образом:

![Структура проекта](https://github.com/Kirkan/evotor/blob/master/images/app_structure.png)

## Изменение названия пакета (package name)
Необходимо изменить название пакета в следующих файлах: 

**AndroidManifest.xml** поставьте курсор на необходимую для изменения часть пакета (например evotortest6) и выберите из контекстного меню **Refactor - Rename** либо нажмите **Shift-F6**. В диалоговом окне укажите новое имя пакета.
```
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="ru.qualitylab.evotor.evotortest6">
```
**build.gradle (Module: app)** параметр **applicationId**
```
android {
    compileSdkVersion 25
    buildToolsVersion '26.0.2'
    defaultConfig {
        applicationId 'ru.qualitylab.evotor.evotortest6'
        ...
```
Выполните следующие команды последовательно:
1. Синхронизация **Tools - Android - Sync Project with Gradle Files**.
2. **Build - Clean Project**
3. **Build - Build APK(s)**
В результате вы получите файл **app-debug.apk** вашего приложения для загрузки в облако. Учтите, что данный файл имеет цифровую подпись только для отладки и не предназначен для рассылки вашим клиентам.

## Интеграция с облаком Эвотор
Чтобы начать интеграцию с Облаком Эвотор:
1. Создайте Личный кабинет в [Магазине приложений](https://market.evotor.ru/#/store/auth/login).
2. [Привяжите смарт-терминал](http://wiki.evotor.ru/home/vvedenie/pervyj-zapusk) к номеру телефона, на который зарегистрирован Личный кабинет пользователя Эвотор.
В Личном кабинете появятся роли кассира и администратора, а также стандартный магазин “Мой магазин”.
3. Зарегистрируйтесь на [сайте для разработчиков](https://developer.evotor.ru/)
4. Нажмите **Добавить новое**.
Укажите название своего приложения. Например “Тестирование API Эвотор”. Установите флажок APK.
5. Нажмите кнопку **Продолжить**.
Откроется страница со вкладками **Обзор**, **Видео и скриншоты** и **Интеграция**. Для разработки приложения вам в первую очередь потребуется вкладка Интеграция.
Вкладки Обзор и Видео и скриншоты необходимы для оформления страницы приложения в Магазине приложений и потребуются вам, когда вы будете готовы продавать своё приложение.
6. Перейдите на вкладку **APK**. Запишите параметр **app_uuid** и укажите его в файле AndroidManifest.xml
```
<meta-data
            android:name="app_uuid"
            android:value="66998575-ee62-4e87-b191-89f351fdc572" />
```

Выполните команду **Build - Build APK(s)** в Android Studio.
Загрузите созданный файл **app-debug.apk** в ЛК вкладка APK вашего приложения.
В ЛК нажмите кнопку **Сохранить**.

7. Нажмите на название приложения.
Откроется страница с черновиками вашего приложения.
8. Выберите вкладку **Тестирование**.

В роли разработчика укажите номер телефона, на который зарегистрирован Личный кабинет в Магазине приложений.
Режим разработчика включается на всех терминалах, зарегистрированных на указанный номер телефона.
Режим разработчика действует только для приложения с заданным package name.
> Если режим разработчика не включился сразу после добавления разработчика, попробуйте выключить и включить Wi-Fi.

В панели уведомлений смарт-терминалов, зарегистрированных на указанный номер, появится сообщение:
> Режим разработчика активен ADB: <IP-адрес>:<порт>

Для подключения к смарт-терминалу в Android Studio, используйте команду: **adb connect <IP-адрес>:<порт>**