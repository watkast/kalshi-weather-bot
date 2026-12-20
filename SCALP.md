# Range-Scalp Bot

*Updated Sun Dec 20 03:55 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 92616 | 80795 | 11821 (241) | 6 | $-24827.07 | -4.3% |
| **+10¢** | 68664 | 54836 | 13828 (298) | 6 | $-23402.13 | -5.4% |
| **+15¢** | 57475 | 42595 | 14880 (381) | 6 | $-20959.96 | -5.8% |
| **+20¢** | 51124 | 35481 | 15643 (465) | 7 | $-18843.06 | -5.9% |
| **+10¢ (15¢ stop)** | 111968 | 111645 | 323 (194) | 5 | $-40558.05 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 03:55 | +5 | SOL | UP | 0.69 | open |  |
| 12-20 03:54 | +5 | SOL | UP | 0.64 | 0.69 | 0.18 |
| 12-20 03:53 | +10 stop | NEAR | DOWN | 0.60 | 0.71 | 0.78 |
| 12-20 03:53 | +5 | NEAR | DOWN | 0.60 | 0.71 | 0.78 |
| 12-20 03:53 | +10 stop | HYPE | UP | 0.54 | open |  |
| 12-20 03:53 | +10 stop | NEAR | UP | 0.55 | 0.38 | -2.05 |
| 12-20 03:53 | +10 stop | BNB | UP | 0.61 | open |  |
| 12-20 03:53 | +10 stop | BTC | UP | 0.64 | open |  |
| 12-20 03:51 | +5 | SOL | UP | 0.70 | 0.76 | 0.30 |
| 12-20 03:51 | +10 stop | ETH | UP | 0.64 | open |  |
| 12-20 03:51 | +10 stop | HYPE | UP | 0.64 | 0.49 | -1.85 |
| 12-20 03:50 | +10 stop | HYPE | UP | 0.56 | 0.66 | 0.67 |
| 12-20 03:49 | +10 stop | NEAR | UP | 0.58 | 0.70 | 0.87 |
| 12-20 03:48 | +5 | DOGE | UP | 0.64 | 0.69 | 0.18 |
| 12-20 03:48 | +10 stop | BNB | UP | 0.60 | 0.71 | 0.78 |
| 12-20 03:48 | +10 stop | ZEC | UP | 0.70 | 0.82 | 0.94 |
| 12-20 03:48 | +10 stop | ETH | UP | 0.50 | 0.64 | 1.05 |
| 12-20 03:48 | +10 stop | BTC | UP | 0.60 | 0.74 | 1.09 |
| 12-20 03:48 | +10 stop | DOGE | UP | 0.64 | 0.74 | 0.69 |
| 12-20 03:48 | +20 | DOGE | UP | 0.64 | 0.86 | 1.94 |
| 12-20 03:48 | +15 | DOGE | UP | 0.64 | 0.83 | 1.63 |
| 12-20 03:48 | +10 | DOGE | UP | 0.64 | 0.74 | 0.69 |
| 12-20 03:48 | +5 | DOGE | UP | 0.64 | 0.69 | 0.18 |
| 12-20 03:48 | +10 stop | SOL | UP | 0.67 | open |  |
| 12-20 03:48 | +20 | SOL | UP | 0.67 | open |  |
| 12-20 03:48 | +15 | SOL | UP | 0.67 | open |  |
| 12-20 03:48 | +10 | SOL | UP | 0.67 | open |  |
| 12-20 03:48 | +5 | SOL | UP | 0.67 | 0.74 | 0.40 |
| 12-20 03:47 | +5 | HYPE | DOWN | 0.68 | open |  |
| 12-20 03:47 | +10 stop | ZEC | DOWN | 0.52 | 0.34 | -2.14 |
| 12-20 03:47 | +20 | ZEC | DOWN | 0.52 | open |  |
| 12-20 03:47 | +15 | ZEC | DOWN | 0.52 | open |  |
| 12-20 03:47 | +10 | ZEC | DOWN | 0.52 | open |  |
| 12-20 03:47 | +5 | ZEC | DOWN | 0.52 | open |  |
| 12-20 03:47 | +10 stop | BTC | DOWN | 0.54 | 0.38 | -1.95 |
| 12-20 03:47 | +20 | BTC | DOWN | 0.54 | open |  |
| 12-20 03:47 | +15 | BTC | DOWN | 0.54 | open |  |
| 12-20 03:47 | +10 | BTC | DOWN | 0.54 | open |  |
| 12-20 03:47 | +5 | BTC | DOWN | 0.54 | open |  |
| 12-20 03:46 | +10 stop | HYPE | DOWN | 0.64 | 0.43 | -2.45 |
