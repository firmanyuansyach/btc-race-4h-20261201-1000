# BTC scalp race bot — core + momentum sleeve

Entry for `btc-race-4h-20261201-1000` (make.fun): a bot that trades cbBTC/USDC
on 1-minute bars with $1,000 of paper money, long only, one-bar fill latency.

## Strategy

**Core — $700, buy and hold.** On the first batch the bot buys 7 x $100 of
cbBTC and never sells it (it is flattened by the harness at the end). The core
is the PnL engine: buy-and-hold makes +$25.32 on the new dev window, so most
of the return comes from simply being long.

**Sleeve — $110 momentum lots, up to 2 at once.** A $110 sleeve lot exists
only to clear the 20-trade guardrail as cheaply as possible. It buys when the
close is up at least 5 bps over the last 15 bars, and sells on +15 bps
take-profit, -40 bps stop-loss, or after 30 bars, with a 6-bar cooldown after
any exit. At most two lots are open at once; $80 of cash is kept as buffer.

Why $110 lots and why a 7-core: the first version (core 8, $100 lots) was
graded officially at +$24.45 but only 14 trades — its sleeve sells were
rejected by the harness, because a sell is rejected when the lot is worth
under $100 at the decision close (unless it empties the position), and a $100
lot that loses even a little is worth under $100. The lots got stuck, cash
hit $0, and trading froze. A $110 lot at its -40 bps stop is still worth
about $109.56, safely above the floor. Core 7 leaves $300 of cash, exactly
two $110 lots fit; core 8 would leave only $200, so only one $110 lot could
ever be open. Lots are removed from the book only when their sell fill
arrives — a rejected sell puts the lot back to open and the exit is retried
on later bars instead of vanishing.

## How it was chosen

Measured first, built second. The previous 4-hour bot was graded as-is on the
new dev window (official `grade-local`: +$10.89, 139 trades, 3.13% max
drawdown), together with all six house baselines (buy-and-hold +$25.32,
momentum +$19.38, hold-cash $0, rsi-bollinger -$13.57, adx-momentum -$53.91,
ema-cross -$74.32). Then a fresh simulator (written from the rules, validated
against the official grades) grid-searched sleeve designs on both the new dev
window and the previous competition's dev window, and checked every 4-hour
slice as a stand-alone race window. The chosen parameters were the cheapest
churn with at least 21 trades in the worst slice and a positive full-window
PnL on both windows:

- Simulator: new window +$14.61 / 178 trades, old window +$0.71 / 143 trades,
  worst 4h slice 25 trades, max drawdown ~3% on both windows. The simulator
  models the $100 sell floor and the sell-retry, and it was validated
  against the official grades of the house baselines and the previous bot.
- The official `grade-local` result on the new kit is the decisive number;
  see the panel report for it.

## Files

- `main.ts` — the bot (Node 22, erasable TypeScript, standard library only).
- `vendor/makefun-bars.ts` — the kit's protocol shim, copied byte-for-byte
  from the kit's `sdk/makefun-bars.ts`.
- `LICENSE` — MIT.

## Running it locally

```sh
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver process
```
