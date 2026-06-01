# Pulse

*A simpler way to look at a stock.*

Open Nordnet or any broker and you get a wall of numbers with no idea what they mean. Pulse takes the same live market data and explains it in plain language, so a beginner can actually understand what is going on. It tells you what is happening, not what to buy.

**▶ Live showcase:** https://jaco1103.github.io/pulse-showcase/

## What it does

Search any stock and Pulse returns a report written like an article, not a terminal:

- **Plain-language price read** - where the price sits in its 52-week range, and what that means.
- **Jargon, translated** - P/E shown as "~37 years of current earnings", margins as "keeps 74 cents of every dollar", analyst ratings rewritten with the likely reason why.
- **Both sides, in one breath** - what needs to go right for the stock, and what could break it.
- **A clear stance** - it does not tell you what to buy. It helps you understand, so you can decide for yourself.

## About this showcase

A slide-deck presentation with the real tool working inside it. The "See it work" slide is a live browser window: tap a sample company (Apple, NVIDIA, Tesla, Microsoft) for an instant report, or type any ticker to pull **live data straight from the deployed engine**. It reuses the real app's report-rendering code.

## Built with

Static frontend (HTML/CSS/JS) · **FastAPI** (Python) on Render · live market data from **Finnhub** · plain-language analysis from **Claude** · report caching in **Supabase (Postgres)**.

---

Not financial advice. A tool for understanding.
