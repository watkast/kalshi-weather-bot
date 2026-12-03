# Range-Scalp Bot

*Updated Thu Dec 03 01:51 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 77918 | 67949 | 9969 (173) | 8 | $-21258.11 | -4.3% |
| **+10¢** | 57973 | 46312 | 11661 (220) | 8 | $-20031.53 | -5.5% |
| **+15¢** | 48554 | 35998 | 12556 (280) | 8 | $-18059.58 | -5.9% |
| **+20¢** | 43201 | 29989 | 13212 (350) | 8 | $-16395.62 | -6.1% |
| **+10¢ (15¢ stop)** | 94875 | 94646 | 229 (138) | 4 | $-35290.53 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-03 01:50 | +10 stop | SOL | DOWN | 0.65 | open |  |
| 12-03 01:50 | +10 stop | ZEC | DOWN | 0.62 | open |  |
| 12-03 01:50 | +10 stop | XRP | DOWN | 0.61 | open |  |
| 12-03 01:50 | +10 | XRP | DOWN | 0.61 | open |  |
| 12-03 01:50 | +5 | XRP | DOWN | 0.61 | open |  |
| 12-03 01:50 | +10 stop | DOGE | UP | 0.60 | open |  |
| 12-03 01:49 | +10 stop | SOL | DOWN | 0.53 | 0.64 | 0.75 |
| 12-03 01:48 | +10 stop | ETH | DOWN | 0.67 | 0.50 | -2.04 |
| 12-03 01:48 | +10 stop | BNB | DOWN | 0.60 | 0.45 | -1.85 |
| 12-03 01:48 | +5 | ETH | DOWN | 0.66 | open |  |
| 12-03 01:48 | +10 stop | BTC | DOWN | 0.62 | 0.46 | -1.95 |
| 12-03 01:47 | +10 stop | DOGE | DOWN | 0.57 | 0.36 | -2.45 |
| 12-03 01:47 | +10 stop | NEAR | DOWN | 0.70 | 0.46 | -2.73 |
| 12-03 01:47 | +10 stop | XRP | DOWN | 0.67 | 0.79 | 0.92 |
| 12-03 01:47 | +10 | XRP | DOWN | 0.67 | 0.79 | 0.92 |
| 12-03 01:47 | +5 | XRP | DOWN | 0.67 | 0.79 | 0.92 |
| 12-03 01:47 | +10 stop | HYPE | DOWN | 0.62 | 0.73 | 0.77 |
| 12-03 01:47 | +20 | HYPE | DOWN | 0.62 | 0.82 | 1.72 |
| 12-03 01:47 | +15 | HYPE | DOWN | 0.62 | 0.79 | 1.41 |
| 12-03 01:47 | +10 | HYPE | DOWN | 0.62 | 0.72 | 0.68 |
| 12-03 01:47 | +5 | HYPE | DOWN | 0.62 | 0.72 | 0.68 |
| 12-03 01:46 | +10 stop | ZEC | DOWN | 0.67 | 0.50 | -2.04 |
| 12-03 01:46 | +20 | ZEC | DOWN | 0.67 | open |  |
| 12-03 01:46 | +15 | ZEC | DOWN | 0.67 | open |  |
| 12-03 01:46 | +10 | ZEC | DOWN | 0.67 | open |  |
| 12-03 01:46 | +5 | ZEC | DOWN | 0.67 | open |  |
| 12-03 01:46 | +10 stop | SOL | UP | 0.53 | 0.32 | -2.44 |
| 12-03 01:46 | +20 | SOL | UP | 0.55 | open |  |
| 12-03 01:46 | +15 | SOL | UP | 0.56 | open |  |
| 12-03 01:46 | +10 | SOL | UP | 0.56 | open |  |
| 12-03 01:46 | +5 | SOL | UP | 0.56 | open |  |
| 12-03 01:45 | +10 stop | XRP | UP | 0.56 | 0.69 | 0.97 |
| 12-03 01:45 | +20 | XRP | UP | 0.56 | open |  |
| 12-03 01:45 | +15 | XRP | UP | 0.56 | open |  |
| 12-03 01:45 | +10 | XRP | UP | 0.56 | 0.69 | 0.97 |
| 12-03 01:45 | +5 | XRP | UP | 0.57 | 0.69 | 0.87 |
| 12-03 01:45 | +10 stop | ETH | UP | 0.56 | 0.41 | -1.85 |
| 12-03 01:45 | +20 | ETH | UP | 0.56 | open |  |
| 12-03 01:45 | +15 | ETH | UP | 0.56 | open |  |
| 12-03 01:45 | +10 | ETH | UP | 0.57 | open |  |
