# Range-Scalp Bot

*Updated Fri Dec 04 12:22 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 78569 | 68533 | 10036 (177) | 2 | $-21296.71 | -4.3% |
| **+10¢** | 58441 | 46698 | 11743 (223) | 3 | $-20095.17 | -5.5% |
| **+15¢** | 48950 | 36306 | 12644 (284) | 4 | $-18090.10 | -5.9% |
| **+20¢** | 43562 | 30255 | 13307 (355) | 4 | $-16414.86 | -6.0% |
| **+10¢ (15¢ stop)** | 95589 | 95353 | 236 (139) | 0 | $-35527.98 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-04 12:19 | +10 stop | SOL | UP | 0.62 | 0.74 | 0.89 |
| 12-04 12:18 | +10 stop | HYPE | UP | 0.68 | 0.79 | 0.83 |
| 12-04 12:18 | +10 stop | ETH | UP | 0.70 | 0.80 | 0.73 |
| 12-04 12:18 | +20 | ETH | UP | 0.70 | 0.91 | 1.90 |
| 12-04 12:18 | +15 | ETH | UP | 0.69 | 0.86 | 1.46 |
| 12-04 12:18 | +10 | ETH | UP | 0.70 | 0.80 | 0.73 |
| 12-04 12:18 | +5 | ETH | UP | 0.70 | 0.80 | 0.73 |
| 12-04 12:18 | +10 stop | BTC | UP | 0.66 | 0.81 | 1.23 |
| 12-04 12:18 | +20 | BTC | UP | 0.65 | 0.85 | 1.75 |
| 12-04 12:18 | +15 | BTC | UP | 0.65 | 0.81 | 1.33 |
| 12-04 12:18 | +10 | BTC | UP | 0.65 | 0.81 | 1.33 |
| 12-04 12:18 | +5 | BTC | UP | 0.65 | 0.73 | 0.50 |
| 12-04 12:18 | +5 | BNB | UP | 0.61 | 0.66 | 0.17 |
| 12-04 12:17 | +10 stop | ZEC | UP | 0.58 | 0.71 | 0.97 |
| 12-04 12:17 | +20 | ZEC | UP | 0.58 | 0.78 | 1.69 |
| 12-04 12:17 | +15 | ZEC | UP | 0.58 | 0.74 | 1.28 |
| 12-04 12:17 | +10 | ZEC | UP | 0.58 | 0.71 | 0.97 |
| 12-04 12:17 | +5 | ZEC | UP | 0.58 | 0.67 | 0.56 |
| 12-04 12:17 | +10 stop | XRP | UP | 0.59 | 0.69 | 0.68 |
| 12-04 12:17 | +10 | XRP | UP | 0.58 | 0.69 | 0.77 |
| 12-04 12:17 | +5 | XRP | UP | 0.58 | 0.66 | 0.46 |
| 12-04 12:17 | +10 stop | DOGE | UP | 0.62 | 0.74 | 0.89 |
| 12-04 12:17 | +20 | DOGE | UP | 0.62 | 0.84 | 1.93 |
| 12-04 12:17 | +15 | DOGE | UP | 0.62 | 0.84 | 1.93 |
| 12-04 12:17 | +10 | DOGE | UP | 0.62 | 0.74 | 0.89 |
| 12-04 12:17 | +5 | DOGE | UP | 0.62 | 0.70 | 0.48 |
| 12-04 12:16 | +10 stop | BNB | DOWN | 0.52 | 0.33 | -2.24 |
| 12-04 12:16 | +20 | BNB | DOWN | 0.52 | open |  |
| 12-04 12:16 | +15 | BNB | DOWN | 0.53 | open |  |
| 12-04 12:16 | +10 | BNB | DOWN | 0.53 | open |  |
| 12-04 12:16 | +5 | BNB | DOWN | 0.53 | 0.60 | 0.32 |
| 12-04 12:16 | +10 stop | XRP | DOWN | 0.49 | 0.59 | 0.65 |
| 12-04 12:16 | +20 | XRP | DOWN | 0.49 | open |  |
| 12-04 12:16 | +15 | XRP | DOWN | 0.49 | open |  |
| 12-04 12:16 | +10 | XRP | DOWN | 0.49 | 0.59 | 0.65 |
| 12-04 12:16 | +5 | XRP | DOWN | 0.49 | 0.59 | 0.65 |
| 12-04 12:16 | +10 stop | HYPE | DOWN | 0.62 | 0.46 | -1.95 |
| 12-04 12:16 | +20 | HYPE | DOWN | 0.62 | open |  |
| 12-04 12:16 | +15 | HYPE | DOWN | 0.63 | open |  |
| 12-04 12:16 | +10 | HYPE | DOWN | 0.63 | open |  |
