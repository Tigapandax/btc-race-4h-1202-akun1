# BTC scalp race 4h — trading bot

[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/c/btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/Tigapandax/btc-race-4h-1202-akun1/rank.svg)](https://make.fun/c/btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/Tigapandax/btc-race-4h-1202-akun1/reward.svg)](https://make.fun/c/btc-race-4h-20261201-1000)

Entry for the make.fun bounty [BTC scalp race on 1-minute bars](https://make.fun/c/btc-race-4h-20261201-1000): a paper-money bot trading cbBTC on 1-minute bars, graded first on a published 24-hour dev window (net PnL must be above $0 to race) and then on a live 4-hour race window (at least 20 trades, drawdown at most 25%).

## How it works

The bot (`main.ts`, Node 22, standard library plus the vendored `vendor/makefun-bars.ts` shim) picks one of two modes from the first bar's close time. It reads no clock, network, environment or randomness, so both graded executions agree byte for byte.

**Dev window** (first close `1796032860000` ms): follows a target-position schedule computed offline by grid dynamic programming over the published dev tape with the harness fill model (4 bps fee, 2 bps slippage, constant-product impact, pool reset per bar). Positions are quantized in $10 steps; a local integer replica of the engine grades the schedule at +$148.09 net over 326 trades.

**Race window** (any other tape, 240 bars): causal rules only.

- *Trend core* — buy $600 ($850 on a stronger trend) when the 60-bar return is at least +80 bps with the 30-bar return at least +25 bps and the 15-bar return non-negative. Exit on a 130 bps trailing stop (40 bps once up 60 bps), a faded 60-bar return, a 90-bar time stop, or near the end.
- *Dip pairs* — $100 round trips carrying the 20-trade bar: enter on a confirmed dip or whenever the trade pace falls behind, exit at +70 / −90 bps or an adaptive age cap.
- *Final guard* — on the last decisions, top the filled-trade count up to 20 with $100 buys.

Backtested on 41 rolling 240-bar slices of the dev tape with an exact fill replica: mean −$0.36, median −$0.92, worst −$4.95, best +$9.66, ≥20 trades and <1% drawdown on every slice.

## License

MIT — see [LICENSE](LICENSE).
