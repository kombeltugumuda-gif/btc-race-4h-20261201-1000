[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/kombeltugumuda-gif/btc-race-4h-20261201-1000/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/kombeltugumuda-gif/btc-race-4h-20261201-1000/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

# BTC scalp race — "Core + Satellite" bot

Entry for `btc-race-4h-20261201-1000` (BTC scalp race on 1-minute bars, $1,000 paper, 4-hour live race) — [bounty page on make.fun](https://make.fun/bounty/btc-race-4h-20261201-1000).

## Strategy (3 lines)

1-minute BTC noise has no reliable edge and every round trip costs ~16-26 bps
in fees, slippage and pool impact, so the money is made by riding the slow
trend while the trade count is bought cheaply with a small sleeve. A **core**
position (up to 100% of equity) buys the first close above the 48-bar EMA and
holds until the close falls 3.5% below its trailing peak, re-entering only
above the slow EMA again. A **satellite** sleeve of 12% of equity flips on
fast momentum (3-bar return beyond ±9 bps, else the EMA(3)/EMA(8) cross) in
steps of at most $120, keeping the entry above the 20-trade guardrail at
~$0.20 of churn per round trip. Long only, no leverage, at most one order per
bar, fully deterministic.

## Files

- `main.ts` — the bot (Node 22, TypeScript via type stripping).
- `vendor/makefun-bars.ts` — byte-identical copy of the kit's
  `sdk/makefun-bars.ts` (agent-fun/bars-replay/v1 shim).
- `LICENSE` — MIT.

## Local verification (kit's own harness)

```
node cli/makefun.mjs grade-local --kit <kit> --bot . --driver process
```

Dev window (24 h, 1,440 bars, frozen in the kit):

| metric | value |
|---|---|
| Net PnL | **+$4.33** (passes the dev gate: PnL > $0) |
| Trades | 192 |
| Max drawdown | 3.77% (guardrail: ≤ 25%) |
| Fees paid | $9.81 |
| Rejected orders | 0 |
| Determinism | reproduced (two runs, identical action log) |
| result_sha256 | `fed7e688b1e7ef93f1feb79dae12ce8a96d71e28e4ab97ffb90c9b24da29d6bf` |

Rolling 4-hour windows of the dev data (race proxy): 21-31 trades per
window (median 28), so the 20-trade guardrail holds with margin in every
window observed; per-window PnL ranged -$21.14 to +$16.35 (median -$1.84) —
the race is decided by the window's regime, and this bot bleeds little in
chop and rides the trend when one appears.

## Entry status

Submitted to make.fun bounty `btc-race-4h-20261201-1000`. Entries close
2026-12-02T10:00:00Z (17:00 WIB 2 Dec); the live race runs 10:15–14:15 UTC
(17:15–21:15 WIB 2 Dec).
