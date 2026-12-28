# Range-Scalp Bot

*Updated Mon Dec 28 08:21 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 104480 | 91185 | 13295 (271) | 7 | $-27845.59 | -4.2% |
| **+10¢** | 77228 | 61642 | 15586 (331) | 8 | $-26584.97 | -5.5% |
| **+15¢** | 64594 | 47847 | 16747 (415) | 8 | $-23731.78 | -5.9% |
| **+20¢** | 57492 | 39870 | 17622 (515) | 5 | $-21332.05 | -5.9% |
| **+10¢ (15¢ stop)** | 125715 | 125348 | 367 (219) | 2 | $-44533.40 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-28 08:21 | +10 stop | ZEC | UP | 0.58 | open |  |
| 12-28 08:21 | +15 | ZEC | UP | 0.58 | open |  |
| 12-28 08:20 | +10 stop | HYPE | UP | 0.59 | 0.69 | 0.68 |
| 12-28 08:20 | +5 | HYPE | UP | 0.62 | 0.69 | 0.41 |
| 12-28 08:19 | +20 | BNB | UP | 0.63 | 0.83 | 1.73 |
| 12-28 08:19 | +20 | BTC | UP | 0.55 | 0.83 | 2.52 |
| 12-28 08:19 | +5 | DOGE | DOWN | 0.71 | open |  |
| 12-28 08:19 | +10 stop | ETH | UP | 0.63 | 0.78 | 1.20 |
| 12-28 08:19 | +20 | ETH | UP | 0.63 | open |  |
| 12-28 08:19 | +10 stop | BTC | UP | 0.57 | 0.74 | 1.38 |
| 12-28 08:19 | +5 | ZEC | DOWN | 0.66 | open |  |
| 12-28 08:19 | +10 stop | BNB | UP | 0.66 | 0.78 | 0.91 |
| 12-28 08:19 | +5 | HYPE | DOWN | 0.44 | 0.55 | 0.74 |
| 12-28 08:19 | +5 | SOL | DOWN | 0.62 | open |  |
| 12-28 08:19 | +10 stop | HYPE | DOWN | 0.60 | 0.43 | -2.05 |
| 12-28 08:18 | +10 stop | XRP | DOWN | 0.54 | 0.34 | -2.34 |
| 12-28 08:18 | +10 stop | HYPE | UP | 0.45 | 0.55 | 0.64 |
| 12-28 08:18 | +10 stop | NEAR | DOWN | 0.70 | 0.82 | 0.94 |
| 12-28 08:18 | +10 | NEAR | DOWN | 0.69 | 0.82 | 1.04 |
| 12-28 08:18 | +5 | NEAR | DOWN | 0.69 | 0.77 | 0.52 |
| 12-28 08:18 | +5 | SOL | DOWN | 0.52 | 0.61 | 0.55 |
| 12-28 08:17 | +5 | HYPE | DOWN | 0.51 | 0.61 | 0.65 |
| 12-28 08:17 | +5 | ETH | DOWN | 0.54 | open |  |
| 12-28 08:16 | +10 stop | BNB | DOWN | 0.57 | 0.42 | -1.86 |
| 12-28 08:16 | +15 | BNB | DOWN | 0.57 | open |  |
| 12-28 08:16 | +10 | BNB | DOWN | 0.57 | open |  |
| 12-28 08:16 | +5 | BNB | DOWN | 0.58 | open |  |
| 12-28 08:16 | +10 stop | BTC | DOWN | 0.61 | 0.46 | -1.85 |
| 12-28 08:16 | +15 | BTC | DOWN | 0.62 | open |  |
| 12-28 08:16 | +10 | BTC | DOWN | 0.62 | open |  |
| 12-28 08:16 | +5 | BTC | DOWN | 0.62 | open |  |
| 12-28 08:16 | +10 stop | DOGE | DOWN | 0.67 | open |  |
| 12-28 08:16 | +20 | DOGE | DOWN | 0.67 | open |  |
| 12-28 08:16 | +15 | DOGE | DOWN | 0.67 | open |  |
| 12-28 08:16 | +10 | DOGE | DOWN | 0.67 | open |  |
| 12-28 08:16 | +5 | DOGE | DOWN | 0.66 | 0.72 | 0.29 |
| 12-28 08:16 | +10 stop | ETH | DOWN | 0.54 | 0.32 | -2.54 |
| 12-28 08:16 | +15 | ETH | DOWN | 0.53 | open |  |
| 12-28 08:16 | +10 | ETH | DOWN | 0.53 | open |  |
| 12-28 08:16 | +5 | ETH | DOWN | 0.53 | 0.58 | 0.14 |
