# Phase 00 — Foundations

**Status: completed.**

**Goal:** just enough math to understand strategies.

## Learn

- Probability & distributions, mean/variance/standard deviation
- Correlation vs. causation, stationarity, autocorrelation
- Prices vs. returns, log returns

## Read

- *Naked Statistics* — Charles Wheelan — **finished** — [Amazon](https://www.amazon.co.uk/s?k=Naked+Statistics+Charles+Wheelan).

## Steps

1. What does "statistically significant" mean, and why doesn't it mean "will keep working"?

A result is statistically significant when a pattern or difference in your data is unlikely to
have happened by random chance alone. It only covers the past, so it doesn't mean the rules will
keep working.

## Milestone

- [x] Explain why a backtest Sharpe ratio can be misleading.

**Sharpe ratio:** return compared with risk. Two strategies both make 10%: small ups and downs →
Sharpe around 1.5, huge ups and downs → around 0.5. A high backtest Sharpe can still come from:

- **Luck:** good results by chance.
- **Overfitting:** the best of many tests may only fit the past.
- **Survivorship bias:** testing only companies that survived.

**Next:** [01-market-mechanics.md](01-market-mechanics.md)
