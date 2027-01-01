Публикация Mini App «Скинь kcal» v16 на GitHub Pages

Загрузить в КОРЕНЬ репозитория skini-kcal-scanner с заменой существующего index.html:
- index.html
- config.js
- .nojekyll (оставить/заменить пустым файлом)

Не загружать .env, food_assistant.db, bot.py, токены или ключи.

В config.js уже прописан публичный API:
https://api.skinikcal.ru

После Commit changes проверьте:
https://magic77777777.github.io/skini-kcal-scanner/
https://magic77777777.github.io/skini-kcal-scanner/config.js

Mini App нужно открывать из кнопки Menu Button в Telegram-боте, чтобы Telegram передал initData для авторизации.
