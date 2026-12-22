# Range-Scalp Bot

*Updated Tue Dec 22 17:58 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 96189 | 83907 | 12282 (251) | 5 | $-25850.68 | -4.3% |
| **+10¢** | 71214 | 56846 | 14368 (307) | 6 | $-24477.70 | -5.5% |
| **+15¢** | 59605 | 44149 | 15456 (391) | 6 | $-21947.80 | -5.9% |
| **+20¢** | 52991 | 36735 | 16256 (481) | 9 | $-19820.57 | -6.0% |
| **+10¢ (15¢ stop)** | 116100 | 115758 | 342 (203) | 1 | $-41911.33 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 17:57 | +10 stop | BTC | DOWN | 0.65 | open |  |
| 12-22 17:57 | +10 | BTC | DOWN | 0.65 | open |  |
| 12-22 17:57 | +5 | BTC | DOWN | 0.65 | open |  |
| 12-22 17:56 | +10 stop | ETH | DOWN | 0.70 | 0.50 | -2.33 |
| 12-22 17:56 | +10 stop | DOGE | DOWN | 0.69 | 0.53 | -1.93 |
| 12-22 17:56 | +10 stop | BTC | UP | 0.41 | 0.61 | 1.66 |
| 12-22 17:56 | +10 | BTC | UP | 0.42 | 0.61 | 1.55 |
| 12-22 17:56 | +5 | BTC | UP | 0.42 | 0.61 | 1.55 |
| 12-22 17:55 | +10 stop | ETH | UP | 0.70 | 0.43 | -3.03 |
| 12-22 17:55 | +20 | ETH | UP | 0.70 | open |  |
| 12-22 17:55 | +15 | ETH | UP | 0.70 | open |  |
| 12-22 17:55 | +10 | ETH | UP | 0.70 | open |  |
| 12-22 17:55 | +5 | ETH | UP | 0.71 | open |  |
| 12-22 17:55 | +10 stop | BTC | UP | 0.66 | 0.78 | 0.91 |
| 12-22 17:55 | +20 | BTC | UP | 0.66 | open |  |
| 12-22 17:55 | +15 | BTC | UP | 0.66 | open |  |
| 12-22 17:55 | +10 | BTC | UP | 0.66 | 0.78 | 0.91 |
| 12-22 17:55 | +5 | BTC | UP | 0.66 | 0.78 | 0.91 |
| 12-22 17:55 | +10 stop | BNB | DOWN | 0.64 | 0.77 | 1.00 |
| 12-22 17:55 | +10 stop | XRP | UP | 0.52 | 0.27 | -2.82 |
| 12-22 17:55 | +20 | XRP | UP | 0.52 | open |  |
| 12-22 17:55 | +15 | XRP | UP | 0.52 | 0.71 | 1.57 |
| 12-22 17:55 | +10 | XRP | UP | 0.52 | 0.71 | 1.57 |
| 12-22 17:55 | +5 | XRP | UP | 0.52 | 0.61 | 0.55 |
| 12-22 17:54 | +10 stop | DOGE | UP | 0.54 | 0.30 | -2.73 |
| 12-22 17:54 | +10 | DOGE | UP | 0.54 | open |  |
| 12-22 17:54 | +5 | DOGE | UP | 0.54 | 0.62 | 0.45 |
| 12-22 17:54 | +10 stop | BNB | UP | 0.70 | 0.54 | -1.93 |
| 12-22 17:54 | +20 | BNB | UP | 0.69 | open |  |
| 12-22 17:54 | +15 | BNB | UP | 0.69 | open |  |
| 12-22 17:54 | +10 | BNB | UP | 0.68 | open |  |
| 12-22 17:54 | +5 | BNB | UP | 0.67 | open |  |
| 12-22 17:53 | +10 stop | DOGE | UP | 0.59 | 0.69 | 0.68 |
| 12-22 17:53 | +15 | DOGE | UP | 0.59 | open |  |
| 12-22 17:53 | +10 | DOGE | UP | 0.59 | 0.69 | 0.68 |
| 12-22 17:53 | +5 | DOGE | UP | 0.59 | 0.69 | 0.68 |
| 12-22 17:53 | +10 stop | NEAR | DOWN | 0.70 | 0.85 | 1.27 |
| 12-22 17:53 | +15 | NEAR | DOWN | 0.70 | 0.85 | 1.27 |
| 12-22 17:53 | +10 | NEAR | DOWN | 0.70 | 0.85 | 1.27 |
| 12-22 17:53 | +5 | NEAR | DOWN | 0.70 | 0.77 | 0.43 |
