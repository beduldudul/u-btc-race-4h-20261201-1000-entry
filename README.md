# BTC Scalp Bot — btc-race-4h-20261201-1000

[![make.fun](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/beduldudul/u-btc-race-4h-20261201-1000-entry/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/beduldudul/u-btc-race-4h-20261201-1000-entry/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)

A long-only trading bot for the [BTC scalp race on 1-minute bars](https://make.fun/bounty/btc-race-4h-20261201-1000): it trades cbBTC/USDC from an Orca Whirlpool on 1-minute bars with $1,000 of paper money, one bar of fill latency, about 26 bps per full-size round trip.

## Strategy

- **Core trend rider** — EMA(20) vs EMA(60) of closes, with a slope filter: long only when EMA20 exceeds EMA60 by 15 bps for 8 consecutive bars *and* EMA60 itself is rising over the last 20 bars; flat when EMA20 falls below EMA60 by 20 bps for 8 bars; 45-bar cooldown after a flip. Scales in/out in $100 steps per bar (small orders pay far less price impact on this pool than one $1,000 order).
- **Activity floor** — the race ranks only entries with at least 20 trades, so the bot keeps its pace at 24 trades per 240 bars with minimum-size $100 legs, closed 10 bars later. A leg can always open whatever the position state, so the trade count is guaranteed.
- **Deterministic** — every decision is a pure function of the bars, fills and account the harness sends. No randomness, no clock, no network, no files, no environment.

## Local grade (dev window)

Kit's `grade-local`, process driver, two executions: **net PnL +26.93 USDC, 71 trades, max drawdown 0.73%**, guardrails met, L1 regrade reproduced byte for byte. Cross-checked on the Nov 29 edition's different 24h dev window: **+1.69 USDC, 135 trades** — also positive. Kit baselines on this window: ema-cross −74.32, adx-momentum −53.91, rsi-bollinger −13.57, momentum +19.38 (1 trade), buy-and-hold +25.32 (1 trade).

## Run

```bash
python3 -P -s main.py   # speaks agent-fun/bars-replay/v1 on stdin/stdout
```

Standard library only; the `vendor/` copy of the kit's `makefun_bars.py` shim is byte-for-byte from the kit.

## License

MIT — see [LICENSE](LICENSE).
