# Range-Scalp Bot

*Updated Sat Dec 19 15:14 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 91737 | 80031 | 11706 (236) | 6 | $-24601.70 | -4.3% |
| **+10¢** | 68012 | 54314 | 13698 (293) | 6 | $-23197.65 | -5.4% |
| **+15¢** | 56930 | 42188 | 14742 (374) | 7 | $-20832.51 | -5.8% |
| **+20¢** | 50651 | 35155 | 15496 (458) | 7 | $-18693.29 | -5.9% |
| **+10¢ (15¢ stop)** | 110912 | 110599 | 313 (189) | 1 | $-40203.77 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 15:13 | +5 | XRP | DOWN | 0.65 | 0.76 | 0.81 |
| 12-19 15:13 | +10 stop | XRP | DOWN | 0.69 | open |  |
| 12-19 15:11 | +5 | XRP | DOWN | 0.56 | 0.66 | 0.66 |
| 12-19 15:10 | +5 | XRP | DOWN | 0.54 | 0.65 | 0.76 |
| 12-19 15:10 | +10 stop | XRP | DOWN | 0.65 | 0.46 | -2.24 |
| 12-19 15:09 | +5 | HYPE | DOWN | 0.60 | 0.65 | 0.17 |
| 12-19 15:08 | +10 stop | HYPE | UP | 0.53 | 0.34 | -2.24 |
| 12-19 15:08 | +10 stop | SOL | UP | 0.67 | 0.82 | 1.23 |
| 12-19 15:07 | +10 stop | DOGE | UP | 0.62 | 0.74 | 0.90 |
| 12-19 15:06 | +10 stop | NEAR | UP | 0.68 | 0.79 | 0.82 |
| 12-19 15:06 | +10 stop | XRP | UP | 0.58 | 0.68 | 0.66 |
| 12-19 15:05 | +10 stop | HYPE | UP | 0.61 | 0.72 | 0.78 |
| 12-19 15:05 | +10 stop | SOL | DOWN | 0.61 | 0.45 | -1.95 |
| 12-19 15:05 | +20 | SOL | DOWN | 0.61 | 0.84 | 2.03 |
| 12-19 15:05 | +15 | SOL | DOWN | 0.61 | 0.84 | 2.03 |
| 12-19 15:05 | +10 | SOL | DOWN | 0.61 | 0.84 | 2.03 |
| 12-19 15:05 | +5 | SOL | DOWN | 0.61 | 0.84 | 2.03 |
| 12-19 15:04 | +10 stop | BNB | UP | 0.67 | 0.78 | 0.81 |
| 12-19 15:04 | +10 stop | XRP | DOWN | 0.62 | 0.47 | -1.85 |
| 12-19 15:04 | +10 | XRP | DOWN | 0.62 | 0.76 | 1.10 |
| 12-19 15:04 | +5 | XRP | DOWN | 0.63 | 0.69 | 0.28 |
| 12-19 15:03 | +15 | ZEC | DOWN | 0.66 | open |  |
| 12-19 15:03 | +5 | BNB | DOWN | 0.62 | open |  |
| 12-19 15:03 | +5 | DOGE | DOWN | 0.63 | open |  |
| 12-19 15:03 | +5 | BTC | DOWN | 0.60 | open |  |
| 12-19 15:03 | +10 stop | ZEC | DOWN | 0.68 | 0.31 | -4.01 |
| 12-19 15:03 | +10 | ZEC | DOWN | 0.68 | open |  |
| 12-19 15:03 | +5 | ZEC | DOWN | 0.66 | open |  |
| 12-19 15:03 | +10 stop | DOGE | DOWN | 0.61 | 0.43 | -2.15 |
| 12-19 15:03 | +10 | DOGE | DOWN | 0.61 | open |  |
| 12-19 15:03 | +5 | DOGE | DOWN | 0.61 | 0.66 | 0.17 |
| 12-19 15:02 | +10 stop | BTC | DOWN | 0.55 | 0.34 | -2.44 |
| 12-19 15:02 | +20 | BTC | DOWN | 0.55 | open |  |
| 12-19 15:02 | +15 | BTC | DOWN | 0.55 | open |  |
| 12-19 15:02 | +10 | BTC | DOWN | 0.54 | open |  |
| 12-19 15:02 | +5 | BTC | DOWN | 0.54 | 0.59 | 0.15 |
| 12-19 15:01 | +10 stop | ZEC | DOWN | 0.51 | 0.63 | 0.85 |
| 12-19 15:01 | +20 | ZEC | DOWN | 0.51 | open |  |
| 12-19 15:01 | +15 | ZEC | DOWN | 0.51 | 0.69 | 1.47 |
| 12-19 15:01 | +10 | ZEC | DOWN | 0.51 | 0.63 | 0.85 |
