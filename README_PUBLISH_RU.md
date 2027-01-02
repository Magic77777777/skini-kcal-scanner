# Публикация Mini App v26.0

1. Распакуйте `skini_kcal_v26_pages.zip`.
2. Загрузите **содержимое** архива в корень репозитория `skini-kcal-scanner` (не сам ZIP-файл).
3. Убедитесь, что в корне опубликованы `index.html`, `config.js`, `.nojekyll`, `VERSION.txt`, а папки `audio/` и `images/` загружены полностью.
4. В `config.js` должен оставаться публичный адрес `https://api.skinikcal.ru`. Не добавляйте туда BOT_TOKEN или OPENAI_API_KEY.
5. После публикации откройте приложение в Telegram заново и перейдите в «Активность» → «Медитации и восстановление» → «Проверить аудио и фотографии».
6. Для фото блюд также обновите сервер до v26.0 по `DEPLOY_V26_BEGET_RU.md`.

Ожидаемые файлы:
- `audio/breathing.mp3`, `audio/mindfulness.mp3`, `audio/sleep.mp3`;
- `images/meditation-breathing.png`, `images/meditation-mindfulness.png`, `images/meditation-sleep.png`.
