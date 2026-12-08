# Phase 05 — Statistical Validation

**Goal:** find out if the system really works or only fits the past. This phase is never skipped.

## Learn

- In-sample vs. out-of-sample, walk-forward optimization
- Monte Carlo resampling of trades for a range of plausible outcomes
- Multiple-testing bias: the more parameter combinations you try, the less you trust the best one

## Read

- *Evidence-Based Technical Analysis* — David Aronson — [Amazon](https://www.amazon.co.uk/s?k=Evidence-Based+Technical+Analysis+David+Aronson). Dense: read it alongside the Phase 04 build. The back half (data-mining bias, out-of-sample testing) matters most.

## Free tools

- Python: the Phase 04 backtest runs the walk-forward (re-tune, test, roll forward); `numpy`/`scipy` do the Monte Carlo and significance tests.

## Steps

1. Split the data: in-sample (e.g. first 70%), out-of-sample (last 30%). Tune only on in-sample.
2. Run the tuned system out-of-sample. A big drop in results out-of-sample means overfitting.
3. Walk-forward loop: tune on a rolling window, test on the next unseen window, roll forward.
4. Run Monte Carlo: build many random trade lists from your trades, where the same trade can come up twice. This gives a range of results instead of one.

## Milestone

- [ ] Your system survives a walk-forward test on data it never saw during
      design, without a big drop in results.

**Next:** [06-risk-position-sizing.md](06-risk-position-sizing.md)
