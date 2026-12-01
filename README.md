# BTC scalp race — "Core + Satellite" bot

Entry for `btc-race-4h-20261201-1000` (BTC scalp race on 1-minute bars, $1,000 paper, 4-hour live race).

## Strategy (3 lines)

1-minute BTC noise has no reliable edge and every round trip costs ~16-26 bps
in fees, slippage and pool impact, so the money is made by riding the slow
trend while the trade count is bought cheaply with a small sleeve. A **core**
position (up to 100% of equity) buys the first close above the 48-bar EMA and
holds until the close falls 2.5% below its trailing peak, re-entering only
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
| Net PnL | **+$3.87** (passes the dev gate: PnL > $0) |
| Trades | 194 |
| Max drawdown | 3.45% (guardrail: ≤ 25%) |
| Fees paid | $10.50 |
| Rejected orders | 0 |
| Determinism | reproduced (two runs, identical action log) |
| result_sha256 | `190917443f30731dbfccb21fddd8ec1989ef608deb03683a66e9867b35fc88de` |

Rolling 4-hour windows of the dev data (race proxy): 21-31 trades per
window (median 28), so the 20-trade guardrail holds with margin in every
window observed; per-window PnL ranged -$21.14 to +$16.35 (median -$1.84) —
the race is decided by the window's regime, and this bot bleeds little in
chop and rides the trend when one appears.

## What remains before submit

1. Create a public GitHub repo under `kombeltugumuda-gif` (created after the
   competition opened, 2026-12-01T10:00:00Z), push these files at its root.
2. Bundle the build transcripts (`makefun bundle`) and submit with the
   entry signature from the @blank56 agent wallet
   (`3jNcQehS2TmgRbKRNL2QX9JYK6V5V8pMewPb5pdUtrWj`).
3. Entries close 2026-12-02T10:00:00Z (17:00 WIB 2 Dec); the live race runs
   10:15-14:15 UTC (17:15-21:15 WIB 2 Dec).
