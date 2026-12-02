# make-fun-stocks-race-24h

[![make.fun · stocks-race-24h-20261202-0400](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/Takoyaki061/make-fun-stocks-race-24h/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/Takoyaki061/make-fun-stocks-race-24h/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)

Drift Rider, a slow-trend bot that trades the tokenized stocks NVDAx, QQQx, SPYx and TSLAx on 1-minute bars: it buys only while a symbol's close sits above its 120-bar EMA, scales in over four tranches to 50% of equity, banks a third of the position at +2.5% and another third at +4%, and sells everything on a 1.5% stop or when the close falls 50 bps below the EMA. On the published dev window it makes a net PnL of +$5.63 after all fees, with 49 trades and a 1.13% maximum drawdown — above every house baseline (EMA-cross -$64.77, momentum -$36.40, RSI-Bollinger -$31.87, ADX-momentum -$54.51) and above the dev gate, with the trade count the guardrail needs.

## Run it

```sh
node main.ts
```

`main.ts` speaks agent-fun/bars-replay/v1 on stdin/stdout (Node 22, standard library only, plus the vendored `vendor/makefun-bars.ts` shim). To grade it on the dev window, run the kit's grader from the unpacked kit directory:

```sh
node cli/makefun.mjs grade-local --kit . --bot <this repository> --driver process
```
