# Range-Scalp Bot

*Updated Tue Dec 08 10:58 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 82524 | 71969 | 10555 (196) | 5 | $-22431.06 | -4.3% |
| **+10¢** | 61311 | 48959 | 12352 (244) | 9 | $-21232.50 | -5.5% |
| **+15¢** | 51343 | 38051 | 13292 (309) | 9 | $-19137.64 | -5.9% |
| **+20¢** | 45706 | 31720 | 13986 (384) | 9 | $-17329.89 | -6.0% |
| **+10¢ (15¢ stop)** | 100234 | 99972 | 262 (156) | 0 | $-37044.85 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-08 10:51 | +10 stop | ZEC | UP | 0.68 | 0.78 | 0.71 |
| 12-08 10:51 | +5 | ZEC | UP | 0.70 | 0.78 | 0.52 |
| 12-08 10:51 | +10 stop | BTC | UP | 0.64 | 0.77 | 1.00 |
| 12-08 10:51 | +5 | BTC | UP | 0.64 | 0.77 | 1.00 |
| 12-08 10:49 | +10 stop | DOGE | UP | 0.56 | 0.70 | 1.04 |
| 12-08 10:49 | +10 stop | NEAR | UP | 0.63 | 0.75 | 0.89 |
| 12-08 10:49 | +10 stop | SOL | UP | 0.66 | 0.78 | 0.91 |
| 12-08 10:49 | +10 stop | ZEC | UP | 0.66 | 0.48 | -2.11 |
| 12-08 10:49 | +10 stop | XRP | UP | 0.69 | 0.79 | 0.73 |
| 12-08 10:48 | +5 | SOL | UP | 0.63 | 0.69 | 0.28 |
| 12-08 10:48 | +10 stop | ETH | UP | 0.63 | 0.73 | 0.69 |
| 12-08 10:48 | +5 | BNB | DOWN | 0.64 | open |  |
| 12-08 10:48 | +5 | ZEC | UP | 0.61 | 0.67 | 0.27 |
| 12-08 10:48 | +5 | BTC | DOWN | 0.49 | 0.55 | 0.24 |
| 12-08 10:48 | +5 | HYPE | UP | 0.60 | 0.75 | 1.19 |
| 12-08 10:48 | +5 | DOGE | DOWN | 0.52 | open |  |
| 12-08 10:48 | +10 stop | BNB | DOWN | 0.63 | 0.47 | -1.95 |
| 12-08 10:48 | +20 | BNB | DOWN | 0.62 | open |  |
| 12-08 10:48 | +15 | BNB | DOWN | 0.62 | open |  |
| 12-08 10:48 | +10 | BNB | DOWN | 0.62 | open |  |
| 12-08 10:48 | +5 | BNB | DOWN | 0.62 | 0.67 | 0.17 |
| 12-08 10:47 | +5 | BTC | DOWN | 0.58 | 0.63 | 0.15 |
| 12-08 10:46 | +10 stop | BTC | DOWN | 0.60 | 0.42 | -2.15 |
| 12-08 10:46 | +20 | BTC | DOWN | 0.60 | open |  |
| 12-08 10:46 | +15 | BTC | DOWN | 0.58 | open |  |
| 12-08 10:46 | +10 | BTC | DOWN | 0.58 | open |  |
| 12-08 10:46 | +5 | BTC | DOWN | 0.58 | 0.63 | 0.15 |
| 12-08 10:46 | +10 stop | DOGE | DOWN | 0.65 | 0.50 | -1.84 |
| 12-08 10:46 | +20 | DOGE | DOWN | 0.65 | open |  |
| 12-08 10:46 | +15 | DOGE | DOWN | 0.65 | open |  |
| 12-08 10:46 | +10 | DOGE | DOWN | 0.65 | open |  |
| 12-08 10:46 | +5 | DOGE | DOWN | 0.65 | 0.70 | 0.19 |
| 12-08 10:46 | +10 stop | XRP | DOWN | 0.63 | 0.46 | -2.05 |
| 12-08 10:46 | +20 | XRP | DOWN | 0.65 | open |  |
| 12-08 10:46 | +15 | XRP | DOWN | 0.64 | open |  |
| 12-08 10:46 | +10 | XRP | DOWN | 0.64 | open |  |
| 12-08 10:46 | +5 | XRP | DOWN | 0.64 | open |  |
| 12-08 10:46 | +10 stop | SOL | DOWN | 0.52 | 0.37 | -1.85 |
| 12-08 10:46 | +20 | SOL | DOWN | 0.52 | open |  |
| 12-08 10:46 | +15 | SOL | DOWN | 0.50 | open |  |
