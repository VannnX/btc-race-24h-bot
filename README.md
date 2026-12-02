[![make.fun](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/VannnX/btc-race-24h-bot/rank.svg)](https://make.fun/btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/VannnX/btc-race-24h-bot/reward.svg)](https://make.fun/btc-race-24h-20261201-1800)

# BTC race bot (24h)

Entry for the [make.fun](https://make.fun/btc-race-24h-20261201-1800) bounty
`btc-race-24h-20261201-1800`: a 24-hour race on 1-minute bars of
Coinbase Wrapped BTC (CBBTC) vs USDC, $1,000 paper start, long only, no
leverage, no shorts.

## Strategy

A slow trend core plus a small scalp that keeps the bot active in flat
markets. The race guardrails here are light (at least 1 trade, max
drawdown ≤ 25%), so the core is tuned for PnL, not for a trade-count
quota. See [BACKTEST.md](BACKTEST.md) for the full numbers.

- **Core (trend):** when the close is above its 60-bar average, buy all
  cash on an EMA(8) cross above EMA(21) — or, if the trend has held 18
  bars with no cross, on the level EMA(8) > EMA(21). Exit the whole
  position on a 1.2% trailing stop from the peak close, on the close
  falling 0.5% under the 60-bar average, or on a 2% loss against cost.
- **Churn: off.** The trim/re-add micro-swings the 4-hour bot needed
  for its 20-trade guardrail cost ~$17 on this dev window and bought
  nothing here, so they are disabled (`CHURN = False`).
- **Scalp (flat only):** when flat, buy $100 on an EMA(3) cross above
  EMA(8) and sell on +0.12%, −0.10%, after 6 bars, or on EMA(3)
  crossing back under EMA(8).

## Results (dev window, 1,440 bars)

Official kit grade (`grade-local --driver process`):

- **Net PnL +$28.19** on $1,000 start — passes the dev gate (PnL > $0)
- **37 trades**, max drawdown **1.94%** (guardrail ≤ 25%)
- Fees $3.00; 0 rejected orders; deterministic — the regrade
  reproduced the action log byte for byte.

Cold-start 240-bar blocks (the closest proxy for a short window):
3–25 trades per block (guardrail needs ≥ 1), PnL −$11.39 to +$4.62
per block — the bot needs a sustained trend to profit and loses a few
dollars in short choppy windows. Full details and risks in
[BACKTEST.md](BACKTEST.md).

## Running it

Python 3.13, standard library only. The kit shim is vendored
byte-identical under `vendor/`; `main.py` is the entrypoint and runs
as `python3 -P -s /bot/main.py` with `PYTHONHASHSEED=0`. No network,
no wall clock, no randomness, no files outside the repository.

## Files

- `main.py` — the bot
- `vendor/makefun_bars.py` — the kit shim, byte-identical to the kit's `sdk/`
- `BACKTEST.md` — strategy, parameters, dev results, risks
- `LICENSE` — MIT
- `.makefun/owner.json` — claim file naming the owner's Solana wallet
