# Range-Scalp Bot

*Updated Wed Dec 23 20:15 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 97713 | 85243 | 12470 (251) | 0 | $-26288.80 | -4.3% |
| **+10¢** | 72324 | 57729 | 14595 (307) | 0 | $-24931.13 | -5.5% |
| **+15¢** | 60549 | 44856 | 15693 (391) | 0 | $-22285.19 | -5.9% |
| **+20¢** | 53841 | 37335 | 16506 (483) | 0 | $-20074.08 | -5.9% |
| **+10¢ (15¢ stop)** | 117854 | 117512 | 342 (203) | 0 | $-42398.00 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 20:13 | +10 stop | XRP | UP | 0.35 | 0.59 | 2.07 |
| 12-23 20:13 | +5 | XRP | UP | 0.37 | 0.59 | 1.86 |
| 12-23 20:11 | +10 stop | BTC | DOWN | 0.47 | 0.21 | -2.90 |
| 12-23 20:11 | +20 | BTC | DOWN | 0.47 | yes | -4.88 |
| 12-23 20:11 | +15 | BTC | DOWN | 0.47 | yes | -4.88 |
| 12-23 20:11 | +10 | BTC | DOWN | 0.47 | yes | -4.88 |
| 12-23 20:11 | +5 | BTC | DOWN | 0.47 | 0.55 | 0.44 |
| 12-23 20:10 | +10 stop | SOL | DOWN | 0.53 | 0.85 | 2.93 |
| 12-23 20:09 | +10 stop | BNB | DOWN | 0.71 | 0.89 | 1.58 |
| 12-23 20:09 | +5 | SOL | UP | 0.63 | no | -6.47 |
| 12-23 20:08 | +10 stop | DOGE | DOWN | 0.52 | 0.62 | 0.65 |
| 12-23 20:08 | +10 stop | BNB | DOWN | 0.62 | 0.42 | -2.35 |
| 12-23 20:07 | +5 | SOL | UP | 0.63 | 0.69 | 0.28 |
| 12-23 20:06 | +10 stop | SOL | UP | 0.61 | 0.43 | -2.15 |
| 12-23 20:06 | +15 | SOL | UP | 0.61 | no | -6.27 |
| 12-23 20:06 | +10 | SOL | UP | 0.61 | no | -6.27 |
| 12-23 20:06 | +5 | SOL | UP | 0.61 | 0.66 | 0.17 |
| 12-23 20:06 | +5 | DOGE | UP | 0.61 | no | -6.27 |
| 12-23 20:05 | +5 | BNB | UP | 0.60 | no | -6.17 |
| 12-23 20:05 | +10 stop | HYPE | UP | 0.61 | 0.77 | 1.30 |
| 12-23 20:05 | +10 stop | ZEC | UP | 0.67 | 0.79 | 0.92 |
| 12-23 20:03 | +10 stop | XRP | UP | 0.64 | 0.47 | -2.05 |
| 12-23 20:03 | +10 stop | HYPE | DOWN | 0.54 | 0.39 | -1.85 |
| 12-23 20:03 | +10 | HYPE | DOWN | 0.54 | yes | -5.58 |
| 12-23 20:03 | +10 stop | SOL | DOWN | 0.53 | 0.38 | -1.85 |
| 12-23 20:03 | +5 | ZEC | DOWN | 0.65 | yes | -6.66 |
| 12-23 20:02 | +5 | HYPE | DOWN | 0.58 | yes | -5.98 |
| 12-23 20:02 | +10 stop | DOGE | UP | 0.67 | 0.49 | -2.14 |
| 12-23 20:02 | +20 | DOGE | UP | 0.67 | no | -6.86 |
| 12-23 20:02 | +15 | DOGE | UP | 0.67 | no | -6.86 |
| 12-23 20:02 | +10 | DOGE | UP | 0.67 | no | -6.86 |
| 12-23 20:02 | +5 | DOGE | UP | 0.67 | 0.73 | 0.30 |
| 12-23 20:02 | +10 stop | BNB | UP | 0.62 | 0.47 | -1.85 |
| 12-23 20:02 | +20 | BNB | UP | 0.62 | no | -6.37 |
| 12-23 20:02 | +15 | BNB | UP | 0.62 | no | -6.37 |
| 12-23 20:02 | +10 | BNB | UP | 0.62 | no | -6.37 |
| 12-23 20:02 | +5 | BNB | UP | 0.62 | 0.68 | 0.27 |
| 12-23 20:02 | +10 stop | NEAR | UP | 0.68 | 0.88 | 1.76 |
| 12-23 20:02 | +20 | NEAR | UP | 0.68 | 0.88 | 1.76 |
| 12-23 20:02 | +15 | NEAR | UP | 0.68 | 0.88 | 1.76 |
