![NotifierBot](docs/cover.svg)

# NotifierBot

A Telegram bot that broadcasts a notification to every user in a Supabase `profiles` table — with optional image and action link.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![python-telegram-bot](https://img.shields.io/badge/python--telegram--bot-26A5E4?style=flat-square&logo=telegram&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)

## Overview

Send one `/send` command to the bot and it writes a notification row for each user found in Supabase. It is a small admin-style bridge between Telegram and an app's notification system: Telegram is the composing interface, Supabase is where the notifications land.

## Key features

- **Text broadcast** — `/send Title | Message Body | [Image URL] | [Action Link]` inserts a row into the `notifications` table for every `id` in `profiles`, with `is_read` set to `false`.
- **Photo broadcast** — send a photo with a `/send Title | Message Body | [Action Link]` caption; the bot uploads the largest photo size to the Supabase Storage bucket `notifications`, then uses its public URL as the notification image.
- **Progress replies** — the bot confirms how many users the notification was sent to, and reports errors back in chat.
- **Keep-alive web server** — a tiny Flask app answers `Bot is alive and running!` at `/` on the `PORT` environment variable (default `8080`), intended to keep the bot awake on Render's free tier.
- **Polling mode** — runs with `python-telegram-bot` long polling; no webhook setup needed.

## Tech stack

- Python with `python-telegram-bot`
- Supabase (Postgres tables + Storage) via the `supabase` client
- Flask for the keep-alive endpoint, `python-dotenv` for local configuration
- `gunicorn` is also listed in `requirements.txt`

## Project structure

```text
NotifierBot/
├── bot_bridge.py      # Bot, broadcast handlers, and Flask keep-alive server
├── get_string.py      # Standalone Telethon session-string helper
├── requirements.txt   # Python dependencies
└── .gitignore         # Ignores .env, virtualenvs, and Python caches
```

## Getting started

```bash
git clone https://github.com/shouvikofficial/NotifierBot.git
cd NotifierBot
pip install -r requirements.txt
```

Create a `.env` file (never commit it) with the configuration read in `bot_bridge.py`:

```env
SUPABASE_URL=<your-supabase-project-url>
SUPABASE_SERVICE_ROLE_KEY=<your-supabase-service-role-key>
TELEGRAM_TOKEN=<your-telegram-bot-token>
```

Your Supabase project needs a `profiles` table with an `id` column, a `notifications` table with `user_id`, `title`, `body`, `image_url`, `action_link`, and `is_read` columns, and a Storage bucket named `notifications` for photo broadcasts.

Then run the bot:

```bash
python bot_bridge.py
```

### Usage

```text
/send Exam schedule published | The final exam routine is now available.
/send New feature | Check out the latest update. | <image-url> | <action-link>
```

Or attach a photo and put `/send Title | Message Body` in its caption.

> Keep your bot token and Supabase service-role key private, and only share the bot with people trusted to send broadcasts.

## Author

**Shouvik Dhali** — CSE graduate, research & development

- GitHub: [github.com/shouvikofficial](https://github.com/shouvikofficial)
- Portfolio: [shouvikdhali.vercel.app](https://shouvikdhali.vercel.app/)
- LinkedIn: [linkedin.com/in/mehshouvik420](https://www.linkedin.com/in/mehshouvik420)
