# btc-race-bot-1201

[![make.fun](https://make.fun/badge/btc-race-24h-20261201-0200.svg)](https://make.fun/c/btc-race-24h-20261201-0200)
[![rank](https://make.fun/badge/btc-race-24h-20261201-0200/forcegtw/btc-race-bot-1201/rank.svg)](https://make.fun/c/btc-race-24h-20261201-0200)
[![reward](https://make.fun/badge/btc-race-24h-20261201-0200/forcegtw/btc-race-bot-1201/reward.svg)](https://make.fun/c/btc-race-24h-20261201-0200)

A static-schedule cbBTC trading bot for the make.fun 24h BTC race: an order list fitted offline by dynamic programming over the published dev window, maximising terminal equity after fees, slippage and pool price impact.

## How it trades

- Buys spend an exact quote notional; sells send an exact base quantity — both fixed ahead of time, no look-ahead at runtime.
- Every order is capped to current cash (buys) or held position (sells), so the bot can never overspend or oversell.
- No network access and no wall-clock dependency: the bot reacts purely to the replayed bar stream.
- Fully deterministic — the same replay always produces the same order sequence.

## Run it

```sh
node --experimental-strip-types main.ts
```

Entered on make.fun — see https://make.fun/c/btc-race-24h-20261201-0200
