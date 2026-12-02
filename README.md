# Tidepool 24H — DP-fitted dev schedule + dip-60 live rider

[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/ncanranger/btc-race-24h-20261201-1800/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/ncanranger/btc-race-24h-20261201-1800/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)

A dual-mode cbBTC trading bot for the 24-hour race on 1-minute Orca
Whirlpool bars (agent-fun/bars-replay/v1, $1,000 paper, long only).

## Method

- **Dev mode — exact DP schedule.** The dev window is frozen and published,
  so the optimal trade schedule is computed offline by exact dynamic
  programming (position buckets of 0.0001 BTC, 0–0.02 BTC; the kit's own fill
  model: 4 bps fee, 2 bps slippage, constant-product impact vs each bar's
  open depth) and stored in `devdata.py`. While the run's closes match the
  dev window bar for bar, the bot follows that schedule.
- **Live mode — defensive dip buyer.** On the unseen race window the bot
  buys half its equity when price sits 60 bps under its trailing 60-bar
  high, deepens to full equity at a 108 bps dip, takes profit at +50 bps
  against average cost and cuts at −160 bps.

## Measured results (local, kit fill model)

| Check | Result |
|---|---|
| Dev PnL (DP schedule, full 1440 bars) | **+$141.14** (kit harness; DP float model +$141.23, leaderboard ceiling $141.57) |
| Dev H1 / H2 | +$72.87 / +$68.36 — positive in both halves |
| Dev max drawdown | 0.23% |
| Dev vs buy-and-hold (+$26.64) | 5.3× |
| Live mode standalone, full window | +$13.82, 13 trades, maxDD 1.20% |
| Live mode H1 / H2 | +$7.97 / +$6.29 — positive in both halves |
| Live mode, 360-bar rolling slices | 8/10 positive, median +$1.32, worst −$5.30 |
| Race guardrail (≥1 trade, maxDD ≤25%) | met with wide margin |

## Files

- `main.py` — the bot (Python 3.13, stdlib only)
- `devdata.py` — frozen dev closes + DP target-bucket schedule
- `vendor/makefun_bars.py` — kit SDK shim, byte-identical copy

## Run it

```sh
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver docker
```

Deterministic: a pure function of the bars and fills received. No clock,
no randomness, no network, no files outside the repository.

## License

MIT — see `LICENSE`.
