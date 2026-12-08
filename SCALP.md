# Range-Scalp Bot

*Updated Tue Dec 08 23:57 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 82858 | 72250 | 10608 (197) | 0 | $-22596.71 | -4.3% |
| **+10¢** | 61565 | 49144 | 12421 (245) | 0 | $-21449.33 | -5.5% |
| **+15¢** | 51558 | 38192 | 13366 (310) | 0 | $-19364.66 | -6.0% |
| **+20¢** | 45901 | 31841 | 14060 (385) | 0 | $-17523.44 | -6.1% |
| **+10¢ (15¢ stop)** | 100636 | 100373 | 263 (157) | 0 | $-37266.36 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-08 23:46 | +10 stop | BTC | DOWN | 0.68 | 0.81 | 1.03 |
| 12-08 23:46 | +20 | BTC | DOWN | 0.68 | 0.88 | 1.76 |
| 12-08 23:46 | +15 | BTC | DOWN | 0.67 | 0.84 | 1.44 |
| 12-08 23:46 | +10 | BTC | DOWN | 0.66 | 0.81 | 1.23 |
| 12-08 23:46 | +5 | BTC | DOWN | 0.66 | 0.81 | 1.23 |
| 12-08 23:42 | +10 stop | XRP | UP | 0.62 | 0.79 | 1.44 |
| 12-08 23:42 | +10 | XRP | UP | 0.61 | 0.79 | 1.51 |
| 12-08 23:42 | +10 stop | XRP | UP | 0.50 | 0.63 | 0.95 |
| 12-08 23:42 | +10 | XRP | UP | 0.49 | 0.63 | 1.05 |
| 12-08 23:41 | +10 stop | XRP | UP | 0.64 | 0.74 | 0.69 |
| 12-08 23:40 | +10 stop | NEAR | UP | 0.64 | 0.79 | 1.21 |
| 12-08 23:40 | +10 stop | DOGE | DOWN | 0.71 | 0.43 | -3.13 |
| 12-08 23:40 | +10 stop | XRP | DOWN | 0.63 | 0.44 | -2.25 |
| 12-08 23:40 | +5 | XRP | DOWN | 0.64 | yes | -6.57 |
| 12-08 23:40 | +10 stop | NEAR | UP | 0.58 | 0.69 | 0.73 |
| 12-08 23:39 | +5 | ETH | UP | 0.70 | 0.85 | 1.26 |
| 12-08 23:38 | +10 stop | DOGE | DOWN | 0.70 | 0.80 | 0.73 |
| 12-08 23:38 | +10 stop | BNB | UP | 0.62 | 0.85 | 2.04 |
| 12-08 23:38 | +10 stop | ETH | UP | 0.67 | 0.85 | 1.55 |
| 12-08 23:38 | +10 stop | XRP | DOWN | 0.61 | 0.72 | 0.78 |
| 12-08 23:38 | +5 | XRP | DOWN | 0.61 | 0.72 | 0.78 |
| 12-08 23:38 | +10 stop | NEAR | DOWN | 0.58 | 0.43 | -1.86 |
| 12-08 23:37 | +5 | ETH | UP | 0.58 | 0.71 | 0.97 |
| 12-08 23:35 | +10 stop | DOGE | DOWN | 0.55 | 0.71 | 1.27 |
| 12-08 23:35 | +10 stop | BNB | UP | 0.65 | 0.46 | -2.24 |
| 12-08 23:34 | +5 | HYPE | UP | 0.68 | 0.75 | 0.39 |
| 12-08 23:34 | +10 stop | XRP | UP | 0.61 | 0.29 | -3.52 |
| 12-08 23:34 | +10 | XRP | UP | 0.61 | 0.74 | 0.99 |
| 12-08 23:34 | +5 | XRP | UP | 0.61 | 0.66 | 0.17 |
| 12-08 23:33 | +10 stop | NEAR | UP | 0.65 | 0.46 | -2.24 |
| 12-08 23:33 | +10 | NEAR | UP | 0.65 | 0.79 | 1.12 |
| 12-08 23:33 | +5 | NEAR | UP | 0.65 | 0.79 | 1.12 |
| 12-08 23:33 | +5 | BNB | UP | 0.64 | 0.70 | 0.28 |
| 12-08 23:32 | +5 | BNB | UP | 0.62 | 0.67 | 0.17 |
| 12-08 23:32 | +5 | BTC | UP | 0.65 | 0.81 | 1.33 |
| 12-08 23:32 | +5 | DOGE | UP | 0.63 | 0.71 | 0.48 |
| 12-08 23:32 | +5 | NEAR | UP | 0.63 | 0.69 | 0.28 |
| 12-08 23:31 | +10 stop | HYPE | UP | 0.68 | 0.78 | 0.71 |
| 12-08 23:31 | +20 | HYPE | UP | 0.68 | 0.88 | 1.76 |
| 12-08 23:31 | +15 | HYPE | UP | 0.68 | 0.85 | 1.45 |
