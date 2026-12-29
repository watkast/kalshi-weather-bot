# Range-Scalp Bot

*Updated Tue Dec 29 05:01 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 105292 | 91862 | 13430 (277) | 0 | $-28253.63 | -4.3% |
| **+10¢** | 77829 | 62090 | 15739 (343) | 0 | $-26950.82 | -5.5% |
| **+15¢** | 65090 | 48176 | 16914 (427) | 0 | $-24145.87 | -5.9% |
| **+20¢** | 57936 | 40144 | 17792 (528) | 0 | $-21709.49 | -6.0% |
| **+10¢ (15¢ stop)** | 126685 | 126311 | 374 (222) | 0 | $-44807.24 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-29 04:57 | +10 stop | DOGE | DOWN | 0.54 | 0.72 | 1.47 |
| 12-29 04:57 | +10 stop | HYPE | UP | 0.33 | 0.61 | 2.47 |
| 12-29 04:56 | +10 stop | NEAR | UP | 0.69 | 0.54 | -1.83 |
| 12-29 04:56 | +10 stop | XRP | DOWN | 0.61 | 0.20 | -4.39 |
| 12-29 04:55 | +10 stop | DOGE | UP | 0.47 | 0.60 | 0.95 |
| 12-29 04:55 | +10 stop | HYPE | DOWN | 0.45 | 0.55 | 0.64 |
| 12-29 04:54 | +10 | BTC | UP | 0.64 | 0.87 | 2.05 |
| 12-29 04:54 | +5 | BTC | UP | 0.64 | 0.73 | 0.59 |
| 12-29 04:54 | +10 stop | DOGE | DOWN | 0.62 | 0.43 | -2.25 |
| 12-29 04:54 | +5 | DOGE | DOWN | 0.61 | 0.72 | 0.78 |
| 12-29 04:54 | +10 stop | ETH | UP | 0.64 | 0.88 | 2.19 |
| 12-29 04:54 | +10 | ETH | UP | 0.64 | 0.88 | 2.19 |
| 12-29 04:54 | +5 | ETH | UP | 0.64 | 0.71 | 0.42 |
| 12-29 04:54 | +10 stop | XRP | DOWN | 0.64 | 0.49 | -1.85 |
| 12-29 04:53 | +10 stop | NEAR | DOWN | 0.53 | 0.32 | -2.44 |
| 12-29 04:53 | +10 | NEAR | DOWN | 0.52 | yes | -5.38 |
| 12-29 04:53 | +15 | DOGE | DOWN | 0.62 | 0.86 | 2.14 |
| 12-29 04:53 | +5 | DOGE | DOWN | 0.62 | 0.67 | 0.17 |
| 12-29 04:52 | +10 stop | ETH | UP | 0.67 | 0.77 | 0.74 |
| 12-29 04:52 | +15 | ETH | UP | 0.67 | 0.88 | 1.89 |
| 12-29 04:52 | +10 | ETH | UP | 0.67 | 0.77 | 0.74 |
| 12-29 04:52 | +5 | ETH | UP | 0.67 | 0.73 | 0.33 |
| 12-29 04:52 | +10 | NEAR | DOWN | 0.54 | 0.68 | 1.06 |
| 12-29 04:51 | +5 | BNB | UP | 0.68 | 0.78 | 0.71 |
| 12-29 04:51 | +10 stop | DOGE | DOWN | 0.70 | 0.53 | -2.03 |
| 12-29 04:51 | +10 | DOGE | DOWN | 0.70 | 0.86 | 1.36 |
| 12-29 04:51 | +10 stop | BTC | UP | 0.68 | 0.87 | 1.66 |
| 12-29 04:50 | +5 | DOGE | DOWN | 0.61 | 0.69 | 0.48 |
| 12-29 04:50 | +10 stop | HYPE | UP | 0.61 | 0.42 | -2.25 |
| 12-29 04:50 | +10 | HYPE | UP | 0.61 | no | -6.27 |
| 12-29 04:50 | +5 | HYPE | UP | 0.61 | no | -6.27 |
| 12-29 04:49 | +5 | NEAR | DOWN | 0.64 | yes | -6.57 |
| 12-29 04:49 | +10 stop | XRP | DOWN | 0.71 | 0.56 | -1.83 |
| 12-29 04:49 | +10 stop | ZEC | DOWN | 0.68 | 0.79 | 0.82 |
| 12-29 04:49 | +5 | XRP | DOWN | 0.71 | 0.99 | 2.62 |
| 12-29 04:49 | +10 stop | NEAR | DOWN | 0.58 | 0.68 | 0.66 |
| 12-29 04:49 | +10 stop | BTC | UP | 0.55 | 0.67 | 0.86 |
| 12-29 04:47 | +10 stop | ZEC | DOWN | 0.52 | 0.62 | 0.65 |
| 12-29 04:47 | +5 | BNB | UP | 0.58 | 0.71 | 0.97 |
| 12-29 04:47 | +5 | ETH | UP | 0.67 | 0.73 | 0.30 |
