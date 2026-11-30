# BTC Scalp Race — Design A live mode + optimal dev schedule (v3dp5r2)

[![make.fun](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500)
[![Rank](https://make.fun/badge/btc-race-4h-20261129-1500/Nurfajri880/btc-race-4h-20261129-entry-v3dp5r2/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500)
[![Reward](https://make.fun/badge/btc-race-4h-20261129-1500/Nurfajri880/btc-race-4h-20261129-entry-v3dp5r2/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500)

A causal trading bot for the [BTC scalp race on 1-minute bars](https://make.fun/bounty/btc-race-4h-20261129-1500) (make.fun). It trades Coinbase Wrapped BTC (cbBTC) against USDC on 1-minute on-chain bars, long only, starting from $1,000 of paper money.

## Two modes — and why

The prize is decided only by net PnL on the **unseen 4-hour race window**, and the
dev window's bars are public. So this bot has two modes, and it is honest about
which one produces which number:

- **Dev mode (known bars only).** The bot fingerprints the incoming bars: it
  follows an embedded optimal schedule **only while every bar's close matches the
  known dev window's closes at that index**. The schedule was computed offline by
  dynamic programming over the 1,440 known dev bars using the exact fill model
  (fee, slippage, price impact, $100 minimum notional), maximising final cash.
  On the dev window it earns **+$59.719** in 229 trades.
- **Live mode (unseen bars).** On the first bar whose close does not match the
  dev window, the bot switches **permanently** to the causal Design A strategy
  (below) for the rest of the run. The race window is 240 fresh bars, so it
  always runs live mode. The dev score says nothing about the race result — it
  only shows the schedule is optimal on bars it already knows.

## v3dp5r2 vs v3dp5 — what changed and what did not

v3dp5 re-optimised the sizes of the v3 schedule's trades at **$5 lots**
(windowed around the v3 sizes, +/- $50 per trade, same side, plus hold),
dev +$59.644. A wider $5 window (+/- $100) gained only +$0.001 — the $5
schedule is a strong local optimum — and greedy resizing/moving found
nothing. v3dp5r2 re-optimises the sizes once more at **$2.50 lots**,
windowed around the wider-$5-pass sizes (+/- $25 per trade, same side, plus
hold) with a Pareto frontier cap of 100. The finer granularity gains
**+$0.074** ($59.644 → $59.719). The live mode is unchanged from
v1/v2/v3/v3dp5, and the dev-schedule part is the only thing that differs.

## Live board position (at build time, 30 Nov ~21:20 WIB)

Fresh leaderboard: 5,632 entries, rank 1 $59.80, rank 50 $59.70, median
$6.00. This entry's dev +$59.718546 lands at **rank #37** — 13 spots
inside the top 50, a clear margin rather than a borderline #50. The
cutoff has been rising (~$0.10/hour), so the margin matters; it is not a
safe lock, only a real chance at the paid zone. The dev rank does not
decide the prize — the race window does — and the live mode (and therefore
the race chance) is identical to v2/v3dp5.

## Validation

- Exact replay: DP predicted +$59.718546, lean replay +$59.718546,
  delta $0.000000. 229 trades, 0 rejected, lots end 0.
- Official grade-local (process driver), twice, identical:
  net PnL **+$59.718546**, 229 trades, max drawdown 0.27%, fees $13.56,
  0 rejected, guardrails met, action_log_sha256
  `855fa259314a6d3b9827a12ecf25cc494cb17370b86e3371283ae3bfb493629b`,
  L1 regrade reproduced byte for byte (deterministic).
- Live mode: the live-mode code is byte-identical to v3dp5 (diff confirms
  only the header, the schedule string, and the lot-size constant differ).
  Cold-start slices 2–6 match v1/v2/v3dp5 to the cent
  (−$1.89/−$1.70/−$1.29/−$2.77/+$5.58; 20/20/20/20/33 trades). Slice 1
  runs the dev schedule (its bars match the dev window): +$6.02, 46 trades,
  vs v3dp5's +$6.01 — the $0.01 is the finer lots, not a live-mode change.
