<div align="center">
  <img src="https://github.com/hikariatama/assets/raw/master/1326-command-window-line-flat.webp" height="80" alt="">
  <h1>Heroku Userbot Safe</h1>
  <p>A fork of the Heroku Telegram userbot that asks before installing updates</p>
  <p>
    <a href="CHANGELOG.md"><img src="https://img.shields.io/badge/HerokuSafe-2.2.0-7957d5" alt="HerokuSafe 2.2.0"></a>
    <img src="https://img.shields.io/badge/Python-3.10%2B-3776ab?logo=python&logoColor=white" alt="Python 3.10+">
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-AGPL--3.0-blue" alt="AGPL-3.0"></a>
  </p>
  <p><a href="README.md">English</a> · <a href="README_RU.md">Русский</a> · <a href="SAFETY.md">Security</a> · <a href="CHANGELOG.md">Changelog</a></p>
</div>

## What changed from [Heroku](https://github.com/Heroku-userbot/Heroku)?

Say you install a module from a URL and its author rewrites it the next day. When you restart the bot, it still runs the copy you approved. You can review the new code before replacing it.

- **Core updates** come from this fork’s `master` branch. By default, the bot tells you when an update is available and waits for you to install it.
- **Libraries** are cached locally, so restarting the bot won’t download them again.
- The fork removes forced branch changes, remote allow-list checks that could log you out, and prompts to join the support channel.

> [!WARNING]
> Modules run with the same permissions as the userbot. They can access your Telegram session and files on the server. Review the code before installing it.

## 🚀 Installation

On Linux or WSL, use a regular user account. You’ll need Git, Python 3.10+ with `venv`, and your own Telegram [api_id and api_hash](https://my.telegram.org/apps).

```bash
git clone https://github.com/qhozek/Heroku-userbot-safe.git Heroku
cd Heroku
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m heroku
```

To start the bot again, run `.venv/bin/python -m heroku` from the `Heroku` directory.

## 🔄 Updates

Send `.update` in Saved Messages. If local edits block the update, the bot stops the update and keeps your changes.

When switching from another build, stop the bot and make a private backup first. Check `git remote get-url origin`. If the Git histories differ, install this fork in a separate directory. Keep sessions, tokens and databases private.

If you installed this fork before the rename, stop the bot and run these commands in the project directory:

```bash
git remote set-url origin https://github.com/qhozek/Heroku-userbot-safe.git
git pull --ff-only origin master
```

<details>
<summary>Run with Docker</summary>

```bash
docker compose build
docker compose run --rm worker
docker compose up -d
```

Data lives in the `/data` volume. To update, pull the changes, rebuild the image and recreate the container. In-container updates are disabled.

</details>

## Credits and license

Based on [Heroku 2.2.0](https://github.com/Heroku-userbot/Heroku/tree/19f4a8f82159497d2f67e1fcbea8cab4249b3346) (Codrago), [Hikka](https://github.com/hikariatama/Hikka) (Dan Gazizullin) and Telethon (Lonami). [AGPL-3.0](LICENSE).
