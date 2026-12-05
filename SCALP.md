# Range-Scalp Bot

*Updated Sat Dec 05 00:00 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 79069 | 68981 | 10088 (177) | 3 | $-21373.66 | -4.3% |
| **+10¢** | 58803 | 46997 | 11806 (223) | 3 | $-20176.76 | -5.5% |
| **+15¢** | 49254 | 36544 | 12710 (284) | 3 | $-18126.88 | -5.9% |
| **+20¢** | 43833 | 30455 | 13378 (357) | 3 | $-16424.33 | -6.0% |
| **+10¢ (15¢ stop)** | 96165 | 95929 | 236 (139) | 0 | $-35656.81 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-04 23:56 | +10 stop | XRP | UP | 0.62 | 0.47 | -1.85 |
| 12-04 23:54 | +5 | XRP | UP | 0.67 | 0.85 | 1.60 |
| 12-04 23:54 | +10 stop | XRP | UP | 0.65 | 0.48 | -2.04 |
| 12-04 23:52 | +10 stop | XRP | DOWN | 0.61 | 0.46 | -1.85 |
| 12-04 23:51 | +10 stop | XRP | UP | 0.58 | 0.37 | -2.45 |
| 12-04 23:51 | +15 | HYPE | DOWN | 0.71 | 0.89 | 1.58 |
| 12-04 23:51 | +5 | HYPE | DOWN | 0.71 | 0.76 | 0.22 |
| 12-04 23:50 | +5 | XRP | UP | 0.62 | 0.67 | 0.17 |
| 12-04 23:49 | +10 stop | XRP | UP | 0.56 | 0.68 | 0.86 |
| 12-04 23:49 | +5 | XRP | UP | 0.54 | 0.61 | 0.35 |
| 12-04 23:49 | +10 stop | ZEC | DOWN | 0.70 | 0.83 | 1.05 |
| 12-04 23:49 | +20 | ZEC | DOWN | 0.70 | 0.91 | 1.89 |
| 12-04 23:49 | +15 | ZEC | DOWN | 0.70 | 0.91 | 1.89 |
| 12-04 23:49 | +10 | ZEC | DOWN | 0.70 | 0.83 | 1.05 |
| 12-04 23:49 | +5 | ZEC | DOWN | 0.70 | 0.75 | 0.21 |
| 12-04 23:49 | +10 stop | NEAR | DOWN | 0.66 | 0.76 | 0.71 |
| 12-04 23:49 | +10 stop | ETH | DOWN | 0.61 | 0.74 | 0.99 |
| 12-04 23:49 | +10 stop | SOL | DOWN | 0.64 | 0.79 | 1.21 |
| 12-04 23:49 | +10 stop | HYPE | DOWN | 0.59 | 0.72 | 0.98 |
| 12-04 23:49 | +10 | HYPE | DOWN | 0.60 | 0.72 | 0.88 |
| 12-04 23:49 | +5 | HYPE | DOWN | 0.60 | 0.65 | 0.17 |
| 12-04 23:48 | +5 | XRP | UP | 0.50 | 0.62 | 0.85 |
| 12-04 23:48 | +10 stop | BTC | DOWN | 0.70 | 0.81 | 0.84 |
| 12-04 23:48 | +10 | BTC | DOWN | 0.70 | 0.81 | 0.84 |
| 12-04 23:48 | +5 | BNB | DOWN | 0.67 | 0.72 | 0.19 |
| 12-04 23:47 | +10 stop | ETH | UP | 0.55 | 0.37 | -2.15 |
| 12-04 23:47 | +20 | ETH | UP | 0.56 | open |  |
| 12-04 23:47 | +15 | ETH | UP | 0.56 | open |  |
| 12-04 23:47 | +10 | ETH | UP | 0.56 | open |  |
| 12-04 23:47 | +5 | ETH | UP | 0.56 | open |  |
| 12-04 23:47 | +5 | BTC | DOWN | 0.67 | 0.73 | 0.30 |
| 12-04 23:47 | +5 | DOGE | DOWN | 0.66 | 0.76 | 0.71 |
| 12-04 23:47 | +5 | BNB | DOWN | 0.56 | 0.61 | 0.15 |
| 12-04 23:46 | +10 stop | ZEC | DOWN | 0.55 | 0.71 | 1.27 |
| 12-04 23:46 | +10 | ZEC | DOWN | 0.56 | 0.71 | 1.22 |
| 12-04 23:46 | +10 stop | XRP | UP | 0.67 | 0.48 | -2.19 |
| 12-04 23:46 | +20 | XRP | UP | 0.65 | 0.85 | 1.75 |
| 12-04 23:46 | +15 | XRP | UP | 0.66 | 0.85 | 1.65 |
| 12-04 23:46 | +10 | XRP | UP | 0.66 | 0.85 | 1.65 |
| 12-04 23:46 | +5 | XRP | UP | 0.67 | 0.75 | 0.50 |
