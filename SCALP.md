# Range-Scalp Bot

*Updated Mon Dec 21 05:25 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 94369 | 82320 | 12049 (246) | 0 | $-25307.62 | -4.3% |
| **+10¢** | 69926 | 55828 | 14098 (303) | 0 | $-23943.82 | -5.4% |
| **+15¢** | 58512 | 43348 | 15164 (385) | 0 | $-21456.82 | -5.8% |
| **+20¢** | 52049 | 36107 | 15942 (470) | 1 | $-19299.96 | -5.9% |
| **+10¢ (15¢ stop)** | 114017 | 113689 | 328 (198) | 0 | $-41289.21 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-21 05:23 | +10 stop | ETH | DOWN | 0.54 | 0.68 | 1.06 |
| 12-21 05:22 | +10 stop | ETH | DOWN | 0.70 | 0.55 | -1.83 |
| 12-21 05:22 | +20 | ETH | DOWN | 0.70 | open |  |
| 12-21 05:22 | +10 | ETH | DOWN | 0.70 | 0.83 | 1.05 |
| 12-21 05:22 | +5 | ETH | DOWN | 0.70 | 0.77 | 0.42 |
| 12-21 05:19 | +10 stop | DOGE | DOWN | 0.65 | 0.75 | 0.70 |
| 12-21 05:19 | +20 | DOGE | DOWN | 0.65 | 0.85 | 1.75 |
| 12-21 05:19 | +15 | DOGE | DOWN | 0.65 | 0.80 | 1.22 |
| 12-21 05:19 | +10 | DOGE | DOWN | 0.65 | 0.75 | 0.70 |
| 12-21 05:19 | +5 | DOGE | DOWN | 0.65 | 0.72 | 0.39 |
| 12-21 05:19 | +10 stop | NEAR | DOWN | 0.64 | 0.81 | 1.42 |
| 12-21 05:19 | +15 | NEAR | DOWN | 0.64 | 0.81 | 1.42 |
| 12-21 05:19 | +10 | NEAR | DOWN | 0.64 | 0.81 | 1.42 |
| 12-21 05:19 | +5 | NEAR | DOWN | 0.64 | 0.69 | 0.18 |
| 12-21 05:18 | +10 stop | SOL | DOWN | 0.70 | 0.80 | 0.73 |
| 12-21 05:18 | +20 | SOL | DOWN | 0.70 | 0.90 | 1.80 |
| 12-21 05:18 | +15 | SOL | DOWN | 0.70 | 0.85 | 1.26 |
| 12-21 05:18 | +10 | SOL | DOWN | 0.71 | 0.81 | 0.75 |
| 12-21 05:18 | +5 | SOL | DOWN | 0.69 | 0.80 | 0.83 |
| 12-21 05:18 | +10 stop | ETH | DOWN | 0.66 | 0.77 | 0.81 |
| 12-21 05:18 | +15 | ETH | DOWN | 0.66 | 0.83 | 1.44 |
| 12-21 05:18 | +10 | ETH | DOWN | 0.66 | 0.77 | 0.81 |
| 12-21 05:17 | +5 | ETH | DOWN | 0.71 | 0.77 | 0.32 |
| 12-21 05:17 | +5 | SOL | DOWN | 0.70 | 0.77 | 0.39 |
| 12-21 05:17 | +5 | XRP | DOWN | 0.63 | 0.69 | 0.28 |
| 12-21 05:16 | +10 stop | BTC | DOWN | 0.58 | 0.71 | 0.97 |
| 12-21 05:16 | +20 | BTC | DOWN | 0.59 | 0.80 | 1.81 |
| 12-21 05:16 | +15 | BTC | DOWN | 0.59 | 0.76 | 1.40 |
| 12-21 05:16 | +10 | BTC | DOWN | 0.59 | 0.71 | 0.88 |
| 12-21 05:16 | +5 | BTC | DOWN | 0.59 | 0.71 | 0.88 |
| 12-21 05:16 | +10 stop | HYPE | DOWN | 0.64 | 0.79 | 1.21 |
| 12-21 05:16 | +20 | HYPE | DOWN | 0.64 | 0.86 | 1.94 |
| 12-21 05:16 | +15 | HYPE | DOWN | 0.64 | 0.79 | 1.21 |
| 12-21 05:16 | +10 | HYPE | DOWN | 0.64 | 0.79 | 1.21 |
| 12-21 05:16 | +5 | HYPE | DOWN | 0.64 | 0.71 | 0.38 |
| 12-21 05:16 | +10 stop | XRP | DOWN | 0.54 | 0.69 | 1.17 |
| 12-21 05:16 | +20 | XRP | DOWN | 0.54 | 0.78 | 2.09 |
| 12-21 05:16 | +15 | XRP | DOWN | 0.54 | 0.69 | 1.17 |
| 12-21 05:16 | +10 | XRP | DOWN | 0.54 | 0.69 | 1.17 |
| 12-21 05:16 | +5 | XRP | DOWN | 0.54 | 0.59 | 0.15 |
