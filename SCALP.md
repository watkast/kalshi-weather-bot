# Range-Scalp Bot

*Updated Mon Dec 28 13:29 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 104856 | 91508 | 13348 (271) | 6 | $-27994.08 | -4.2% |
| **+10¢** | 77503 | 61857 | 15646 (331) | 6 | $-26734.75 | -5.5% |
| **+15¢** | 64815 | 47999 | 16816 (415) | 7 | $-23927.51 | -5.9% |
| **+20¢** | 57688 | 39996 | 17692 (515) | 7 | $-21512.45 | -6.0% |
| **+10¢ (15¢ stop)** | 126151 | 125784 | 367 (219) | 0 | $-44596.41 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-28 13:27 | +10 stop | XRP | UP | 0.53 | 0.25 | -3.12 |
| 12-28 13:19 | +10 stop | ETH | UP | 0.68 | 0.87 | 1.66 |
| 12-28 13:19 | +10 stop | SOL | UP | 0.69 | 0.94 | 2.26 |
| 12-28 13:19 | +10 stop | BTC | UP | 0.69 | 0.81 | 0.94 |
| 12-28 13:18 | +10 stop | XRP | UP | 0.71 | 0.83 | 0.95 |
| 12-28 13:18 | +10 stop | DOGE | UP | 0.58 | 0.78 | 1.69 |
| 12-28 13:18 | +10 stop | HYPE | UP | 0.66 | 0.78 | 0.91 |
| 12-28 13:18 | +10 | HYPE | UP | 0.67 | 0.78 | 0.81 |
| 12-28 13:18 | +5 | HYPE | UP | 0.66 | 0.78 | 0.91 |
| 12-28 13:18 | +10 stop | SOL | DOWN | 0.66 | 0.49 | -2.04 |
| 12-28 13:18 | +20 | SOL | DOWN | 0.66 | open |  |
| 12-28 13:18 | +15 | SOL | DOWN | 0.66 | open |  |
| 12-28 13:18 | +10 | SOL | DOWN | 0.66 | open |  |
| 12-28 13:18 | +5 | SOL | DOWN | 0.66 | open |  |
| 12-28 13:17 | +10 stop | ZEC | UP | 0.68 | 0.81 | 1.03 |
| 12-28 13:17 | +10 stop | BTC | DOWN | 0.70 | 0.44 | -2.93 |
| 12-28 13:17 | +20 | BTC | DOWN | 0.70 | open |  |
| 12-28 13:17 | +15 | BTC | DOWN | 0.71 | open |  |
| 12-28 13:17 | +10 | BTC | DOWN | 0.71 | open |  |
| 12-28 13:17 | +5 | BTC | DOWN | 0.71 | open |  |
| 12-28 13:17 | +5 | XRP | DOWN | 0.61 | 0.74 | 0.99 |
| 12-28 13:16 | +10 stop | NEAR | UP | 0.54 | 0.80 | 2.30 |
| 12-28 13:16 | +20 | NEAR | UP | 0.54 | 0.80 | 2.30 |
| 12-28 13:16 | +15 | NEAR | UP | 0.54 | 0.80 | 2.30 |
| 12-28 13:16 | +10 | NEAR | UP | 0.54 | 0.80 | 2.30 |
| 12-28 13:16 | +5 | NEAR | UP | 0.54 | 0.59 | 0.15 |
| 12-28 13:16 | +10 stop | XRP | DOWN | 0.61 | 0.43 | -2.15 |
| 12-28 13:16 | +20 | XRP | DOWN | 0.62 | open |  |
| 12-28 13:16 | +15 | XRP | DOWN | 0.62 | open |  |
| 12-28 13:16 | +10 | XRP | DOWN | 0.62 | 0.74 | 0.89 |
| 12-28 13:16 | +5 | XRP | DOWN | 0.61 | 0.66 | 0.17 |
| 12-28 13:15 | +10 stop | BNB | DOWN | 0.71 | 0.49 | -2.53 |
| 12-28 13:15 | +20 | BNB | DOWN | 0.71 | open |  |
| 12-28 13:15 | +15 | BNB | DOWN | 0.71 | open |  |
| 12-28 13:15 | +10 | BNB | DOWN | 0.71 | open |  |
| 12-28 13:15 | +5 | BNB | DOWN | 0.71 | open |  |
| 12-28 13:15 | +10 stop | DOGE | DOWN | 0.67 | 0.45 | -2.54 |
| 12-28 13:15 | +20 | DOGE | DOWN | 0.67 | open |  |
| 12-28 13:15 | +15 | DOGE | DOWN | 0.67 | open |  |
| 12-28 13:15 | +10 | DOGE | DOWN | 0.67 | open |  |
