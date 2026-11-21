# VIX and Panic Regime (`vix_panic_regime`)

## What VIX is

**VIX** (the **CBOE Volatility Index**, ticker `^VIX`) is the stock market's **"fear gauge."**

- It measures the market's expectation of **30-day annualized volatility** for the **S&P 500**, calculated from S&P 500 index option prices.
- Values represent **annualized percentage points**:

| VIX range | Market regime |
| --- | --- |
| `< 20` | Calm, low-volatility market |
| `20 – 30` | Elevated uncertainty / choppy market |
| `> 30` | High stress / panic regime (sharp selloffs, wide swings, macro shocks) |

---

## How Forseti uses VIX

VIX is a **market-wide** input (not per-ticker). Forseti ingests daily `^VIX` closes via `yfinance` (`app.ingestion.run --source vix` / `forseti-daily-refresh`) and applies them in **two** deterministic rules:

1. **Hard Veto (`VIX > 30` — `vix_panic_regime`):**
   - Immediately blocks all `trade` and `watchlist` outcomes across the entire universe.
   - Every ticker resolves to `no_trade` with `confidence: 0.0` and `null` risk levels (`entry_range`, `stop_loss`, `take_profit`, `position_size_eur`).
   - Because agents are **downgrade-only** (ADR 008), no agent can override a `vix_panic_regime` veto.
2. **Checklist Scoring (`VIX < 25`):**
   - Awards **`+1` point** (out of 11) in the deterministic checklist when overall market volatility is calm.

---

## Why `/screening` can show all `no_trade`

Because `^VIX` is shared across all 35 active tickers, whenever the latest ingested `^VIX` close exceeds `30`, `GET /screening` will return `trade: 0`, `watchlist: 0`, and `no_trade: 35` with `rule_id: "vix_panic_regime"`. This is intentional capital-preservation behavior, not an ingestion or API failure.
