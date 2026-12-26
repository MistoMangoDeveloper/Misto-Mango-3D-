МІСТО МАНГО 3D — Android-проєкт

ЩО ЦЕ:
Це готовий Android Studio-проєкт-обгортка для вашої HTML-гри.
Гра відкривається на весь екран у WebView в горизонтальній орієнтації.

ВАЖЛИВО:
Цей ZIP — НЕ APK. Для створення APK/AAB потрібна збірка в Android Studio
з Android SDK та JDK 17. У цьому середовищі Android SDK/Gradle не встановлені,
тому готовий APK тут не був зібраний.

ЯК ЗІБРАТИ:
1. Розпакуйте ZIP на комп'ютері.
2. Встановіть Android Studio та Android SDK (API 35), JDK 17.
3. В Android Studio виберіть Open і відкрийте папку MistoMango3D.
4. Дочекайтеся Gradle Sync.
5. Для тестового APK: Build > Build Bundle(s) / APK(s) > Build APK(s).
6. Для Google Play: Build > Generate Signed Bundle / APK > Android App Bundle.
   Створіть і надійно збережіть ключ підпису та паролі.

ПРИМІТКА ПРО ГРУ:
HTML завантажує Three.js з cdnjs.cloudflare.com, тому для 3D-графіки потрібен
інтернет. Перш ніж публікувати гру, протестуйте її на реальному телефоні.

Application ID: com.mistomango.game
Version: 1.0 (versionCode 1)

ЗБІРКА ЧЕРЕЗ GITHUB (МОЖНА З ТЕЛЕФОНА):
У ZIP додано .github/workflows/build-apk.yml. Якщо завантажити весь проєкт
у новий GitHub-репозиторій, GitHub Actions автоматично збере тестовий APK.
Відкрийте вкладку Actions, виберіть Build Android APK і дочекайтеся завершення.
У результаті завантажте artifact MistoMango3D-debug-apk. Це debug APK для
встановлення/тесту, НЕ підписаний release-файл для Google Play.
Для публікації потрібен окремий підписаний AAB (Generate Signed Bundle / APK).
