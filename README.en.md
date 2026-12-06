<div align="center">

# 🛒 Telegram Promo Bot

**Reads Telegram deal groups for you and only pings you when something you want shows up below the price you set.**

[![CI/CD](https://github.com/gabiliz/telegram-promo-bot/actions/workflows/ci.yml/badge.svg)](https://github.com/gabiliz/telegram-promo-bot/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/python-3.11+-3776AB?logo=python&logoColor=white)
![Telethon](https://img.shields.io/badge/Telethon-MTProto-26A5E4?logo=telegram&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-async-003B57?logo=sqlite&logoColor=white)
![Tests](https://img.shields.io/badge/tests-40%20passing-brightgreen?logo=pytest&logoColor=white)
![Oracle Cloud](https://img.shields.io/badge/deploy-Oracle%20Cloud%20Free%20Tier-F80000?logo=oracle&logoColor=white)
[![License: MIT](https://img.shields.io/badge/license-MIT-yellow.svg)](LICENSE)

🇧🇷 [Português](README.md) · 🇺🇸 **English**

<img src="docs/images/notification.png" alt="Example: adding a keyword and receiving a deal notification (the bot speaks Brazilian Portuguese)" width="520">

<sub>The bot's messages are in Brazilian Portuguese: it was built for Brazilian deal groups.</sub>

</div>

---

## 💡 Why this exists

Telegram deal groups are great, but they dump **hundreds of messages a day**.
Mute the group and you miss the deal; leave it on and it's noise all day long.

This bot watches the groups for you, filters every message by your **keywords** and the
**maximum price** you chose, and sends only what matters straight to your chat, with the
**detected price** and **coupon code** highlighted.

## ✨ Features

- 🔎 **Keyword filters** with a per-keyword max price (`/add monitor gamer 1000`)
- 💰 **Brazilian price parsing** (`R$ 1.299,99`, `R$800`), picking the lowest value as the deal price
- 🎟️ **Coupon detection** (`` `CODE` ``, `cupom:`, `código:`)
- 🔁 **No duplicates**: each message is notified only once
- 📡 **Groups managed at runtime** via commands (`/addgroup`, `/removegroup`), no restart needed
- 🌙 **Quiet hours** (including ranges that cross midnight) without losing deals from that period
- 📊 **History and stats**: latest deals, top keywords and top groups
- 🔒 **Personal use**: only answers the bot owner (`OWNER_CHAT_ID`)

## 🧠 Technical highlights

| | |
|---|---|
| **Two Telegram APIs** | Bots only receive messages from groups they were added to, and you don't control the deal groups. So the bot uses **MTProto (Telethon)** to *read* groups with your own account and the **Bot API** to *notify* you and *receive commands*. |
| **Fully async** | MTProto listener, Bot API long polling (`httpx`) and database (`aiosqlite`) all running on the same `asyncio` event loop. |
| **Decoupled pipeline** | `Processor` → `FilterEngine` → `Notifier`, each with an isolated, testable responsibility. |
| **Typed configuration** | `pydantic-settings` validates environment variables at startup. |
| **Automated tests** | 40 tests with `pytest` + `pytest-asyncio` covering price parsing, filters and the repository. |
| **CI/CD** | GitHub Actions runs the tests on every push/PR and, if they pass, deploys to the VM over SSH. |
| **Zero cost** | Runs 24/7 on **Oracle Cloud Always Free** as a `systemd` service with automatic restart. |

## 🏗️ Architecture

```mermaid
flowchart LR
    G[📢 Deal groups] -->|MTProto| L[Telethon listener]
    L --> P[Processor<br/>price + coupon]
    P --> F[FilterEngine<br/>keywords + price + dedup]
    F --> N[Notifier]
    N -->|Bot API| U[📱 You]
    U -->|/add /price /quiet ...| C[Commands<br/>long polling]
    C <--> DB[(SQLite)]
    F <--> DB
```

<details>
<summary><b>Project structure</b></summary>

```
telegram-promo-bot/
├── src/
│   ├── client.py          # MTProto listener
│   ├── bot.py             # Bot API long polling
│   ├── processor.py       # normalization + price and coupon extraction
│   ├── filter_engine.py   # keywords + price + dedup
│   ├── repository.py      # async SQLite
│   ├── notifier.py        # formatted messages
│   ├── commands.py        # command handlers
│   └── models.py          # typed dataclasses
├── tests/
├── main.py
├── config.py
└── .env.example
```

</details>

---

## 🚀 Quick start

**Requirements:** Python 3.11+, a Telegram account and a bot created with [@BotFather](https://t.me/BotFather).

```bash
git clone https://github.com/gabiliz/telegram-promo-bot.git
cd telegram-promo-bot
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # fill in your credentials (see below)
python main.py
```

On the first run Telethon asks for your phone number and the verification code sent by
Telegram. It then creates a `<SESSION_NAME>.session` file that is reused on later runs
(**don't commit this file**).

```
Banco de dados inicializado em promo_bot.db
Telethon conectado.
Monitorando grupo: promosdobrasil
Bot iniciado. Aguardando promoções...
```

> ⚠️ Your Telegram account must already be a member of the monitored groups.

<details>
<summary><b>⚙️ Environment variables</b></summary>

| Name | Required | Default | How to get it / description |
|---|:---:|---|---|
| `TELEGRAM_API_ID` | ✅ | — | [my.telegram.org](https://my.telegram.org) → API development tools |
| `TELEGRAM_API_HASH` | ✅ | — | Same page as above (32 hex characters) |
| `BOT_TOKEN` | ✅ | — | [@BotFather](https://t.me/BotFather) → `/newbot` |
| `OWNER_CHAT_ID` | ✅ | — | Your personal chat_id: send any message to [@userinfobot](https://t.me/userinfobot) |
| `MONITORED_GROUPS` | ❌ | `""` | Comma-separated IDs/usernames. Imported into the bot's list only on the first run (when the list in the database is empty); after that use `/addgroup` and `/removegroup` |
| `DEFAULT_MAX_PRICE` | ❌ | `0.0` | Global max price (`0` disables it) |
| `DATABASE_PATH` | ❌ | `promo_bot.db` | SQLite file path |
| `SESSION_NAME` | ❌ | `promo_bot_session` | Telethon `.session` file name |

</details>

---

## 💬 Commands

Send commands directly to **your bot** (not in the monitored groups).
Only `OWNER_CHAT_ID` gets answers; any other sender is ignored.

| Command | What it does | Example |
|---|---|---|
| `/add <keyword> [price]` | Adds a keyword; the last token becomes the max price if it's a number | `/add monitor gamer 2000` |
| `/remove <keyword>` | Removes a keyword | `/remove monitor gamer` |
| `/list` | Lists keywords and their price filters | `/list` |
| `/price <keyword> <value>` | Updates the max price (`0` removes the filter) | `/price monitor 1200` |
| `/addgroup <username\|id>` | Starts monitoring a group (validated via Telethon) | `/addgroup -1001234567890` |
| `/removegroup <username\|id>` | Stops monitoring a group | `/removegroup cupomnarede` |
| `/listgroups` | Lists monitored groups | `/listgroups` |
| `/quiet <HH:MM HH:MM \| off>` | Quiet hours (Brasília time); with no arguments shows the current setting | `/quiet 23:00 07:00` |
| `/history [n]` | Last `n` notified deals (default 5, max 20) | `/history 10` |
| `/stats` | Processed/notified totals, today's notifications, top keywords and top groups | `/stats` |
| `/status` | Monitored groups, number of keywords, default price and uptime | `/status` |

<details>
<summary><b>🔍 How the price filter works</b></summary>

1. The processor tries to extract a price from the message (`R$ 1.299,99`, `R$800`, etc.).
   When there are several prices, the **lowest** wins (the deal price).
2. If the keyword has a `max_price`, the message must have an extracted price **and** it must be `<= max_price`.
3. If the keyword has no `max_price` but `DEFAULT_MAX_PRICE > 0`, the global value is used.
4. Otherwise the keyword matches with no price filter.
5. Each `(message_id, group_id)` is marked as seen after the first match, so there are no duplicates.
6. During quiet hours nothing is sent, and the message is **not** marked as seen.

Coupons between backticks (`` `CODE` ``) or after words like `cupom:`/`código:` show up in
the notification as `🎟️ Cupom: CODE`.

</details>

---

## 🧪 Tests

```bash
pip install -r requirements-dev.txt
pytest tests/ -v
```

---

## ☁️ Deployment

<details>
<summary><b>Running 24/7 for free on Oracle Cloud (Always Free)</b></summary>

1. Create an account at [oracle.com/cloud/free](https://www.oracle.com/cloud/free/).
2. Provision a **VM.Standard.A1.Flex** instance (ARM, Always Free): Ubuntu 22.04,
   1 OCPU, 6 GB RAM.
3. Open the SSH port (default) and generate/download the key pair.
4. On the VM:
   ```bash
   ssh ubuntu@<ip>
   sudo apt update && sudo apt install -y python3.11 python3.11-venv git
   git clone https://github.com/gabiliz/telegram-promo-bot.git
   cd telegram-promo-bot
   python3.11 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```
5. Create the `.env` with your values.
6. Do the first run **interactively** (`python main.py`) to generate the `.session`.
7. Stop it (`Ctrl+C`) and create the systemd service `/etc/systemd/system/promo-bot.service`:
   ```ini
   [Unit]
   Description=Telegram Promo Bot
   After=network.target

   [Service]
   Type=simple
   User=ubuntu
   WorkingDirectory=/home/ubuntu/telegram-promo-bot
   ExecStart=/home/ubuntu/telegram-promo-bot/.venv/bin/python main.py
   Restart=always
   RestartSec=10

   [Install]
   WantedBy=multi-user.target
   ```
8. Enable it:
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable --now promo-bot
   sudo systemctl status promo-bot
   journalctl -u promo-bot -f
   ```

</details>

<details>
<summary><b>Continuous deployment with GitHub Actions</b></summary>

The [`.github/workflows/ci.yml`](.github/workflows/ci.yml) workflow runs the tests on every
push and pull request. On pushes to `main` (ignoring documentation-only changes), if the tests
pass, it connects to the VM over SSH, runs `git pull`, installs dependencies, runs the tests
again in the real environment and restarts the `promo-bot` service.

Set these **secrets** under `Settings → Secrets and variables → Actions`:

| Secret | Description |
|---|---|
| `SSH_HOST` | VM public IP |
| `SSH_USER` | SSH user (e.g. `ubuntu`) |
| `SSH_PRIVATE_KEY` | Private key matching the authorized key on the VM |

VM prerequisites: repository cloned at `~/telegram-promo-bot`, virtualenv at `.venv`,
`.env` and `.session` created, and the `promo-bot` service running. The SSH user needs
passwordless `sudo` for `systemctl restart promo-bot`.

</details>

---

## 📄 License

Distributed under the [MIT](LICENSE) license.

<div align="center">
Made by <a href="https://github.com/gabiliz">@gabiliz</a>
</div>
