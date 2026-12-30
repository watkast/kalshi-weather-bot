# Range-Scalp Bot

*Updated Wed Dec 30 03:29 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 106421 | 92857 | 13564 (281) | 0 | $-28468.18 | -4.3% |
| **+10¢** | 78670 | 62766 | 15904 (350) | 0 | $-27149.18 | -5.5% |
| **+15¢** | 65791 | 48694 | 17097 (440) | 1 | $-24337.77 | -5.9% |
| **+20¢** | 58551 | 40568 | 17983 (541) | 1 | $-21890.72 | -6.0% |
| **+10¢ (15¢ stop)** | 128015 | 127634 | 381 (229) | 0 | $-45276.79 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-30 03:26 | +10 stop | HYPE | UP | 0.57 | 0.67 | 0.66 |
| 12-30 03:24 | +10 stop | HYPE | DOWN | 0.59 | 0.38 | -2.44 |
| 12-30 03:24 | +10 | HYPE | DOWN | 0.59 | 0.73 | 1.09 |
| 12-30 03:24 | +5 | HYPE | DOWN | 0.59 | 0.73 | 1.09 |
| 12-30 03:23 | +10 stop | HYPE | DOWN | 0.53 | 0.64 | 0.75 |
| 12-30 03:23 | +10 | HYPE | DOWN | 0.53 | 0.64 | 0.75 |
| 12-30 03:23 | +5 | HYPE | DOWN | 0.53 | 0.64 | 0.75 |
| 12-30 03:22 | +10 stop | XRP | DOWN | 0.71 | 0.82 | 0.84 |
| 12-30 03:22 | +15 | XRP | DOWN | 0.71 | 0.87 | 1.37 |
| 12-30 03:22 | +10 | XRP | DOWN | 0.71 | 0.82 | 0.84 |
| 12-30 03:22 | +5 | XRP | DOWN | 0.71 | 0.78 | 0.42 |
| 12-30 03:22 | +10 stop | ETH | DOWN | 0.66 | 0.76 | 0.71 |
| 12-30 03:22 | +15 | ETH | DOWN | 0.66 | 0.85 | 1.65 |
| 12-30 03:22 | +10 | ETH | DOWN | 0.66 | 0.76 | 0.71 |
| 12-30 03:22 | +5 | ETH | DOWN | 0.66 | 0.76 | 0.71 |
| 12-30 03:22 | +5 | BNB | DOWN | 0.61 | 0.71 | 0.68 |
| 12-30 03:22 | +5 | DOGE | DOWN | 0.62 | 0.70 | 0.48 |
| 12-30 03:22 | +10 stop | BNB | DOWN | 0.67 | 0.81 | 1.13 |
| 12-30 03:21 | +10 stop | BTC | DOWN | 0.60 | 0.80 | 1.71 |
| 12-30 03:21 | +20 | BTC | DOWN | 0.61 | 0.81 | 1.72 |
| 12-30 03:21 | +15 | BTC | DOWN | 0.61 | 0.80 | 1.61 |
| 12-30 03:21 | +10 | BTC | DOWN | 0.61 | 0.80 | 1.61 |
| 12-30 03:21 | +5 | BTC | DOWN | 0.60 | 0.80 | 1.71 |
| 12-30 03:21 | +10 stop | ETH | DOWN | 0.56 | 0.70 | 1.07 |
| 12-30 03:21 | +20 | ETH | DOWN | 0.56 | 0.76 | 1.69 |
| 12-30 03:21 | +15 | ETH | DOWN | 0.57 | 0.72 | 1.17 |
| 12-30 03:21 | +10 | ETH | DOWN | 0.56 | 0.70 | 1.07 |
| 12-30 03:21 | +5 | ETH | DOWN | 0.56 | 0.61 | 0.15 |
| 12-30 03:21 | +5 | HYPE | DOWN | 0.70 | 0.75 | 0.21 |
| 12-30 03:20 | +10 stop | XRP | DOWN | 0.57 | 0.72 | 1.17 |
| 12-30 03:20 | +20 | XRP | DOWN | 0.57 | 0.78 | 1.79 |
| 12-30 03:20 | +15 | XRP | DOWN | 0.57 | 0.72 | 1.17 |
| 12-30 03:20 | +10 | XRP | DOWN | 0.57 | 0.72 | 1.17 |
| 12-30 03:20 | +5 | XRP | DOWN | 0.57 | 0.64 | 0.35 |
| 12-30 03:20 | +5 | DOGE | DOWN | 0.62 | 0.67 | 0.17 |
| 12-30 03:19 | +10 stop | HYPE | DOWN | 0.64 | 0.75 | 0.79 |
| 12-30 03:19 | +20 | HYPE | DOWN | 0.64 | open |  |
| 12-30 03:19 | +15 | HYPE | DOWN | 0.64 | open |  |
| 12-30 03:19 | +10 | HYPE | DOWN | 0.64 | 0.75 | 0.79 |
| 12-30 03:19 | +5 | HYPE | DOWN | 0.64 | 0.69 | 0.18 |
