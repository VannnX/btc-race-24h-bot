# Backtest — BTC race bot, 24h (`btc-race-24h-20261201-1800`)

Adapted from the 4-hour race bot (`btc-race-4h-20261201-1000`, dev
PnL +$7.62). The 24-hour race changes what matters: its guardrails
are **at least 1 trade** and max drawdown ≤ 25% (not 20 trades), so the
strategy is tuned for PnL, not for a trade-count quota.

## Strategy

| Piece | Rule |
|---|---|
| Core entry | Close > SMA(60) and EMA(8) crosses above EMA(21); or, if the trend has held 18 consecutive bars with no cross, on the level EMA(8) > EMA(21). Buy all cash. |
| Core exits | Sell all on a 1.2% trailing stop from the peak close, on close < SMA(60) × 0.995, or on a 2% loss against position cost. |
| Churn | **Off** (`CHURN = False`). The trim/re-add micro-swings the 4h bot needed for its 20-trade guardrail cost ~$17 on this dev window and bought nothing here. |
| Scalp (flat only) | Buy $100 on an EMA(3) cross above EMA(8); sell on +0.12%, −0.10%, after 6 bars, or on EMA(3) crossing back under EMA(8). Keeps the bot trading in flat markets. |
| Limits | Long only, 1 open position, ≤ 1 order per reply, `max_slippage_bps` 100, min notional $100. Deterministic: float64 on closes only, no clock/random/env/network/files outside the repo. |

## Dev window (1,440 1-min bars, CBBTC 58,778 → 60,463, +2.87%)

Steadier rise than the 4h window: +0.28% / +0.71% / +1.74% / +0.87% /
−0.54% / −0.13% per 240-bar block, with an early dip to 57,832 (−1.6%)
and a peak of 61,401.

### Official kit grade

`node cli/makefun.mjs grade-local --kit <kit> --bot <entry> --driver process`
(run 2 Dec 2026; Python 3.13.18 from a standalone build in
`~/workspace/tools/py313`, since the VM only ships Python 3.12 — the
server grades in its pinned python3.13 image):

- **Net PnL +$28.190 USDC** on $1,000 start → **passes the dev gate (PnL > $0) with a wide margin**
- **37 trades**, win rate 10.5%, max drawdown **1.94%** (guardrail ≤ 25%)
- Exposure 81.3%, Sharpe 0.033, **0 rejected orders**
- Fees **$3.00**; at 2× fees net PnL would still be **+$25.17**
- Guardrails met (trades ok, symbols ok, drawdown ok); eligible: ranked yes
- Deterministic: two full grade runs gave the same score and the same
  `action_log_sha256 04d10360f1e6aeb02d119269136e4dd116ef5702bfb0a724e23ad169fd82951d`
  (L1 regrade reproduced byte for byte both times)
- `result_sha256` moves with the worktree contents (the final grade run
  gave 63299dab…; a later doc edit moves it again). The score's stable
  identity is the `action_log_sha256` above. It will also differ on the
  server, which runs Node 26.13.1 vs this machine's 24.22.1; that moves
  the hash, not the score.

### Independent simulator cross-check

A second, independently written simulator driving the real `main.py`
through the vendored `makefun_bars` shim, with the harness fill logic
(next-bar-open fills, 4 bps fee, 2 bps slippage, constant-product
impact vs `o_depth`, $100 min buy, max-slippage and decision checks,
final flatten at the last close) reproduced from the kit's harness
source, gives the same result to the micro-USDC: **+$28.189973,
37 trades, fees $2.998715, maxDD 1.9428%, win rate 10.5263%**.

### Split blocks (continuous run, equity change per 240 bars)

| Block | Price move | Bot PnL |
|---|---|---|
| 0 (0–239) | +0.28% | +$6.61 |
| 1 (240–479) | +0.71% | +$7.29 |
| 2 (480–719) | +1.74% | +$17.44 |
| 3 (720–959) | +0.87% | +$9.11 |
| 4 (960–1199) | −0.54% | −$3.66 |
| 5 (1200–1439) | −0.13% | −$6.76 |

The core makes its money in the rising middle (blocks 0–3: +$40.45)
and gives back $10.42 in the topping tail (blocks 4–5), where it rides
the top down to the SMA exit and re-enters bounces. The PnL is
concentrated: only 2 of 19 round trips win; the wins are the long
trend rides, the losses are small mistimed entries and scalp bleed.

## Race-window estimate (cold-start 240-bar blocks)

The race is a single 1,440-bar window starting cold (no warmup,
indicators seed from race bars only). The full dev run is itself a
1,440-bar cold start (+$28.19), which is the best proxy. For
completeness, the same bot on each dev 240-bar block as a fresh
$1,000 cold start:

| Block (bars) | Price move | PnL | Trades | Fees | MaxDD |
|---|---|---|---|---|---|
| 0 (0–239) | +0.28% | +$4.62 | 25 | $1.76 | 0.54% |
| 1 (240–479) | +0.71% | −$8.35 | 3 | $0.88 | 0.86% |
| 2 (480–719) | +1.74% | −$6.14 | 9 | $1.12 | 0.65% |
| 3 (720–959) | +0.87% | −$1.63 | 23 | $1.68 | 0.64% |
| 4 (960–1199) | −0.54% | −$1.56 | 22 | $0.88 | 0.16% |
| 5 (1200–1439) | −0.13% | −$11.39 | 9 | $1.12 | 1.21% |
| **Sum / min** | | **−$24.45** | **min 3** | | **max 1.21%** |

