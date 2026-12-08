# Apartment Bot

Watches rental listings (Yad2 and public Telegram channels), filters them by my criteria and sends Telegram alerts. A web dashboard is used to review matches.

Personal, non-commercial project, built with AI coding tools.

## Features
- Filters by price, rooms, floor, size, city and keywords
- De-duplication, so each listing is reported once
- Telegram alerts and commands: `/pause`, `/resume`, `/status`, `/filters`, `/setprice`
- Dashboard with card and map views, status triage and settings

## Tech
Python, FastAPI, SQLite, Telethon, React, Docker Compose

## Running it
Requirements: Docker, a Telegram bot token and Telegram API credentials.

1. Create a `.env` file with `TELEGRAM_BOT_TOKEN`, `TELEGRAM_API_ID`, `TELEGRAM_API_HASH`.
2. Set your chat ID and filters in `config.yaml`.
3. Log in to Telegram once: `python scripts/telethon_login.py`. The session file gives full access to your account, so never commit it.
4. Start:
   ```
   touch listings.db bot_state.json
   docker compose up --build -d
   ```
The dashboard runs on port 3000.
