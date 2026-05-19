# 💰 Finance Tracker Bot

A Telegram bot that tracks your expenses from natural language messages and receipt photos — also available as an MCP tool for AI assistants.

## What it does

- **Natural language parsing** — send "spent 200 on coffee" and it logs the expense automatically
- **Receipt OCR** — send a photo of a receipt, it extracts amount and merchant
- **Auto-categorization** — classifies transactions into food, transport, shopping, etc.
- **Budget alerts** — set monthly limits per category, get warned when you're close
- **Weekly reports** — spending breakdown charts sent directly in chat
- **MCP tool** — any MCP-compatible AI can query your expense data ("how much did I spend on food this month?")

## Architecture

```
Telegram Message/Photo
        ↓
  FastAPI Webhook
        ↓
  ┌─────────────────┐
  │ Text → NLP Parse │  or  │ Photo → Tesseract OCR │
  └─────────────────┘       └───────────────────────┘
        ↓                           ↓
  Transaction Record (amount, category, date, note)
        ↓
  PostgreSQL
        ↓
  ┌──────────────────────────────────┐
  │ Weekly Report Generator          │
  │ Budget Alert System              │
  │ MCP Tool Interface (FastMCP)     │
  └──────────────────────────────────┘
```

## Tech Stack

| Component | Technology |
|---|---|
| Language | Python 3.11+ |
| Bot Framework | python-telegram-bot |
| Backend | FastAPI |
| OCR | Tesseract |
| Database | PostgreSQL |
| Charts | Matplotlib |
| MCP | FastMCP |
| Deployment | Railway / VPS |

## Setup

```bash
git clone https://github.com/14k5hy4/finance-tracker-bot.git
cd finance-tracker-bot

pip install -r requirements.txt

cp .env.example .env
# Add Telegram bot token, DB connection, API keys

python main.py
```

## Project Status

🚧 **In active development**

- [x] Project structure and design
- [ ] Telegram bot setup + webhook
- [ ] Natural language expense parsing
- [ ] Receipt OCR pipeline
- [ ] PostgreSQL schema + CRUD
- [ ] Budget tracking + alerts
- [ ] Weekly report generation
- [ ] MCP tool integration

## License

MIT
