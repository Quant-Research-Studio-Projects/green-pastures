# Phase 08 — Infrastructure

**Goal:** the system runs on its own and sends an alert when something breaks. Runs alongside Phase 07.

## Learn

- Scheduled runs (cron / Spring Boot job) instead of manual scripts
- Logging and alerts when a data feed drops or an order fails
- Keeping the backtest and live rules from drifting apart

## Tools

- AWS with Terraform: a small EC2 server or Lambda, Postgres for trades and data, CloudWatch alerts.

## Steps

1. Move the Phase 07 app to a scheduled job (Spring `@Scheduled`, cron, …). Deploy the Python service next to it.
2. Log every run: data fetched, signals, orders, errors.
3. Alert on failures (feed down, order rejected, unhandled exception). An email/Slack webhook is enough.
4. One source of truth for strategy parameters (e.g. a shared config file), so backtest and live can't diverge.

## Milestone

- [ ] The system runs on a schedule with no manual work and sends an alert
      when something fails.

**Next:** [09-specialize.md](09-specialize.md)
