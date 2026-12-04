# Range-Scalp Bot

*Updated Fri Dec 04 23:19 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 79022 | 68935 | 10087 (177) | 2 | $-21391.90 | -4.3% |
| **+10¢** | 58774 | 46969 | 11805 (223) | 4 | $-20203.09 | -5.5% |
| **+15¢** | 49227 | 36518 | 12709 (284) | 5 | $-18161.42 | -5.9% |
| **+20¢** | 43807 | 30430 | 13377 (357) | 6 | $-16466.41 | -6.0% |
| **+10¢ (15¢ stop)** | 96112 | 95876 | 236 (139) | 3 | $-35660.03 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-04 23:19 | +10 stop | BNB | UP | 0.61 | open |  |
| 12-04 23:19 | +15 | BNB | UP | 0.61 | open |  |
| 12-04 23:19 | +10 | BNB | UP | 0.60 | open |  |
| 12-04 23:19 | +5 | BNB | UP | 0.61 | open |  |
| 12-04 23:19 | +10 stop | ETH | UP | 0.57 | open |  |
| 12-04 23:19 | +5 | DOGE | UP | 0.50 | 0.57 | 0.34 |
| 12-04 23:18 | +10 stop | DOGE | UP | 0.62 | open |  |
| 12-04 23:18 | +20 | DOGE | UP | 0.62 | open |  |
| 12-04 23:18 | +15 | DOGE | UP | 0.62 | open |  |
| 12-04 23:18 | +10 | DOGE | UP | 0.62 | open |  |
| 12-04 23:18 | +5 | DOGE | UP | 0.61 | 0.66 | 0.17 |
| 12-04 23:17 | +20 | BTC | UP | 0.70 | open |  |
| 12-04 23:17 | +15 | BTC | UP | 0.70 | 0.85 | 1.26 |
| 12-04 23:17 | +10 | BTC | UP | 0.70 | 0.81 | 0.84 |
| 12-04 23:17 | +5 | BTC | UP | 0.71 | 0.81 | 0.74 |
| 12-04 23:16 | +10 stop | BTC | UP | 0.71 | 0.81 | 0.74 |
| 12-04 23:16 | +10 stop | BNB | UP | 0.63 | 0.73 | 0.69 |
| 12-04 23:16 | +20 | BNB | UP | 0.63 | open |  |
| 12-04 23:16 | +15 | BNB | UP | 0.63 | 0.79 | 1.31 |
| 12-04 23:16 | +10 | BNB | UP | 0.63 | 0.73 | 0.69 |
| 12-04 23:16 | +5 | BNB | UP | 0.63 | 0.73 | 0.69 |
| 12-04 23:16 | +15 | HYPE | UP | 0.71 | open |  |
| 12-04 23:16 | +10 | HYPE | UP | 0.71 | 0.82 | 0.84 |
| 12-04 23:16 | +5 | HYPE | UP | 0.71 | 0.82 | 0.84 |
| 12-04 23:16 | +10 stop | SOL | UP | 0.64 | 0.75 | 0.79 |
| 12-04 23:16 | +20 | SOL | UP | 0.63 | open |  |
| 12-04 23:16 | +15 | SOL | UP | 0.63 | 0.80 | 1.39 |
| 12-04 23:16 | +10 | SOL | UP | 0.63 | 0.75 | 0.87 |
| 12-04 23:16 | +5 | SOL | UP | 0.63 | 0.71 | 0.46 |
| 12-04 23:16 | +10 stop | ZEC | DOWN | 0.54 | 0.38 | -1.95 |
| 12-04 23:16 | +20 | ZEC | DOWN | 0.54 | open |  |
| 12-04 23:16 | +15 | ZEC | DOWN | 0.53 | open |  |
| 12-04 23:16 | +10 | ZEC | DOWN | 0.53 | open |  |
| 12-04 23:16 | +5 | ZEC | DOWN | 0.53 | 0.60 | 0.35 |
| 12-04 23:16 | +10 stop | XRP | UP | 0.64 | 0.75 | 0.79 |
| 12-04 23:16 | +20 | XRP | UP | 0.65 | 0.86 | 1.85 |
| 12-04 23:16 | +15 | XRP | UP | 0.64 | 0.81 | 1.42 |
| 12-04 23:16 | +10 | XRP | UP | 0.64 | 0.75 | 0.79 |
| 12-04 23:16 | +5 | XRP | UP | 0.63 | 0.68 | 0.17 |
| 12-04 23:16 | +10 stop | ETH | DOWN | 0.53 | 0.31 | -2.53 |
