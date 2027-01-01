# Range-Scalp Bot

*Updated Fri Jan 01 09:47 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 109399 | 95430 | 13969 (291) | 1 | $-29424.27 | -4.3% |
| **+10¢** | 80865 | 64492 | 16373 (362) | 4 | $-28065.86 | -5.5% |
| **+15¢** | 67598 | 49993 | 17605 (457) | 5 | $-25256.33 | -6.0% |
| **+20¢** | 60149 | 41645 | 18504 (560) | 6 | $-22643.02 | -6.0% |
| **+10¢ (15¢ stop)** | 131515 | 131119 | 396 (239) | 4 | $-46463.44 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-01 09:47 | +5 | HYPE | UP | 0.69 | open |  |
| 01-01 09:46 | +10 stop | BNB | UP | 0.70 | open |  |
| 01-01 09:46 | +20 | BNB | UP | 0.71 | open |  |
| 01-01 09:46 | +15 | BNB | UP | 0.71 | open |  |
| 01-01 09:46 | +10 | BNB | UP | 0.71 | open |  |
| 01-01 09:46 | +5 | BNB | UP | 0.71 | 0.78 | 0.42 |
| 01-01 09:46 | +10 stop | BTC | UP | 0.71 | open |  |
| 01-01 09:46 | +20 | BTC | UP | 0.71 | open |  |
| 01-01 09:46 | +15 | BTC | UP | 0.71 | open |  |
| 01-01 09:46 | +10 | BTC | UP | 0.71 | open |  |
| 01-01 09:46 | +5 | BTC | UP | 0.71 | 0.79 | 0.53 |
| 01-01 09:46 | +10 stop | DOGE | UP | 0.64 | 0.76 | 0.90 |
| 01-01 09:46 | +20 | DOGE | UP | 0.64 | open |  |
| 01-01 09:46 | +15 | DOGE | UP | 0.64 | open |  |
| 01-01 09:46 | +10 | DOGE | UP | 0.64 | 0.76 | 0.90 |
| 01-01 09:46 | +5 | DOGE | UP | 0.64 | 0.71 | 0.38 |
| 01-01 09:46 | +10 stop | ETH | UP | 0.67 | 0.77 | 0.71 |
| 01-01 09:46 | +20 | ETH | UP | 0.67 | open |  |
| 01-01 09:46 | +15 | ETH | UP | 0.67 | 0.83 | 1.34 |
| 01-01 09:46 | +10 | ETH | UP | 0.67 | 0.77 | 0.71 |
| 01-01 09:46 | +5 | ETH | UP | 0.67 | 0.77 | 0.71 |
| 01-01 09:46 | +10 stop | HYPE | UP | 0.62 | open |  |
| 01-01 09:46 | +20 | HYPE | UP | 0.62 | open |  |
| 01-01 09:46 | +15 | HYPE | UP | 0.62 | open |  |
| 01-01 09:46 | +10 | HYPE | UP | 0.62 | open |  |
| 01-01 09:46 | +5 | HYPE | UP | 0.62 | 0.67 | 0.17 |
| 01-01 09:46 | +10 stop | ZEC | UP | 0.63 | open |  |
| 01-01 09:46 | +20 | ZEC | UP | 0.63 | open |  |
| 01-01 09:46 | +15 | ZEC | UP | 0.63 | open |  |
| 01-01 09:46 | +10 | ZEC | UP | 0.63 | open |  |
| 01-01 09:46 | +5 | ZEC | UP | 0.63 | 0.70 | 0.38 |
| 01-01 09:43 | +10 stop | BTC | UP | 0.26 | 0.54 | 2.48 |
| 01-01 09:43 | +15 | BTC | UP | 0.26 | 0.54 | 2.48 |
| 01-01 09:43 | +10 | BTC | UP | 0.26 | 0.54 | 2.48 |
| 01-01 09:43 | +5 | BTC | UP | 0.27 | 0.54 | 2.38 |
| 01-01 09:42 | +10 stop | BTC | DOWN | 0.51 | 0.32 | -2.24 |
| 01-01 09:41 | +10 stop | ZEC | DOWN | 0.67 | 0.84 | 1.44 |
| 01-01 09:41 | +10 stop | ZEC | DOWN | 0.49 | 0.67 | 1.46 |
| 01-01 09:39 | +10 stop | BTC | UP | 0.66 | 0.42 | -2.74 |
| 01-01 09:39 | +10 | BTC | UP | 0.66 | 0.78 | 0.91 |
