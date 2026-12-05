# Range-Scalp Bot

*Updated Sat Dec 05 00:51 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 79123 | 69026 | 10097 (177) | 0 | $-21410.12 | -4.3% |
| **+10¢** | 58847 | 47032 | 11815 (223) | 1 | $-20198.47 | -5.5% |
| **+15¢** | 49289 | 36569 | 12720 (284) | 4 | $-18149.68 | -5.9% |
| **+20¢** | 43865 | 30477 | 13388 (357) | 5 | $-16441.62 | -6.0% |
| **+10¢ (15¢ stop)** | 96218 | 95982 | 236 (139) | 1 | $-35645.87 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-05 00:48 | +20 | BTC | UP | 0.63 | open |  |
| 12-05 00:48 | +10 stop | ZEC | UP | 0.60 | 0.70 | 0.68 |
| 12-05 00:48 | +10 | ZEC | UP | 0.61 | 0.72 | 0.78 |
| 12-05 00:48 | +5 | ZEC | UP | 0.61 | 0.68 | 0.37 |
| 12-05 00:48 | +10 stop | XRP | UP | 0.71 | 0.85 | 1.16 |
| 12-05 00:48 | +20 | XRP | UP | 0.71 | open |  |
| 12-05 00:48 | +10 | XRP | UP | 0.71 | 0.85 | 1.16 |
| 12-05 00:48 | +5 | BNB | UP | 0.66 | 0.75 | 0.60 |
| 12-05 00:47 | +5 | NEAR | UP | 0.71 | 0.79 | 0.53 |
| 12-05 00:47 | +10 stop | BTC | UP | 0.71 | open |  |
| 12-05 00:47 | +15 | BTC | UP | 0.71 | open |  |
| 12-05 00:47 | +10 | BTC | UP | 0.71 | open |  |
| 12-05 00:47 | +5 | BTC | UP | 0.71 | 0.77 | 0.32 |
| 12-05 00:46 | +10 stop | HYPE | UP | 0.62 | 0.75 | 0.99 |
| 12-05 00:46 | +20 | HYPE | UP | 0.63 | open |  |
| 12-05 00:46 | +15 | HYPE | UP | 0.63 | open |  |
| 12-05 00:46 | +10 | HYPE | UP | 0.62 | 0.75 | 0.99 |
| 12-05 00:46 | +5 | HYPE | UP | 0.64 | 0.70 | 0.28 |
| 12-05 00:46 | +10 stop | BNB | UP | 0.65 | 0.75 | 0.70 |
| 12-05 00:46 | +20 | BNB | UP | 0.65 | open |  |
| 12-05 00:46 | +15 | BNB | UP | 0.65 | open |  |
| 12-05 00:46 | +10 | BNB | UP | 0.65 | 0.75 | 0.70 |
| 12-05 00:46 | +5 | BNB | UP | 0.65 | 0.71 | 0.29 |
| 12-05 00:46 | +10 stop | DOGE | UP | 0.66 | 0.76 | 0.71 |
| 12-05 00:46 | +20 | DOGE | UP | 0.66 | 0.87 | 1.86 |
| 12-05 00:46 | +15 | DOGE | UP | 0.66 | 0.84 | 1.54 |
| 12-05 00:46 | +10 | DOGE | UP | 0.67 | 0.78 | 0.81 |
| 12-05 00:46 | +5 | DOGE | UP | 0.67 | 0.76 | 0.61 |
| 12-05 00:46 | +10 stop | ZEC | UP | 0.68 | 0.78 | 0.71 |
| 12-05 00:46 | +20 | ZEC | UP | 0.68 | open |  |
| 12-05 00:46 | +15 | ZEC | UP | 0.68 | open |  |
| 12-05 00:46 | +10 | ZEC | UP | 0.68 | 0.78 | 0.71 |
| 12-05 00:46 | +5 | ZEC | UP | 0.69 | 0.75 | 0.32 |
| 12-05 00:46 | +10 stop | NEAR | UP | 0.64 | 0.74 | 0.73 |
| 12-05 00:46 | +20 | NEAR | UP | 0.64 | 0.84 | 1.73 |
| 12-05 00:46 | +15 | NEAR | UP | 0.64 | 0.79 | 1.21 |
| 12-05 00:46 | +10 | NEAR | UP | 0.64 | 0.74 | 0.69 |
| 12-05 00:46 | +5 | NEAR | UP | 0.64 | 0.70 | 0.28 |
| 12-05 00:40 | +10 stop | BNB | DOWN | 0.61 | 0.78 | 1.40 |
| 12-05 00:39 | +10 stop | BNB | UP | 0.57 | 0.37 | -2.40 |
