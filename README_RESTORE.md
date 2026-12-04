# Зашифрованные копии данных «Не школа»

В каталоге `data/` лежат ежедневные копии: `neshkola_data_<дата>.tar.gz.enc` (данные детей + настройки),
`bot_applications_<дата>.db.gz.enc` (база заявок бота «Жёлудь») и `server_secrets_<дата>.tar.gz.enc`
(.env бота «Жёлудь», его credentials.json и пароль nginx; расшифровываются так же).
Файлы зашифрованы AES-256 паролем, который знает только Андрей (менеджер паролей).
Без пароля прочитать их нельзя — ни здесь, ни на GitHub.

Фото и видео детей (с 04.12.2026) — в `media/<id ребёнка>/<файл>.enc`, каждый файл один раз
(в суточном архиве их нет, только списки `index.json`).

## Как восстановить

1. Скачать нужный `.enc` файл (последний по дате — самый свежий).
2. Расшифровать и распаковать (спросит пароль):

```bash
openssl enc -d -aes-256-cbc -pbkdf2 -iter 600000 -in neshkola_data_2026-10-07_2115.tar.gz.enc | tar xzf -
```

   Появятся папка `data/` (карточки детей и служебные файлы) и файл `.env` (токен бота, прокси).
3. Положить `data/` и `.env` в `/root/neshkola/` на сервере, перезапустить `neshkola-api` и `neshkola-bot`.

4. Фото и видео (из корня этого репозитория, спросит пароль один раз):

```bash
read -s -p "Пароль: " P; echo
for f in media/*/*.enc; do c=$(basename "$(dirname "$f")"); n=$(basename "$f" .enc)
  mkdir -p "/root/neshkola/data/media/$c"
  openssl enc -d -aes-256-cbc -pbkdf2 -iter 600000 -pass "pass:$P" -in "$f" -out "/root/neshkola/data/media/$c/$n"
done
```

Код приложения лежит в другом (тоже приватном) репозитории `neshkola`.
