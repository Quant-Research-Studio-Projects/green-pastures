# Phase 03 — Strategy Families

**Status: in progress (started 2026-11-21).**

**Goal:** understand mean reversion well enough to explain why it works, and when it stops working. Then learn to read a company's fundamentals.

## Learn

- Z-score of price vs. moving average, Bollinger Bands, RSI(2) reversion (Larry Connors)
- Regimes: mean reversion works in ranging markets, fails badly in strong trends
- Fundamentals: financial statements and valuation
- Statistics refresh: sampling, hypothesis tests, the bootstrap, regression

## Read (1 hr/day, one notes file per book)

1. *Mean Reversion Trading Systems* — Howard Bandy — [Amazon](https://www.amazon.co.uk/s?k=Mean+Reversion+Trading+Systems+Howard+Bandy). Read first: it's the base of the system. Read it for the design and testing ideas. Its AmiBroker AFL formulas are rebuilt in Python. Done 2026-12-10.
2. *Advanced Stocks Analysis – A Fundamentalist Approach* — Luciano Storelli — [Amazon](https://www.amazon.co.uk/dp/B0C5YQLBZ5). Fundamental analysis (financial statements, valuation), not quant. Notes go in `fundamentals-notes.md` in the [knowledge notes](https://github.com/Quant-Research-Studio-Projects/olive-plants).
3. *Statistics for Data Science and Analytics* — Peter C. Bruce and others — [Amazon](https://www.amazon.co.uk/s?k=Statistics+for+Data+Science+and+Analytics+Peter+Bruce). Read alongside Storelli. It gets the statistics ready for Phases 04 and 05. Notes go in `statistics-notes.md` in the [knowledge notes](https://github.com/Quant-Research-Studio-Projects/olive-plants).

## Free tools

- Python (`pandas`) in `data-analysis`, on the Phase 02 CSVs: indicators like the z-score or RSI(2) on real data.

## Steps

1. Pick your entry/exit rules (e.g. z-score of price vs. 20-day mean; exit at the mean or a stop-loss).
2. Write the one-pager: a "My strategy" section at the end of the Bandy notes (`mean-reversion-notes.md` in the [knowledge notes](https://github.com/Quant-Research-Studio-Projects/olive-plants)).
3. Read Storelli, with the statistics book next to it.

## Milestone

- [ ] A written one-pager: your strategy's entry rule, exit rule, and the
      market condition (ranging vs. trending) it depends on.

**Next:** [04-build-the-system.md](04-build-the-system.md)
