# BTC race bot v2 — improvement notes (`btc-race-24h-20261201-1800`)

Improved version of the submitted entry (commit `f6976f16`, submission
`01a23420`). Same strategy (slow trend core, churn off, flat-only
scalp), only one parameter changed. **Do not submit this directly —
the parent resubmits it (new repo/commit) before the deadline
Thu 3 Dec 2026 01:00 WIB, only if it decides this marginal gain is
worth it (see the verdict).**

## What changed

| Parameter | Submitted | v2 | Why |
|---|---|---|---|
| `SCALP_MAX_HOLD` | 6 | **12** | A longer hold lets scalps ride to their +0.12% take-profit instead of being cut at the 6-bar timeout (often a small loss). Holds of 12–24 bars are identical (the TP/SL/cross-back fires first), so 12 is a plateau, not a fit. |

Nothing else changed. Churn stays off, LEVEL_BARS stays 18, all
exits unchanged. Same determinism.

## Results

Two independent 1,440-bar windows were used, because the 24h race is
itself a full 1,440-bar window and the dev window is only one sample:
- **In-sample:** the competition's own dev bars (58,778 → 60,463).
- **Out-of-sample:** the 4h competition's dev bars (59,207 → 60,926),
  a different 1,440-bar window of the same symbol.

| | Submitted | v2 |
|---|---|---|
| Dev PnL, in-sample (24h bars) | +$28.19 | +$28.08 |
| Dev PnL, out-of-sample (4h bars) | +$24.54 | **+$25.04** |
| Two-window average dev PnL | +$26.36 | **+$26.56** |
| Cold-block sum, in-sample | −$24.45 | **−$22.03** |
| Cold-block sum, out-of-sample | −$24.78 | **−$22.31** |
| Trades / maxDD (in-sample) | 37 / 1.94% | 37 / 1.94% |
| Fees (in-sample) | $3.00 | $3.00 |

## Official grade (kit `grade-local --driver process --worktree`)

- **Net PnL +$28.083 USDC**, 37 trades, win rate 10.5%, max drawdown
  1.94%, exposure 81.4%, Sharpe 0.032, 0 rejected orders.
- Fees $3.00; at 2× fees net PnL +$25.07.
- Guardrails met (trades ok, symbols ok, drawdown ok). Eligible: ranked yes.
- Passes the dev gate (PnL > $0) with a wide margin.

## What was tried and did NOT beat the submitted version

Five grids (grids 1–4 by the earlier builder, plus a new round 5 here)
covered LEVEL_BARS 15–30, TREND_BARS 30–120, CORE_TRAIL 0.005–0.03,
CORE_STOP, TREND_BREAK 0.985–0.999, core EMA spans 5/13–12/26,
churn on/off, scalp TP/SL/hold/USD, exit cooldown, profit trail and
EMA-cross-back exit. The submitted LEVEL_BARS=18 / churn-off config
is the best on in-sample dev PnL; the only change that is better
out-of-sample without giving up in-sample PnL is SCALP_MAX_HOLD=12.
Notably:
- SCALP_TP=0.002 looked +$0.09 better in-sample but was −$0.04
  out-of-sample — noise, rejected.
- TREND_BARS=30 (with LEVEL 25) had a much better cold-block sum
  (−$10.61 vs −$24.45) but gave up $5.88 of in-sample dev PnL and was
  also worse out-of-sample (+$21.67 vs +$24.54) — rejected; cold
  240-bar blocks are not the 24h race shape.
- Larger scalp sizes ($150/$200) were worse on both windows.

## Judge's verdict (as the make.fun judge)

**Marginal — optional resubmission, not a clear win.** The v2 is
slightly but consistently better where it matters for the unseen race
window: +$0.50 on the out-of-sample 1,440-bar window, +$2.44 on the
average cold-block sum, and essentially tied in-sample (−$0.11, well
within noise). It is a robustness improvement, not a PnL breakthrough.
The 24h bot was already near-optimal; five grids found nothing that
beats it by more than a few cents on dev PnL.

If the parent is already resubmitting the 4h v2 (a clear 2.5× win),
adding this one-parameter 24h change is low-risk and slightly
positive in expectation. If the parent would rather not spend a
resubmission on a ~$0.20 average gain, keeping the submitted version
is also fine — the difference is small either way. Honest caveat: a
~$0.20 average gain across two windows does not guarantee a gain on
the one specific race window.
