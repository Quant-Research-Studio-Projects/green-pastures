# Phase 02 — Programming & Data Pipeline

**Status: completed 2026-10-15.**

**Goal:** get a clean, repeatable way to pull price data and hold it somewhere queryable.

Stack and data layout: `architecture.md` in the [knowledge notes](https://github.com/Quant-Research-Studio-Projects/olive-plants).

## Learn

- OHLCV data shape, resampling, handling gaps/splits/dividends
- Stocks trade on weekdays only, crypto every day — the two series won't line up day by day
- Calling a REST API from Kotlin + Spring Boot: auth headers, pagination, rate limits
- Storing history locally (one CSV per ticker) so you're not re-fetching on every run

## Free tools

- Alpaca Market Data API — free stock and crypto bars with the same keys as your paper account. Endpoints and what to watch out for: `alpaca-kraken-api-notes.md` in the [knowledge notes](https://github.com/Quant-Research-Studio-Projects/olive-plants)
- Kotlin + Spring Boot (`RestClient`) — no SDK needed, it's plain REST

## Steps

1. Create Alpaca paper API keys. Keep them in environment variables or a git-ignored `.env` — never in the repo.
2. Build a Kotlin job that pulls daily bars for one stock and one crypto pair and saves one CSV per ticker.
3. Load the CSVs back in Python, to confirm you understand the data shape.
4. Check how far back Alpaca's crypto history goes (Phase 04 needs 5+ years).

## What was built

trade-plumber (Kotlin, private `rod-and-staff` repo) fetches daily bars from Alpaca, page by
page, and keeps one CSV per ticker up to date: only new bars, or a full rewrite after a split
or dividend. One update runs at a time, started by `POST /market-data/updates`.

First real run (2026-10-14): AAPL from 2016 (2,711 bars) and BTC/USD from 2021 (2,113 bars).
The crypto history is long enough for Phase 04, so Kraken isn't needed yet. Python's
`load_bars` reads the same CSVs (2026-10-15).

## Milestone

- [x] A Kotlin job that pulls 2+ years of daily OHLCV for one stock and one crypto pair and stores it as CSV.

**Next:** [03-strategy-families.md](03-strategy-families.md)
