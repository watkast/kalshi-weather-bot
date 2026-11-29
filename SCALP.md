# Range-Scalp Bot

*Updated Sun Nov 29 01:58 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 75272 | 65682 | 9590 (172) | 1 | $-20148.43 | -4.3% |
| **+10¢** | 56064 | 44876 | 11188 (218) | 1 | $-18680.29 | -5.3% |
| **+15¢** | 46939 | 34889 | 12050 (276) | 1 | $-16716.97 | -5.7% |
| **+20¢** | 41758 | 29077 | 12681 (344) | 2 | $-15063.92 | -5.8% |
| **+10¢ (15¢ stop)** | 91589 | 91369 | 220 (136) | 0 | $-33839.28 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-29 01:56 | +10 stop | BTC | UP | 0.52 | 0.93 | 3.86 |
| 11-29 01:56 | +15 | BTC | UP | 0.51 | 0.93 | 3.96 |
| 11-29 01:56 | +10 | BTC | UP | 0.51 | 0.61 | 0.65 |
| 11-29 01:56 | +5 | BTC | UP | 0.50 | 0.61 | 0.75 |
| 11-29 01:53 | +5 | XRP | UP | 0.54 | 0.73 | 1.58 |
| 11-29 01:52 | +10 stop | BNB | DOWN | 0.58 | 0.74 | 1.28 |
| 11-29 01:52 | +10 stop | NEAR | DOWN | 0.64 | 0.75 | 0.79 |
| 11-29 01:51 | +10 stop | BTC | UP | 0.68 | 0.79 | 0.82 |
| 11-29 01:51 | +20 | BTC | UP | 0.68 | 0.93 | 2.28 |
| 11-29 01:51 | +15 | BTC | UP | 0.68 | 0.87 | 1.66 |
| 11-29 01:51 | +10 | BTC | UP | 0.68 | 0.79 | 0.82 |
| 11-29 01:51 | +5 | BTC | UP | 0.67 | 0.79 | 0.92 |
| 11-29 01:51 | +10 stop | ZEC | DOWN | 0.69 | 0.79 | 0.73 |
| 11-29 01:51 | +10 stop | XRP | UP | 0.54 | 0.39 | -1.85 |
| 11-29 01:51 | +15 | XRP | UP | 0.54 | 0.73 | 1.58 |
| 11-29 01:51 | +10 | XRP | UP | 0.53 | 0.73 | 1.68 |
| 11-29 01:51 | +5 | XRP | UP | 0.53 | 0.61 | 0.45 |
| 11-29 01:51 | +5 | NEAR | UP | 0.53 | 0.63 | 0.70 |
| 11-29 01:50 | +10 stop | ZEC | UP | 0.65 | 0.42 | -2.64 |
| 11-29 01:50 | +5 | DOGE | UP | 0.69 | open |  |
| 11-29 01:49 | +10 stop | ZEC | UP | 0.56 | 0.67 | 0.81 |
| 11-29 01:48 | +10 stop | HYPE | DOWN | 0.68 | 0.79 | 0.82 |
| 11-29 01:48 | +15 | HYPE | DOWN | 0.68 | 0.94 | 2.40 |
| 11-29 01:48 | +10 | HYPE | DOWN | 0.68 | 0.79 | 0.82 |
| 11-29 01:48 | +5 | HYPE | DOWN | 0.68 | 0.76 | 0.51 |
| 11-29 01:48 | +10 stop | ZEC | DOWN | 0.61 | 0.39 | -2.54 |
| 11-29 01:48 | +15 | ZEC | DOWN | 0.61 | 0.79 | 1.51 |
| 11-29 01:48 | +10 | ZEC | DOWN | 0.61 | 0.75 | 1.09 |
| 11-29 01:47 | +10 stop | NEAR | UP | 0.61 | 0.41 | -2.36 |
| 11-29 01:47 | +20 | NEAR | UP | 0.61 | 0.90 | 2.67 |
| 11-29 01:47 | +15 | NEAR | UP | 0.61 | 0.90 | 2.67 |
| 11-29 01:47 | +10 | NEAR | UP | 0.61 | 0.90 | 2.67 |
| 11-29 01:47 | +5 | NEAR | UP | 0.66 | 0.71 | 0.23 |
| 11-29 01:47 | +5 | ZEC | DOWN | 0.69 | 0.75 | 0.31 |
| 11-29 01:46 | +10 stop | DOGE | UP | 0.66 | 0.45 | -2.44 |
| 11-29 01:46 | +20 | DOGE | UP | 0.66 | open |  |
| 11-29 01:46 | +15 | DOGE | UP | 0.66 | open |  |
| 11-29 01:46 | +10 | DOGE | UP | 0.66 | open |  |
| 11-29 01:46 | +5 | DOGE | UP | 0.66 | 0.71 | 0.19 |
| 11-29 01:46 | +10 stop | BTC | UP | 0.60 | 0.73 | 0.99 |
