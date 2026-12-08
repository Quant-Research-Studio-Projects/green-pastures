# Phase 01 — Market Mechanics

**Status: completed 2026-09-25.**

**Goal:** understand what happens when an order is placed, on stock and crypto venues.

## Learn

- Order types (market/limit/stop), bid-ask spread, slippage
- Stocks vs. crypto: trading hours, settlement, custody, fees, 24/7 liquidity gaps
- Why fees and slippage make live results worse than the backtest

## Read

- *Quantitative Trading* — Ernest Chan, chapters 1–3 — **finished** — [Amazon](https://www.amazon.co.uk/s?k=Quantitative+Trading+Ernest+Chan).

## Free tools

- [Alpaca API docs](https://docs.alpaca.markets/) (stocks and crypto): they teach the mechanics. Summary: `alpaca-kraken-api-notes.md` in the [knowledge notes](https://github.com/Quant-Research-Studio-Projects/olive-plants).
- Kraken (crypto) is parked until Alpaca is solid. Its notes are in the same file.

## Steps

1. Read Chan, then the Alpaca docs (order types, fees, rate limits).
2. Compare stocks vs. crypto on hours, settlement, fees, liquidity → `stocks-vs-crypto-notes.md` in the [knowledge notes](https://github.com/Quant-Research-Studio-Projects/olive-plants)

## Milestone

- [x] You can list three ways a live strategy underperforms its backtest, and why.
  Answer: `backtesting-notes.md` (last section) in the [knowledge notes](https://github.com/Quant-Research-Studio-Projects/olive-plants).

**Next:** [02-programming-data-pipeline.md](02-programming-data-pipeline.md)