- **Trade count: 3–25 per block — above the 1-trade guardrail in
  every block, and maxDD ≤ 1.21% everywhere (guardrail ≤ 25%).**
- The blocks lose money even in rising ones: in 240 bars the first
  ~60 seed the 60-bar trend filter, the core enters late, and the
  block ends (flatten) before the trend pays. Over 1,440 bars these
  effects dilute — that is why the full run is +$28.19 while the
  blocks sum to −$24.45.
- Expected race PnL depends on regime: a sustained trend like dev's
  middle pays roughly +$25–40; a flat/down 24h window likely ends a
  few dollars down (scalp bleed ~$2–4 plus one or two mistimed core
  entries). Places are paid by rank whatever the sign, so a small
  loss can still place if most entries lose more.

## Why this variant

Tuned on the faithful simulator (validated to the micro-USDC against
the official grade), full dev + cold blocks:

| Variant | Dev PnL | Cold-block sum | Cold min trades |
|---|---|---|---|
| 4h bot as-is (churn on, level 30) | −$3.83 | −$31.53 | 22 |
| Churn off, level 30 | +$12.87 | −$28.33 | 3 |
| Churn off, level 25 | +$24.92 | −$23.26 | 3 |
| Churn off, level 20 | +$25.70 | −$25.70 | 3 |
| **Chosen: churn off, level 18** | **+$28.19** | **−$24.45** | **3** |
| Churn off, level 17 | +$27.62 | −$33.48 | 3 |
| Churn off, level 16 | +$26.87 | −$31.91 | 3 |
| Churn off, level 18 + TREND_BARS 30 | +$22.31 | −$9.45 | 3 |
| Churn off, level 25 + TREND 30 + SCALP_SL 0.002 | +$25.95 | −$9.85 | 3 |
| Churn off, level 18 + SCALP_TP 0.002 | +$28.28 | −$24.79 | 3 |

LEVEL_BARS 16–25 is a broad plateau (all +$24.92 to +$28.19), so 18 is
not a knife-edge fit. The TREND_BARS 30 variants have a better
cold-block sum but a lower full-dev PnL; the full 1,440-bar run is
the race's shape, so dev PnL decides.

## What was tried and rejected

- **Churn (trim $120 / re-add $100)**: −$16.70 on dev vs churn off.
  Light churn (0.20% bounce trigger, or $300 trims) still costs
  $13–25 vs off. The 4h race needed it for 20 trades; the 24h race
  needs 1.
- **EMA cross-back exit** (sell when EMA(8) crosses back under
  EMA(21)): −$33.00 — whipsaws badly, 138 trades, $14.78 fees.
- **Profit-protecting trailing stop** (0.4–0.6% once +1% in profit):
  +$13.08 to +$14.69 — exits the trend rides too early.
- **Exit cooldown after a core exit** (30–240 bars): no effect at
  30–60 bars, slightly worse at 120–240. The tail loss is the core
  riding the top down, not re-entries.
- **Tighter SMA exit** (0.997, 0.999): +$7.72 / −$35.29 — exits too
  early and whipsaws. **Looser** (0.99, 0.985): +$10.17 / −$7.06 —
  gives back more of the top.
- **Faster core EMAs** (5/13): +$5.61; slower (12/26): +$19.76.
  Both worse than 8/21.
- **Tighter trailing stop** (0.5%): −$30.86. Wider (2–3%): identical
  to 1.2% — the SMA exit fires first, so the trail rarely binds.
- **Scalp TP 0.20% / SL 0.20% / hold 3 or 12 bars**: within $0.15 of
  the chosen values — noise, kept the 4h scalp parameters.
- **Slow EMA hold-until-reverse alone**: makes money on a rising
  window but only ~3 trades and no exit discipline — one bad regime
  wipes it out; the chosen core's SMA exit caps that.

## Risks (honest)

1. **Regime-dependent.** The +$28.19 comes from a steadily rising
   dev window. A flat/down race window likely ends a few dollars
   down; the downside is bounded by the 2% hard stop, the 1.2%
   trailing stop and the SMA exit (worst observed drawdown 1.94%).
2. **Concentrated PnL.** Only 2 of 19 round trips win. The strategy
   is a few big trend rides minus many small losses; a race window
   with no sustained trend has no big win to cover the bleed.
3. **Cold start.** The first ~60 race bars have no usable trend
   filter; the core cannot trade the opening move of the window.
4. **Fee-robust, not fee-proof.** At 2× fees the dev PnL is still
   +$25.17, so the margin is real, not a fee artefact.
5. **Dev ≠ race.** The race window (Dec 2 18:15 UTC → Dec 3 18:15
   UTC) is unseen; the dev window is the only data. The level-18
   choice sits on a broad plateau, which is the best defence
   available against overfitting to one window.

## Reproduce

```sh
# official grade (needs python3.13 on PATH; the VM ships 3.12, a
# standalone 3.13.18 build lives at ~/workspace/tools/py313)
export PATH="$HOME/workspace/tools/py313:$PATH"
node cli/makefun.mjs grade-local --kit <kit dir> --bot <entry dir> \
  --driver process --worktree

# fast local simulator (validated to the micro-USDC vs the grade)
python3.13 sim/sim24.py          # baseline check
python3.13 sim/grid4.py          # variant sweep
```
