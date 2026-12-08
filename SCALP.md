# Range-Scalp Bot

*Updated Tue Dec 08 19:41 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 82569 | 72002 | 10567 (197) | 5 | $-22477.29 | -4.3% |
| **+10¢** | 61352 | 48979 | 12373 (245) | 6 | $-21329.95 | -5.5% |
| **+15¢** | 51377 | 38062 | 13315 (310) | 6 | $-19248.93 | -6.0% |
| **+20¢** | 45738 | 31729 | 14009 (385) | 6 | $-17441.93 | -6.1% |
| **+10¢ (15¢ stop)** | 100283 | 100020 | 263 (157) | 0 | $-37083.26 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-08 19:38 | +10 stop | DOGE | UP | 0.69 | 0.86 | 1.47 |
| 12-08 19:37 | +10 stop | HYPE | DOWN | 0.53 | 0.26 | -3.02 |
| 12-08 19:37 | +10 | HYPE | DOWN | 0.52 | open |  |
| 12-08 19:37 | +5 | HYPE | DOWN | 0.53 | 0.58 | 0.14 |
| 12-08 19:36 | +15 | ETH | DOWN | 0.66 | open |  |
| 12-08 19:36 | +5 | ETH | DOWN | 0.66 | open |  |
| 12-08 19:36 | +10 stop | XRP | DOWN | 0.64 | 0.39 | -2.84 |
| 12-08 19:36 | +20 | XRP | DOWN | 0.64 | open |  |
| 12-08 19:36 | +15 | XRP | DOWN | 0.64 | open |  |
| 12-08 19:36 | +10 | XRP | DOWN | 0.64 | open |  |
| 12-08 19:36 | +5 | XRP | DOWN | 0.64 | open |  |
| 12-08 19:36 | +20 | BNB | DOWN | 0.63 | open |  |
| 12-08 19:36 | +15 | BNB | DOWN | 0.63 | open |  |
| 12-08 19:36 | +5 | BNB | DOWN | 0.63 | open |  |
| 12-08 19:36 | +10 stop | DOGE | DOWN | 0.67 | 0.46 | -2.44 |
| 12-08 19:36 | +10 | DOGE | DOWN | 0.68 | open |  |
| 12-08 19:36 | +5 | DOGE | DOWN | 0.68 | open |  |
| 12-08 19:34 | +10 stop | BTC | DOWN | 0.69 | 0.49 | -2.33 |
| 12-08 19:34 | +10 stop | ZEC | DOWN | 0.68 | 0.50 | -2.14 |
| 12-08 19:34 | +20 | ZEC | DOWN | 0.68 | open |  |
| 12-08 19:34 | +15 | ZEC | DOWN | 0.68 | open |  |
| 12-08 19:34 | +10 | ZEC | DOWN | 0.69 | open |  |
| 12-08 19:34 | +5 | ZEC | DOWN | 0.67 | open |  |
| 12-08 19:34 | +10 stop | SOL | DOWN | 0.63 | 0.45 | -2.15 |
| 12-08 19:34 | +10 stop | ETH | DOWN | 0.70 | 0.39 | -3.42 |
| 12-08 19:34 | +10 | ETH | DOWN | 0.70 | open |  |
| 12-08 19:34 | +10 stop | NEAR | DOWN | 0.50 | 0.31 | -2.23 |
| 12-08 19:34 | +10 stop | BNB | DOWN | 0.70 | 0.39 | -3.42 |
| 12-08 19:34 | +10 | BNB | DOWN | 0.70 | open |  |
| 12-08 19:34 | +10 stop | HYPE | DOWN | 0.67 | 0.79 | 0.92 |
| 12-08 19:34 | +20 | HYPE | DOWN | 0.67 | open |  |
| 12-08 19:34 | +15 | HYPE | DOWN | 0.67 | open |  |
| 12-08 19:34 | +10 | HYPE | DOWN | 0.67 | 0.79 | 0.92 |
| 12-08 19:34 | +5 | HYPE | DOWN | 0.67 | 0.74 | 0.40 |
| 12-08 19:34 | +5 | BNB | DOWN | 0.69 | 0.76 | 0.42 |
| 12-08 19:33 | +5 | ETH | DOWN | 0.69 | 0.74 | 0.21 |
| 12-08 19:33 | +5 | XRP | DOWN | 0.63 | 0.71 | 0.50 |
| 12-08 19:32 | +10 stop | SOL | UP | 0.65 | 0.50 | -1.84 |
| 12-08 19:32 | +20 | SOL | UP | 0.65 | 0.93 | 2.61 |
| 12-08 19:32 | +15 | SOL | UP | 0.65 | 0.93 | 2.61 |
