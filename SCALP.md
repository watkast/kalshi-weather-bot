# Range-Scalp Bot

*Updated Tue Dec 29 05:11 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 105297 | 91867 | 13430 (277) | 4 | $-28251.83 | -4.3% |
| **+10¢** | 77829 | 62090 | 15739 (343) | 6 | $-26950.82 | -5.5% |
| **+15¢** | 65090 | 48176 | 16914 (427) | 6 | $-24145.87 | -5.9% |
| **+20¢** | 57936 | 40144 | 17792 (528) | 6 | $-21709.49 | -6.0% |
| **+10¢ (15¢ stop)** | 126693 | 126319 | 374 (222) | 1 | $-44823.96 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-29 05:11 | +10 stop | BTC | UP | 0.69 | open |  |
| 12-29 05:10 | +5 | BTC | UP | 0.71 | 0.77 | 0.32 |
| 12-29 05:08 | +5 | BNB | DOWN | 0.68 | open |  |
| 12-29 05:07 | +10 stop | BNB | DOWN | 0.69 | 0.37 | -3.52 |
| 12-29 05:07 | +20 | BNB | DOWN | 0.69 | open |  |
| 12-29 05:07 | +15 | BNB | DOWN | 0.69 | open |  |
| 12-29 05:07 | +10 | BNB | DOWN | 0.70 | open |  |
| 12-29 05:07 | +5 | BNB | DOWN | 0.70 | 0.78 | 0.52 |
| 12-29 05:07 | +10 stop | DOGE | DOWN | 0.68 | 0.53 | -1.84 |
| 12-29 05:07 | +20 | DOGE | DOWN | 0.68 | open |  |
| 12-29 05:07 | +15 | DOGE | DOWN | 0.68 | open |  |
| 12-29 05:07 | +10 | DOGE | DOWN | 0.68 | open |  |
| 12-29 05:07 | +5 | DOGE | DOWN | 0.68 | open |  |
| 12-29 05:07 | +10 stop | SOL | DOWN | 0.68 | 0.34 | -3.72 |
| 12-29 05:07 | +20 | SOL | DOWN | 0.68 | open |  |
| 12-29 05:07 | +15 | SOL | DOWN | 0.68 | open |  |
| 12-29 05:07 | +10 | SOL | DOWN | 0.68 | open |  |
| 12-29 05:07 | +5 | SOL | DOWN | 0.68 | open |  |
| 12-29 05:07 | +10 stop | ZEC | UP | 0.67 | 0.78 | 0.81 |
| 12-29 05:06 | +10 stop | ZEC | DOWN | 0.46 | 0.59 | 0.95 |
| 12-29 05:06 | +10 stop | BTC | DOWN | 0.68 | 0.36 | -3.53 |
| 12-29 05:06 | +20 | BTC | DOWN | 0.68 | open |  |
| 12-29 05:06 | +15 | BTC | DOWN | 0.67 | open |  |
| 12-29 05:06 | +10 | BTC | DOWN | 0.67 | open |  |
| 12-29 05:06 | +5 | BTC | DOWN | 0.68 | 0.73 | 0.20 |
| 12-29 05:06 | +10 stop | ETH | DOWN | 0.56 | 0.28 | -3.13 |
| 12-29 05:06 | +20 | ETH | DOWN | 0.56 | open |  |
| 12-29 05:06 | +15 | ETH | DOWN | 0.56 | open |  |
| 12-29 05:06 | +10 | ETH | DOWN | 0.56 | open |  |
| 12-29 05:06 | +5 | ETH | DOWN | 0.56 | 0.61 | 0.15 |
| 12-29 05:04 | +5 | ZEC | DOWN | 0.69 | open |  |
| 12-29 05:03 | +10 stop | ZEC | DOWN | 0.68 | 0.44 | -2.74 |
| 12-29 05:03 | +20 | ZEC | DOWN | 0.68 | open |  |
| 12-29 05:03 | +15 | ZEC | DOWN | 0.68 | open |  |
| 12-29 05:03 | +10 | ZEC | DOWN | 0.68 | open |  |
| 12-29 05:03 | +5 | ZEC | DOWN | 0.68 | 0.77 | 0.61 |
| 12-29 04:57 | +10 stop | DOGE | DOWN | 0.54 | 0.72 | 1.47 |
| 12-29 04:57 | +10 stop | HYPE | UP | 0.33 | 0.61 | 2.47 |
| 12-29 04:56 | +10 stop | NEAR | UP | 0.69 | 0.54 | -1.83 |
| 12-29 04:56 | +10 stop | XRP | DOWN | 0.61 | 0.20 | -4.39 |
