# Range-Scalp Bot

*Updated Sun Dec 27 11:25 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 103076 | 89964 | 13112 (270) | 6 | $-27385.64 | -4.2% |
| **+10¢** | 76185 | 60807 | 15378 (329) | 6 | $-26200.96 | -5.5% |
| **+15¢** | 63721 | 47197 | 16524 (413) | 6 | $-23418.45 | -5.9% |
| **+20¢** | 56688 | 39296 | 17392 (513) | 7 | $-21108.36 | -5.9% |
| **+10¢ (15¢ stop)** | 124022 | 123656 | 366 (219) | 1 | $-44100.17 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 11:25 | +10 stop | BNB | DOWN | 0.67 | 0.84 | 1.44 |
| 12-27 11:25 | +10 stop | DOGE | DOWN | 0.64 | 0.82 | 1.52 |
| 12-27 11:25 | +10 stop | ETH | UP | 0.66 | open |  |
| 12-27 11:25 | +15 | ETH | UP | 0.66 | open |  |
| 12-27 11:25 | +10 | ETH | UP | 0.66 | open |  |
| 12-27 11:25 | +5 | ETH | UP | 0.66 | open |  |
| 12-27 11:23 | +10 stop | BNB | UP | 0.71 | 0.55 | -1.93 |
| 12-27 11:23 | +5 | BNB | UP | 0.71 | open |  |
| 12-27 11:23 | +10 stop | DOGE | UP | 0.59 | 0.33 | -2.93 |
| 12-27 11:21 | +5 | ETH | UP | 0.70 | 0.77 | 0.42 |
| 12-27 11:20 | +10 stop | XRP | DOWN | 0.63 | 0.78 | 1.20 |
| 12-27 11:20 | +10 stop | BTC | DOWN | 0.66 | 0.79 | 1.02 |
| 12-27 11:20 | +10 stop | DOGE | UP | 0.63 | 0.44 | -2.25 |
| 12-27 11:20 | +20 | DOGE | UP | 0.63 | open |  |
| 12-27 11:20 | +15 | DOGE | UP | 0.63 | open |  |
| 12-27 11:20 | +10 | DOGE | UP | 0.63 | open |  |
| 12-27 11:20 | +5 | DOGE | UP | 0.63 | open |  |
| 12-27 11:20 | +5 | ETH | UP | 0.66 | 0.71 | 0.19 |
| 12-27 11:19 | +10 stop | SOL | UP | 0.62 | 0.42 | -2.35 |
| 12-27 11:19 | +20 | SOL | UP | 0.62 | open |  |
| 12-27 11:19 | +15 | SOL | UP | 0.62 | open |  |
| 12-27 11:19 | +10 | SOL | UP | 0.62 | open |  |
| 12-27 11:19 | +5 | SOL | UP | 0.62 | open |  |
| 12-27 11:19 | +10 stop | ETH | UP | 0.63 | 0.77 | 1.10 |
| 12-27 11:19 | +20 | ETH | UP | 0.63 | open |  |
| 12-27 11:19 | +15 | ETH | UP | 0.63 | 0.81 | 1.52 |
| 12-27 11:19 | +10 | ETH | UP | 0.63 | 0.77 | 1.10 |
| 12-27 11:19 | +5 | ETH | UP | 0.63 | 0.69 | 0.28 |
| 12-27 11:18 | +5 | NEAR | DOWN | 0.69 | 0.75 | 0.31 |
| 12-27 11:17 | +10 stop | XRP | UP | 0.63 | 0.42 | -2.45 |
| 12-27 11:17 | +20 | XRP | UP | 0.62 | open |  |
| 12-27 11:17 | +15 | XRP | UP | 0.62 | open |  |
| 12-27 11:17 | +10 | XRP | UP | 0.62 | open |  |
| 12-27 11:17 | +5 | XRP | UP | 0.62 | open |  |
| 12-27 11:17 | +10 stop | ZEC | UP | 0.67 | 0.80 | 1.02 |
| 12-27 11:17 | +20 | ZEC | UP | 0.67 | open |  |
| 12-27 11:17 | +15 | ZEC | UP | 0.67 | 0.82 | 1.23 |
| 12-27 11:17 | +10 | ZEC | UP | 0.67 | 0.80 | 1.02 |
| 12-27 11:17 | +5 | ZEC | UP | 0.67 | 0.73 | 0.30 |
| 12-27 11:17 | +10 stop | NEAR | DOWN | 0.62 | 0.72 | 0.68 |
