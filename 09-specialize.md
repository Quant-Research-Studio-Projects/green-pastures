# Phase 09 — Specialize

**Goal:** grow past the first system: other styles, timeframes and markets. Open-ended work.

## Learn

- A small portfolio of uncorrelated strategies instead of one system
- Other timeframes, asset classes or strategy families (momentum, pairs/cointegration)
- ML as another signal source. The same Phase 05 checks apply: a model that backtests well can still be overfit.
- Kraken as a second crypto venue (more coins, deeper book): `alpaca-kraken-api-notes.md` in the [knowledge notes](https://github.com/Quant-Research-Studio-Projects/olive-plants)
- The maths behind the models: linear algebra, calculus, probability

## Read

1. *Mathematics of Machine Learning* — Tivadar Danka — [Amazon](https://www.amazon.co.uk/dp/1837027870). The maths the next book leans on. Pick the chapters you need.
2. *Machine Learning for Trading* (3rd ed.) — Stefan Jansen — [Amazon](https://www.amazon.co.uk/s?k=Machine+Learning+for+Trading+Stefan+Jansen). Trading strategies with ML in Python, from research to live. 826 pages: pick the chapters when we get here.

## Steps

1. Pick a second family (momentum or pairs/cointegration are the natural next step).
2. Build and validate it like Phases 03–05.
3. Check return correlation between the two: the point is that they fail at different times.
4. Run both; compare the combined equity curve to each alone.
5. Optional: rebuild the regression and neural network from Liu's chapters 5 and 6 (Phase 04), then put them through the Phase 05 checks before trusting them.

## Milestone

- [ ] A second, uncorrelated strategy running alongside the first: the real
      test that the first one wasn't luck.

**See also:** [signals.md](signals.md)
