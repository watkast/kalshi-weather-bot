# Range-Scalp Bot

*Updated Mon Dec 21 06:36 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 94416 | 82362 | 12054 (246) | 4 | $-25312.46 | -4.3% |
| **+10¢** | 69960 | 55856 | 14104 (303) | 4 | $-23953.01 | -5.4% |
| **+15¢** | 58542 | 43372 | 15170 (385) | 3 | $-21459.53 | -5.8% |
| **+20¢** | 52076 | 36126 | 15950 (470) | 5 | $-19313.69 | -5.9% |
| **+10¢ (15¢ stop)** | 114063 | 113735 | 328 (198) | 3 | $-41273.66 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-21 06:34 | +5 | SOL | UP | 0.71 | open |  |
| 12-21 06:33 | +10 stop | NEAR | UP | 0.69 | open |  |
| 12-21 06:33 | +10 | NEAR | UP | 0.69 | open |  |
| 12-21 06:33 | +5 | NEAR | UP | 0.69 | open |  |
| 12-21 06:33 | +10 stop | ZEC | UP | 0.71 | open |  |
| 12-21 06:33 | +10 | ZEC | UP | 0.71 | open |  |
| 12-21 06:33 | +5 | ZEC | UP | 0.71 | open |  |
| 12-21 06:32 | +10 stop | HYPE | UP | 0.57 | 0.72 | 1.17 |
| 12-21 06:31 | +10 stop | DOGE | UP | 0.69 | 0.84 | 1.26 |
| 12-21 06:31 | +20 | DOGE | UP | 0.68 | 0.88 | 1.76 |
| 12-21 06:31 | +15 | DOGE | UP | 0.68 | 0.84 | 1.34 |
| 12-21 06:31 | +10 | DOGE | UP | 0.68 | 0.84 | 1.34 |
| 12-21 06:31 | +5 | DOGE | UP | 0.68 | 0.84 | 1.34 |
| 12-21 06:31 | +10 stop | SOL | UP | 0.71 | open |  |
| 12-21 06:31 | +20 | SOL | UP | 0.71 | open |  |
| 12-21 06:31 | +15 | SOL | UP | 0.71 | open |  |
| 12-21 06:31 | +10 stop | NEAR | UP | 0.63 | 0.77 | 1.10 |
| 12-21 06:31 | +20 | NEAR | UP | 0.63 | open |  |
| 12-21 06:31 | +15 | NEAR | UP | 0.63 | open |  |
| 12-21 06:31 | +10 | NEAR | UP | 0.63 | 0.77 | 1.10 |
| 12-21 06:31 | +5 | NEAR | UP | 0.63 | 0.77 | 1.10 |
| 12-21 06:31 | +10 stop | XRP | UP | 0.62 | 0.83 | 1.83 |
| 12-21 06:31 | +20 | XRP | UP | 0.62 | 0.83 | 1.83 |
| 12-21 06:31 | +15 | XRP | UP | 0.62 | 0.83 | 1.83 |
| 12-21 06:31 | +10 | XRP | UP | 0.62 | 0.83 | 1.83 |
| 12-21 06:31 | +5 | XRP | UP | 0.62 | 0.67 | 0.17 |
| 12-21 06:31 | +10 stop | HYPE | DOWN | 0.60 | 0.42 | -2.13 |
| 12-21 06:31 | +20 | HYPE | DOWN | 0.60 | open |  |
| 12-21 06:31 | +15 | HYPE | DOWN | 0.60 | open |  |
| 12-21 06:31 | +10 | HYPE | DOWN | 0.60 | open |  |
| 12-21 06:31 | +5 | HYPE | DOWN | 0.60 | open |  |
| 12-21 06:31 | +10 stop | ETH | UP | 0.62 | 0.73 | 0.79 |
| 12-21 06:31 | +20 | ETH | UP | 0.62 | 0.82 | 1.72 |
| 12-21 06:31 | +15 | ETH | UP | 0.62 | 0.79 | 1.41 |
| 12-21 06:31 | +10 | ETH | UP | 0.62 | 0.73 | 0.79 |
| 12-21 06:31 | +5 | ETH | UP | 0.62 | 0.73 | 0.79 |
| 12-21 06:31 | +10 stop | BNB | UP | 0.66 | 0.76 | 0.71 |
| 12-21 06:31 | +20 | BNB | UP | 0.66 | 0.87 | 1.86 |
| 12-21 06:31 | +15 | BNB | UP | 0.67 | 0.83 | 1.34 |
| 12-21 06:31 | +10 | BNB | UP | 0.68 | 0.79 | 0.82 |
