LivingCloud: APK без регистрации в сторонних сервисах и без рекламы

Вариант А. Через GitHub (без Android Studio, всё собирается в облаке, бесплатно)
1. Нужен бесплатный аккаунт на github.com.
2. Создай новый репозиторий (New repository), нажми «uploading an existing file».
3. Перетащи ВСЁ содержимое этой папки, включая скрытую папку .github (если не видна, включи показ скрытых файлов).
4. Открой вкладку Actions > Build APK > Run workflow. Через 5-8 минут внутри запуска появится файл LivingCloud-apk. Скачай, распакуй, на телефоне установи app-debug.apk (разреши установку из неизвестных источников).

Вариант Б. На своём ПК
Нужны Node.js 20 и Android Studio. В этой папке: npm install, npx cap add android, npx cap sync android, npx cap open android. В Android Studio: Build > Build APK(s).

Лайки и плейлисты хранятся в самом приложении. Для треков SoundCloud нужен интернет.
