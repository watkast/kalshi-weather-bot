# Range-Scalp Bot

*Updated Sat Dec 05 23:15 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 79826 | 69602 | 10224 (183) | 0 | $-21846.91 | -4.3% |
| **+10¢** | 59364 | 47396 | 11968 (229) | 0 | $-20703.64 | -5.5% |
| **+15¢** | 49733 | 36856 | 12877 (290) | 0 | $-18619.81 | -6.0% |
| **+20¢** | 44279 | 30729 | 13550 (364) | 0 | $-16872.87 | -6.1% |
| **+10¢ (15¢ stop)** | 97048 | 96806 | 242 (145) | 0 | $-35948.41 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-05 23:09 | +10 stop | ZEC | UP | 0.67 | 0.77 | 0.71 |
| 12-05 23:09 | +10 stop | XRP | UP | 0.70 | 0.88 | 1.57 |
| 12-05 23:08 | +10 stop | ZEC | UP | 0.55 | 0.65 | 0.70 |
| 12-05 23:07 | +10 stop | SOL | UP | 0.58 | 0.72 | 1.07 |
| 12-05 23:07 | +10 stop | BNB | UP | 0.70 | 0.82 | 0.91 |
| 12-05 23:07 | +15 | BNB | UP | 0.69 | 0.85 | 1.36 |
| 12-05 23:07 | +10 | BNB | UP | 0.69 | 0.80 | 0.83 |
| 12-05 23:07 | +10 stop | HYPE | UP | 0.59 | 0.73 | 1.09 |
| 12-05 23:07 | +10 stop | XRP | UP | 0.57 | 0.71 | 1.07 |
| 12-05 23:07 | +10 stop | ZEC | UP | 0.47 | 0.69 | 1.87 |
| 12-05 23:06 | +10 stop | XRP | DOWN | 0.47 | 0.59 | 0.85 |
| 12-05 23:06 | +10 stop | DOGE | DOWN | 0.51 | 0.62 | 0.75 |
| 12-05 23:06 | +10 stop | ETH | DOWN | 0.52 | 0.35 | -2.04 |
| 12-05 23:06 | +10 stop | BNB | DOWN | 0.52 | 0.32 | -2.34 |
| 12-05 23:06 | +10 stop | SOL | DOWN | 0.63 | 0.48 | -1.85 |
| 12-05 23:06 | +5 | SOL | DOWN | 0.63 | yes | -6.47 |
| 12-05 23:05 | +10 stop | BTC | UP | 0.53 | 0.71 | 1.47 |
| 12-05 23:05 | +10 stop | DOGE | UP | 0.53 | 0.35 | -2.17 |
| 12-05 23:04 | +10 stop | ZEC | UP | 0.69 | 0.47 | -2.53 |
| 12-05 23:04 | +10 stop | XRP | DOWN | 0.49 | 0.60 | 0.72 |
| 12-05 23:04 | +10 stop | NEAR | UP | 0.66 | 0.81 | 1.23 |
| 12-05 23:04 | +5 | SOL | DOWN | 0.53 | 0.58 | 0.14 |
| 12-05 23:03 | +10 stop | BNB | DOWN | 0.58 | 0.42 | -1.96 |
| 12-05 23:03 | +5 | SOL | DOWN | 0.62 | 0.67 | 0.17 |
| 12-05 23:03 | +10 stop | ETH | DOWN | 0.64 | 0.48 | -1.95 |
| 12-05 23:03 | +20 | ETH | DOWN | 0.64 | yes | -6.57 |
| 12-05 23:03 | +15 | ETH | DOWN | 0.64 | yes | -6.57 |
| 12-05 23:03 | +10 | ETH | DOWN | 0.64 | yes | -6.57 |
| 12-05 23:03 | +5 | ETH | DOWN | 0.64 | yes | -6.57 |
| 12-05 23:03 | +5 | HYPE | DOWN | 0.71 | 1.00 | 2.70 |
| 12-05 23:03 | +10 stop | XRP | DOWN | 0.71 | 0.55 | -1.93 |
| 12-05 23:03 | +20 | XRP | DOWN | 0.71 | yes | -7.25 |
| 12-05 23:03 | +15 | XRP | DOWN | 0.71 | yes | -7.25 |
| 12-05 23:03 | +10 | XRP | DOWN | 0.71 | yes | -7.25 |
| 12-05 23:03 | +5 | XRP | DOWN | 0.71 | yes | -7.24 |
| 12-05 23:02 | +5 | ZEC | DOWN | 0.58 | yes | -5.98 |
| 12-05 23:02 | +10 stop | BTC | DOWN | 0.63 | 0.44 | -2.25 |
| 12-05 23:02 | +5 | BTC | DOWN | 0.65 | yes | -6.66 |
| 12-05 23:02 | +5 | BNB | DOWN | 0.69 | yes | -7.05 |
| 12-05 23:02 | +10 stop | ZEC | DOWN | 0.63 | 0.47 | -1.95 |
