# Range-Scalp Bot

*Updated Mon Dec 14 10:29 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 86126 | 75110 | 11016 (215) | 1 | $-23353.70 | -4.3% |
| **+10¢** | 63960 | 51072 | 12888 (269) | 2 | $-22006.36 | -5.5% |
| **+15¢** | 53526 | 39646 | 13880 (338) | 3 | $-19956.06 | -5.9% |
| **+20¢** | 47634 | 33030 | 14604 (416) | 3 | $-18072.77 | -6.0% |
| **+10¢ (15¢ stop)** | 104462 | 104175 | 287 (174) | 0 | $-38306.18 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-14 10:28 | +10 stop | HYPE | UP | 0.29 | 0.63 | 3.08 |
| 12-14 10:28 | +20 | HYPE | UP | 0.29 | 0.63 | 3.08 |
| 12-14 10:28 | +15 | HYPE | UP | 0.28 | 0.63 | 3.20 |
| 12-14 10:28 | +10 | HYPE | UP | 0.32 | 0.63 | 2.77 |
| 12-14 10:28 | +5 | HYPE | UP | 0.33 | 0.63 | 2.69 |
| 12-14 10:27 | +10 stop | HYPE | UP | 0.56 | 0.81 | 2.21 |
| 12-14 10:27 | +20 | HYPE | UP | 0.57 | 0.81 | 2.11 |
| 12-14 10:27 | +15 | HYPE | UP | 0.57 | 0.81 | 2.11 |
| 12-14 10:27 | +10 | HYPE | UP | 0.57 | 0.81 | 2.11 |
| 12-14 10:27 | +5 | HYPE | UP | 0.57 | 0.81 | 2.11 |
| 12-14 10:26 | +10 stop | SOL | UP | 0.54 | 0.34 | -2.38 |
| 12-14 10:26 | +15 | SOL | UP | 0.54 | open |  |
| 12-14 10:26 | +10 | SOL | UP | 0.54 | open |  |
| 12-14 10:26 | +5 | SOL | UP | 0.55 | 0.62 | 0.40 |
| 12-14 10:26 | +10 stop | XRP | UP | 0.67 | 0.51 | -1.94 |
| 12-14 10:26 | +20 | XRP | UP | 0.67 | open |  |
| 12-14 10:26 | +15 | XRP | UP | 0.67 | open |  |
| 12-14 10:26 | +10 | XRP | UP | 0.67 | open |  |
| 12-14 10:26 | +5 | XRP | UP | 0.67 | open |  |
| 12-14 10:24 | +10 stop | BTC | UP | 0.62 | 0.84 | 1.93 |
| 12-14 10:24 | +20 | BTC | UP | 0.62 | 0.84 | 1.93 |
| 12-14 10:24 | +15 | BTC | UP | 0.62 | 0.84 | 1.93 |
| 12-14 10:24 | +10 | BTC | UP | 0.53 | 0.84 | 2.82 |
| 12-14 10:24 | +5 | BTC | UP | 0.54 | 0.62 | 0.45 |
| 12-14 10:24 | +10 stop | XRP | DOWN | 0.67 | 0.51 | -1.94 |
| 12-14 10:24 | +10 stop | HYPE | DOWN | 0.70 | 0.50 | -2.33 |
| 12-14 10:23 | +10 stop | SOL | DOWN | 0.60 | 0.45 | -1.85 |
| 12-14 10:22 | +10 stop | BNB | DOWN | 0.70 | 0.26 | -4.68 |
| 12-14 10:21 | +10 stop | SOL | DOWN | 0.64 | 0.75 | 0.79 |
| 12-14 10:21 | +10 stop | HYPE | DOWN | 0.62 | 0.75 | 0.99 |
| 12-14 10:21 | +10 stop | BTC | DOWN | 0.61 | 0.78 | 1.40 |
| 12-14 10:20 | +10 stop | XRP | UP | 0.50 | 0.35 | -1.84 |
| 12-14 10:20 | +20 | XRP | UP | 0.50 | 0.76 | 2.29 |
| 12-14 10:20 | +15 | XRP | UP | 0.50 | 0.76 | 2.29 |
| 12-14 10:20 | +10 | XRP | UP | 0.50 | 0.76 | 2.29 |
| 12-14 10:20 | +5 | XRP | UP | 0.50 | 0.76 | 2.29 |
| 12-14 10:20 | +10 stop | HYPE | UP | 0.55 | 0.38 | -2.05 |
| 12-14 10:20 | +10 | HYPE | UP | 0.55 | 0.81 | 2.31 |
| 12-14 10:20 | +5 | HYPE | UP | 0.58 | 0.81 | 2.01 |
| 12-14 10:20 | +10 stop | BNB | UP | 0.68 | 0.36 | -3.53 |
