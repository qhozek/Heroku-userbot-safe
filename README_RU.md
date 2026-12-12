<div align="center">
  <img src="https://github.com/hikariatama/assets/raw/master/1326-command-window-line-flat.webp" height="80" alt="">
  <h1>Heroku Userbot Safe</h1>
  <p>Форк Heroku для Telegram с ручным подтверждением обновлений</p>
  <p>
    <a href="CHANGELOG.md"><img src="https://img.shields.io/badge/HerokuSafe-2.2.0-7957d5" alt="HerokuSafe 2.2.0"></a>
    <img src="https://img.shields.io/badge/Python-3.10%2B-3776ab?logo=python&logoColor=white" alt="Python 3.10+">
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-AGPL--3.0-blue" alt="AGPL-3.0"></a>
  </p>
  <p><a href="README.md">English</a> · <a href="README_RU.md">Русский</a> · <a href="SAFETY.md">Безопасность</a> · <a href="CHANGELOG.md">Что нового</a></p>
</div>

## Что изменилось по сравнению с [Heroku](https://github.com/Heroku-userbot/Heroku)

Допустим, вы установили модуль по ссылке, а на следующий день автор переписал его. После перезапуска бот загрузит ту версию, которую вы уже проверили. Чтобы запустить новый код, нужно отдельно подтвердить замену.

- **Ядро** получает обновления из ветки `master` этого форка. По умолчанию бот присылает уведомление, а когда обновиться, решаете вы.
- **Библиотеки** бот скачивает один раз и при перезапуске берёт из локального кеша.
- Убраны принудительная смена ветки, выход из аккаунта по удалённому списку и предложения вступить в канал поддержки.

> [!WARNING]
> Модули работают с правами юзербота и могут получить доступ к сессии Telegram и файлам на сервере. Проверяйте код перед установкой.

## 🚀 Установка

Для Linux или WSL понадобятся Git, Python 3.10 или новее с модулем `venv` и свои [api_id и api_hash](https://my.telegram.org/apps). Запускайте бота от обычного пользователя.

```bash
git clone https://github.com/qhozek/Heroku-userbot-safe.git Heroku
cd Heroku
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m heroku
```

Для повторного запуска из папки `Heroku` достаточно команды `.venv/bin/python -m heroku`.

## 🔄 Обновления

Отправьте `.update` в «Избранное». Если локальные изменения мешают обновлению, бот отменит обновление и сохранит ваши правки.

При переходе с другой сборки сначала остановите бота и сделайте резервную копию. Проверьте адрес командой `git remote get-url origin`. Если история Git отличается, установите форк в отдельную папку. Не публикуйте сессии, токены и базы данных.

Если вы установили этот форк до переименования, остановите бота и выполните в папке проекта:

```bash
git remote set-url origin https://github.com/qhozek/Heroku-userbot-safe.git
git pull --ff-only origin master
```

<details>
<summary>Запуск через Docker</summary>

```bash
docker compose build
docker compose run --rm worker
docker compose up -d
```

Данные хранятся в томе `/data`. Для обновления скачайте изменения, пересоберите образ и пересоздайте контейнер. Команда `.update` внутри контейнера отключена.

</details>

## Авторы и лицензия

В основе проекта — [Heroku 2.2.0](https://github.com/Heroku-userbot/Heroku/tree/19f4a8f82159497d2f67e1fcbea8cab4249b3346) (Codrago), [Hikka](https://github.com/hikariatama/Hikka) (Dan Gazizullin) и Telethon (Lonami). [AGPL-3.0](LICENSE).
