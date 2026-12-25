# Vitalii Yakivchuk (`Kasen69`)

**Junior Python Developer | Backend & Process Automation**

Applied Mathematics student focused on building asynchronous Telegram bots, FastAPI & SQLite-backed services, AI integrations, and Windows desktop automation tools. I care about clean modular architecture, idempotent background jobs, automated testing, and reliable deployments.

[![CV](https://img.shields.io/badge/CV-View%20Resume-111827?style=flat-square&logo=readthedocs&logoColor=white)](https://canva.link/6z72vck9eafqsfo)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Vitalii%20Yakivchuk-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/vitalii-yakivchuk/)
[![Telegram](https://img.shields.io/badge/Telegram-@Kasen69-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/Kasen69)
[![Email](https://img.shields.io/badge/Email-vitalyakiv@gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:vitalyakiv@gmail.com)

---

## Core Tech Stack

| Category | Technologies |
| :--- | :--- |
| **Languages** | Python, SQL |
| **Frameworks & Libraries** | `aiogram 3`, FastAPI, Uvicorn, Pydantic, `pyTelegramBotAPI`, Google Gemini API (`google-genai`), Tkinter, `pywin32`, `httpx`, `aiofiles`, `yt-dlp`, Mutagen, Pillow |
| **Databases & Storage** | SQLite (WAL mode), `aiosqlite`, JSON |
| **Testing & Quality** | `pytest`, `pytest-asyncio`, Ruff |
| **DevOps & Tools** | Docker, Docker Compose, GitHub Actions (CI), Git, `Procfile` (Northflank / Render / Railway / Koyeb) |

---

## Featured Projects

| Project | Highlights | Tech Stack |
| :--- | :--- | :--- |
| **[UA-music-bot](https://github.com/Kasen69/UA-music-bot)** | Backend for an AI content studio & Telegram ecosystem (powering a Vue 3 web studio): FastAPI REST API with PBKDF2 + Bearer token team auth (`admin`/`editor`), SQLite (WAL) storage & audit logs, `lifespan` auto-publisher, Telegram deleted-post sync, Gemini AI post generation, and an interactive `/mp3` ID3v2.3 metadata & cover editor bot. | Python, FastAPI, Uvicorn, `aiogram 3`, SQLite (WAL), Pydantic, `google-genai`, `yt-dlp`, Mutagen, Pillow, `pytest`, `httpx` |
| **[birthdays](https://github.com/Kasen69/birthdays)** | Multi-chat DM-only birthday reminder bot with cross-chat deduplication, idempotent delivery, unified profiles with wishlists, leap-year (`29.02`) handling, deep-link group onboarding, live `getChatMember` RBAC, atomic `@username` manual-entry auto-merge, Docker Compose setup, and CI tests. | Python, `aiogram 3`, `aiosqlite`, SQLite (WAL), Docker, Docker Compose, `pytest`, `pytest-asyncio`, GitHub Actions |
| **[CYP (UniBridge)](https://github.com/Kasen69/CYP)** | Moderated, privacy-preserving Q&A Telegram bot connecting high-school and university students with 4-tier RBAC, automated question redistribution/expiry scheduling, SQLite migrations, an HTTP `/health` endpoint, and Ruff + `pytest` CI. | Python, `aiogram 3`, `aiosqlite`, SQLite, `aiofiles`, `pytest`, Ruff, GitHub Actions |
| **[telegram-smoke-bot](https://github.com/Kasen69/telegram-smoke-bot)** | Gamified Telegram bot for private and group chats featuring cooldown tracking, leaderboards, achievements, collectible & passive cooldown-modifier inventory items, one-time promo codes, admin commands, and CLI management tools. | Python, `pyTelegramBotAPI`, SQLite (WAL), `python-dotenv` |
| **[python-scripts](https://github.com/Kasen69/python-scripts)** | Modular Windows desktop utilities: **Word Batch Replacer** (threaded multi-line `.doc`/`.docx` replacement across Word `StoryRanges` via COM) and **Time Tracker** (live session counter with atomic JSON persistence). | Python, Tkinter (`ttk`), `pywin32`, JSON |

---

## Currently Focused On

- Scaling backend services with **FastAPI**, **PostgreSQL**, and clean authentication/authorization patterns.
- Strengthening reliability through automated testing (**pytest**) and code quality checks (**Ruff**).
- Building maintainable asynchronous services and practical process automation workflows.
