# AI News Pipeline

## Overview

Every morning at 8am Sydney time, the AI News pipeline searches for the latest AI-related news in the TypeScript/JavaScript/Node.js ecosystem, curates the top stories, sends a formatted digest via Telegram, and saves the articles to the database.

## Pipeline Flow

```
newsSearchAgent (Tavily search)
    ↓ raw articles
newsCuratorAgent (LLM ranks & summarizes)
    ↓ curated articles
newsTelegramAgent (formatted message)
    ↓
saveAiNews() (PostgreSQL)
```

## Step-by-Step

### Step 1: Search

The `newsSearchAgent` calls the Tavily API with:

| Parameter | Value | Why |
|-----------|-------|-----|
| `topic` | `"news"` | Uses Tavily's news-specific search agent |
| `maxResults` | `5` | Enough to curate from |
| `timeRange` | `"day"` | Only last 24 hours |
| `searchDepth` | `"advanced"` | More relevant results |

The search query is focused on AI + TypeScript/JavaScript/Node.js ecosystem news.

### Step 2: Curate

The `newsCuratorAgent` receives raw search results and uses Claude to:

- Select the top 3-5 most relevant articles
- Write a 1-2 sentence summary for each explaining **why it matters**
- Rank by relevance to TS/JS developers
- Deduplicate overlapping stories
- Filter out generic AI news that doesn't touch the JS/TS ecosystem

### Step 3: Send via Telegram

The `newsTelegramAgent` formats the curated articles into a Telegram message with:

- Numbered emoji headers (1️⃣, 2️⃣, 3️⃣, ...)
- Bold article titles
- Italic summaries
- Clickable "Read more" links
- Visual separators

Example output:

```
☀️ Good Morning! Daily AI Dev Digest
📅 2026-04-07  ·  TS / JS / Node.js

━━━━━━━━━━━━━━━━━━━━━━

1️⃣ LangChain.js v1.3 Released
New streaming API reduces memory usage by 40%
🔗 Read more

2️⃣ Vercel AI SDK 5.0 with TypeScript-First Design
Full type inference for tool calls and structured outputs
🔗 Read more

━━━━━━━━━━━━━━━━━━━━━━
📊 2 stories  ·  Powered by Tavily
```

### Step 4: Save to Database

Each curated article is saved to the `ai_news` table with title, URL, summary, sent status, and timestamps.

## Configuration

| Environment Variable | Description |
|---------------------|-------------|
| `TAVILY_API_KEY` | Free tier: 1000 searches/month at [app.tavily.com](https://app.tavily.com) |
| `TELEGRAM_BOT_TOKEN` | From @BotFather on Telegram |
| `TELEGRAM_CHAT_ID` | From @userinfobot on Telegram |
| `DATABASE_URL` | PostgreSQL (Neon) connection string |

## Running Manually

```bash
pnpm news
```

## Future: Vector Search

The raw article data (title, URL, summary) is stored as plain PostgreSQL rows. In the future, these can be:

1. Exported and imported into a vector database
2. Enhanced with embeddings via `pgvector` on Neon
3. Used for semantic search across historical news
