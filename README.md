# Envanter Tahmin Platformu

Multi-SKU sales forecasting + automated purchase-order recommendation system, built as a Computer Science graduation thesis for a Motul-style oil distributor. Started as a demand-forecasting notebook, ended up as a production microservice stack — Rust API, Python forecasting workers, React dashboard, Postgres, deployed via Helm.

**Full engineering writeup:** [`docs/PROJECT_OVERVIEW_TR.md`](docs/PROJECT_OVERVIEW_TR.md) · **Thesis narrative (Turkish):** [`proje_ozeti.md`](proje_ozeti.md)

## The problem

Given monthly `(sku, date, sales, orders, stock)` history and a per-SKU policy file (MOQ, lot size, service-level target), answer two questions per SKU:
1. How much will it sell over the next 3–6 months, with 80%/95% prediction intervals?
2. How many units should be ordered right now, respecting MOQ/lot constraints?

The core difficulty is **censored demand**: a SKU that sold zero units last month might have had real demand it just couldn't fill because it was out of stock. Naive forecasting reads that as "no demand" and never reorders. The model treats stock and incoming orders as exogenous regressors specifically to recover that signal, plus fast paths for dead SKUs (no sales in 12 months) and intermittent/zero-heavy series (Croston/SBA/TSB).

## Forecasting core

- **Exogenous variables** (future stock/orders): ensemble of Prophet, SARIMA, ETS, and carry-forward
- **Target (sales)**: Random Forest + XGBoost, blended via NNLS stacking
- **Sparse SKUs**: intermittent-demand models (Croston, SBA, TSB) with automatic override when zero-ratio is high
- **Uncertainty**: bootstrapped, calibrated 80%/95% prediction intervals
- **Order sizing**: MOQ/lot-constrained recommendation layer (OMS) on top of the forecast
- **Drift protection**: validation MAE is checked against a cached baseline before reusing a "warm" model — falls back to a full cold refit if it's drifted more than 20%

Latest full pipeline run: 21 SKUs, avg MAE 766, 17 flagged for reorder.

## Stack

| Layer | Tech |
|---|---|
| Controller (API, job queue, dispatch) | Rust, `actix-web`, `sqlx`, `tokio` |
| Forecast workers | Python, `FastAPI`, `scikit-learn`, `xgboost`, `prophet`, `statsmodels` |
| Dashboard | React, TypeScript, TanStack Query/Table, Recharts, Tailwind |
| Data | PostgreSQL |
| Ops | Grafana dashboards, Helm chart, k8s CronJob for scheduled runs |

## Repo map

- `services/worker/` — forecasting pipeline: feature engineering, model selection (probe→escalate), stacking, OMS policy
- `controller/` — Rust API + orchestrator (drift gating, cold/warm run dispatch, job queue)
- `dashboard/` — SKU-level forecast explorer, run history, order cart
- `notebooks/` — the actual thesis progression, EDA → single-SKU baselines → multi-model ensembles → the production pipeline (`notebooks/archive/` keeps every iteration for the record)
- `deploy/` — Helm chart, Grafana dashboards, k8s manifests
- `tests/` — pytest suite covering feature builds, model selection, stacking, and the cold-start pipeline end-to-end
