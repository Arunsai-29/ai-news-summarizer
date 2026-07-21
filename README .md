# 📰 AI News Summarizer

An automated news aggregation and summarization pipeline built in **n8n** that fetches AI and tech news from multiple sources daily, summarizes it with **Google Gemini**, and delivers a categorized digest via **Gmail** — fully hands-off after setup.

## What it does

1. **Scheduled trigger** — runs automatically every day at 10 AM
2. **Multi-source aggregation** — pulls the latest articles from two RSS feeds in parallel:
   - [The Hacker News](https://feeds.feedburner.com/TheHackersNews) (security/tech)
   - [TechCrunch](http://techcrunch.com/feed/) (broader tech news)
3. **Merge + Aggregate** — combines both feeds into a single dataset
4. **Summarization (Gemini)** — a carefully structured prompt instructs Gemini to organize the digest by category, outputting up to 3 AI-related headlines and up to 3 broader tech headlines, each with a 1–2 sentence summary — using only the fetched content, no invented details
5. **Delivery** — the formatted digest is emailed automatically via Gmail every morning

## Why I built it

I wanted a zero-effort way to stay current on AI and tech news without manually scanning multiple sites — and to practice designing a **multi-source RSS aggregation pipeline** with reliable, categorized LLM summarization rather than a single-feed setup.

## Architecture

```
Schedule Trigger (daily, 10 AM)
   ├─ RSS Read: The Hacker News  ─┐
   └─ RSS Read: TechCrunch       ─┴─ Merge → Aggregate
                                        → Gemini (categorized summarization)
                                        → Gmail (daily digest delivery)
```

## Tech Stack
- **n8n** — workflow orchestration & scheduling
- **Google Gemini API** — extractive + abstractive summarization, categorization
- **RSS** — multi-source news ingestion (Hacker News, TechCrunch)
- **Gmail API** — automated daily delivery

## Key challenge solved
Getting Gemini to reliably separate and cap output into distinct categories (AI news vs. broader tech news, max 3 items each) required an explicit, tightly structured prompt template rather than open-ended summarization — otherwise output length and formatting varied run to run.

## Try it yourself
1. Import `workflow.json` into your own n8n instance
2. Connect your Google Gemini API credentials and Gmail OAuth credentials
3. Update the Gmail "Send a message" node with your own recipient email (currently a placeholder)
4. Optionally swap in your own RSS feed URLs
5. Activate the workflow — it will run automatically on the daily schedule

## Files
- `workflow.json` — exported n8n workflow (recipient email redacted — swap in your own)

---
*Part of a series of agentic AI automation projects — see my [GitHub profile](https://github.com/Arunsai-29) for more.*
