# n8n AI Automation Workflows (VoiceOps)

Local Docker Compose setup and sanitized n8n workflow blueprints, including **VoiceOps** and a shared **Global Error Handler**.

## Included Workflows

- [`workflows/voiceops.json`](workflows/voiceops.json) — Telegram voice and text executive assistant that transcribes audio (via Google Gemini), extracts multiple intents with a structured output parser, and routes actions into **Notion** (tasks), **Google Sheets** (content ideas + contact email lookups), and **Gmail** (ready-to-send drafts), then replies in Telegram with a summary.
- [`workflows/global-error-handler.json`](workflows/global-error-handler.json) — Shared error workflow that sends an immediate Telegram alert whenever any linked workflow fails.

## Setup

1. Copy `.env.example` to `.env` and fill in your own IDs and webhook URL:
   ```bash
   cp .env.example .env
   ```
2. Start n8n locally:
   ```bash
   docker compose up -d
   ```
3. Open `http://localhost:5678`, import both JSON files from `workflows/`, and connect your own credentials (Telegram Bot API, Google Gemini API, Notion API, Google Sheets OAuth2, and Gmail OAuth2).
4. In **VoiceOps → Settings → Error Workflow**, link `[00] Shared - Global Error Handler`.
