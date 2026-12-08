# Phase 04 — Build the System

**Status: in progress.**

**Goal:** turn the Phase 03 rules into a system: signals, plus a backtest that scores them.

## Learn

- Vectorized vs. event-driven backtesting, and why event-driven avoids look-ahead bias
- Position sizing basics; honest fees + slippage (from Phase 01)
- Reporting: equity curve, drawdown curve, win rate, average win/loss, Sharpe
- Momentum and pairs/cointegration, as contrast: what mean reversion *isn't*
- Machine learning basics: regression and simple neural networks on stock prices

## Read

1. *Python Machine Learning By Example* (4th ed.) — Yuxi (Hayden) Liu — [Amazon](https://www.amazon.co.uk/s?k=Python+Machine+Learning+By+Example+Yuxi+Liu). Read first. General machine learning, not finance: chapters 1, 5 and 6 (stock prices with regression, then neural networks). Notes go in `machine-learning-notes.md` in the [knowledge notes](https://github.com/Quant-Research-Studio-Projects/olive-plants). Any model result stays in-sample until Phase 05 checks it.
2. *Algorithmic Trading: Winning Strategies and Their Rationale* — Ernest Chan — [Amazon](https://www.amazon.co.uk/s?k=Algorithmic+Trading+Ernest+Chan+Winning+Strategies). For the momentum/pairs contrast. Read while building. Notes go in `algorithmic-trading-notes.md` in the [knowledge notes](https://github.com/Quant-Research-Studio-Projects/olive-plants).

## Free tools

- Python (`pandas`): indicators, signals and a bar-by-bar backtest written by hand, which teaches more than a framework. The backtest and the live service (Phase 07) use the same rules.
- `matplotlib` for report charts.
- `vectorbt` (optional, later): fast parameter sweeps once the hand-rolled version works.

## Steps

1. Implement the signal generator from the Phase 03 rules on the Phase 02 data.
2. Build a backtest engine: bar-by-bar, fees/slippage applied, every trade logged.
3. Report: equity curve, drawdown curve, win rate, average win/loss, Sharpe.
4. Run on one stock and one crypto pair, 5+ years (Alpaca's crypto history from 2021 is enough).
5. Sanity-check the equity curve against what you know about the instrument. Suspicious spikes usually mean a bug (look-ahead, data gap, fee error).

## Milestone

- [ ] A backtest report for your mean-reversion system across one stock and
      one crypto pair, 5+ years of data.

**Next:** [05-statistical-validation.md](05-statistical-validation.md)