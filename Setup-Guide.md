# Setup Guide

## Prerequisites

- Node.js 22+
- pnpm
- A PostgreSQL database (recommended: [Neon](https://neon.tech) free tier)

## 1. Install Dependencies

```bash
git clone https://github.com/DamengRandom/oh-my-workers.git
cd oh-my-workers
pnpm install
```

## 2. Configure Environment Variables

```bash
cp .env.example .env
```

Fill in your `.env`:

```env
# AI
ANTHROPIC_API_KEY=              # from console.anthropic.com

# GitHub
GITHUB_TOKEN=                   # github.com/settings/tokens (read:user, repo scopes)
TARGET_GITHUB_USERNAME=         # your GitHub username

# Database
DATABASE_URL=postgresql://...   # Neon connection string
COMPANY_DB_URL=postgresql://... # Company DB for cleanup

# News (Tavily)
TAVILY_API_KEY=                 # from app.tavily.com (free: 1000 searches/month)

# Telegram
TELEGRAM_BOT_TOKEN=             # @BotFather on Telegram → /newbot
TELEGRAM_CHAT_ID=               # message @userinfobot to get your chat ID

# Email (optional, for KPI reports)
GMAIL_USER=your@gmail.com
GMAIL_APP_PASSWORD=             # Google Account → Security → 2FA → App Passwords
```

### Getting API Keys

| Key | Where to get it |
|-----|----------------|
| `ANTHROPIC_API_KEY` | [console.anthropic.com](https://console.anthropic.com) |
| `TAVILY_API_KEY` | [app.tavily.com](https://app.tavily.com) — sign up, free tier gives 1000 searches/month |
| `GITHUB_TOKEN` | [github.com/settings/tokens](https://github.com/settings/tokens) — select `read:user` and `repo` scopes |
| `TELEGRAM_BOT_TOKEN` | Message [@BotFather](https://t.me/BotFather) on Telegram → `/newbot` |
| `TELEGRAM_CHAT_ID` | Message [@userinfobot](https://t.me/userinfobot) on Telegram — then start your bot first |
| `GMAIL_APP_PASSWORD` | Google Account → Security → 2-Step Verification → App Passwords (16-char code) |

### Neon Database Tips

- Remove `&channel_binding=require` from Neon connection URLs — the `pg` library doesn't support it
- Make sure the URL includes `?sslmode=require`

## 3. Initialize Database

```bash
pnpm run setup
```

This creates all tables (`kpi`, `diary`, `cleanup_log`, `ai_news`) if they don't exist.

## 4. Test

```bash
pnpm news     # test AI news pipeline → check Telegram
pnpm start    # test KPI pipeline (interactive)
```

## 5. Deploy via GitHub Actions

See [GitHub Actions](GitHub-Actions) for automated deployment setup.
