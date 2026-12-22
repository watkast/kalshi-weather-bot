# Range-Scalp Bot

*Updated Tue Dec 22 00:42 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 95362 | 83192 | 12170 (250) | 7 | $-25538.01 | -4.3% |
| **+10¢** | 70632 | 56397 | 14235 (306) | 7 | $-24136.50 | -5.4% |
| **+15¢** | 59110 | 43796 | 15314 (390) | 7 | $-21620.03 | -5.8% |
| **+20¢** | 52566 | 36463 | 16103 (480) | 7 | $-19442.59 | -5.9% |
| **+10¢ (15¢ stop)** | 115152 | 114821 | 331 (199) | 0 | $-41603.91 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 00:38 | +10 stop | ETH | DOWN | 0.62 | 0.74 | 0.89 |
| 12-22 00:36 | +10 stop | BTC | DOWN | 0.68 | 0.80 | 0.92 |
| 12-22 00:36 | +10 stop | ETH | UP | 0.63 | 0.33 | -3.33 |
| 12-22 00:35 | +10 stop | XRP | DOWN | 0.60 | 0.79 | 1.57 |
| 12-22 00:34 | +10 stop | DOGE | DOWN | 0.67 | 0.80 | 1.02 |
| 12-22 00:34 | +10 stop | BNB | DOWN | 0.68 | 0.81 | 1.03 |
| 12-22 00:34 | +10 stop | SOL | DOWN | 0.60 | 0.74 | 1.09 |
| 12-22 00:34 | +5 | BTC | UP | 0.56 | open |  |
| 12-22 00:33 | +10 stop | ETH | UP | 0.70 | 0.55 | -1.83 |
| 12-22 00:33 | +10 | ETH | UP | 0.70 | open |  |
| 12-22 00:33 | +5 | ETH | UP | 0.70 | open |  |
| 12-22 00:33 | +10 stop | BTC | UP | 0.54 | 0.36 | -2.15 |
| 12-22 00:33 | +20 | BTC | UP | 0.54 | open |  |
| 12-22 00:33 | +5 | BTC | UP | 0.57 | 0.63 | 0.25 |
| 12-22 00:33 | +5 | DOGE | UP | 0.55 | open |  |
| 12-22 00:32 | +10 stop | XRP | UP | 0.66 | 0.48 | -2.14 |
| 12-22 00:32 | +20 | XRP | UP | 0.67 | open |  |
| 12-22 00:32 | +15 | XRP | UP | 0.66 | open |  |
| 12-22 00:32 | +10 | XRP | UP | 0.66 | open |  |
| 12-22 00:32 | +5 | XRP | UP | 0.66 | open |  |
| 12-22 00:31 | +10 stop | ZEC | UP | 0.61 | 0.38 | -2.64 |
| 12-22 00:31 | +10 stop | DOGE | UP | 0.58 | 0.41 | -2.05 |
| 12-22 00:31 | +20 | DOGE | UP | 0.58 | open |  |
| 12-22 00:31 | +15 | DOGE | UP | 0.58 | open |  |
| 12-22 00:31 | +10 | DOGE | UP | 0.59 | open |  |
| 12-22 00:31 | +5 | DOGE | UP | 0.59 | 0.67 | 0.47 |
| 12-22 00:31 | +10 stop | NEAR | UP | 0.71 | 0.53 | -2.13 |
| 12-22 00:31 | +20 | NEAR | UP | 0.71 | open |  |
| 12-22 00:31 | +15 | NEAR | UP | 0.71 | open |  |
| 12-22 00:31 | +10 | NEAR | UP | 0.71 | open |  |
| 12-22 00:31 | +5 | NEAR | UP | 0.71 | open |  |
| 12-22 00:31 | +10 stop | SOL | UP | 0.69 | 0.51 | -2.13 |
| 12-22 00:31 | +20 | SOL | UP | 0.69 | open |  |
| 12-22 00:31 | +15 | SOL | UP | 0.69 | open |  |
| 12-22 00:31 | +10 | SOL | UP | 0.69 | open |  |
| 12-22 00:31 | +5 | SOL | UP | 0.69 | open |  |
| 12-22 00:31 | +10 stop | BNB | UP | 0.65 | 0.44 | -2.44 |
| 12-22 00:31 | +20 | BNB | UP | 0.65 | open |  |
| 12-22 00:31 | +15 | BNB | UP | 0.65 | open |  |
| 12-22 00:31 | +10 | BNB | UP | 0.65 | open |  |
