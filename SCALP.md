# Range-Scalp Bot

*Updated Mon Dec 21 10:01 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 94642 | 82553 | 12089 (247) | 0 | $-25423.12 | -4.3% |
| **+10¢** | 70130 | 55988 | 14142 (304) | 0 | $-24044.64 | -5.5% |
| **+15¢** | 58683 | 43473 | 15210 (385) | 0 | $-21554.40 | -5.9% |
| **+20¢** | 52204 | 36212 | 15992 (472) | 0 | $-19378.00 | -5.9% |
| **+10¢ (15¢ stop)** | 114339 | 114011 | 328 (198) | 0 | $-41334.76 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-21 09:57 | +10 stop | XRP | DOWN | 0.55 | 0.37 | -2.15 |
| 12-21 09:56 | +10 stop | ZEC | DOWN | 0.70 | 0.87 | 1.47 |
| 12-21 09:56 | +10 | ZEC | DOWN | 0.70 | 0.87 | 1.47 |
| 12-21 09:56 | +5 | ZEC | DOWN | 0.70 | 0.79 | 0.63 |
| 12-21 09:56 | +10 stop | BNB | UP | 0.60 | 0.39 | -2.44 |
| 12-21 09:56 | +15 | BNB | UP | 0.60 | no | -6.17 |
| 12-21 09:56 | +5 | BNB | UP | 0.60 | 0.70 | 0.68 |
| 12-21 09:56 | +10 stop | SOL | UP | 0.62 | 0.38 | -2.74 |
| 12-21 09:55 | +10 stop | ETH | DOWN | 0.54 | 0.67 | 0.96 |
| 12-21 09:55 | +10 stop | XRP | UP | 0.61 | 0.39 | -2.54 |
| 12-21 09:55 | +10 stop | ZEC | UP | 0.65 | 0.76 | 0.81 |
| 12-21 09:55 | +15 | ZEC | UP | 0.65 | no | -6.66 |
| 12-21 09:55 | +10 | ZEC | UP | 0.65 | 0.76 | 0.81 |
| 12-21 09:55 | +5 | ZEC | UP | 0.65 | 0.76 | 0.81 |
| 12-21 09:55 | +10 | SOL | UP | 0.62 | no | -6.37 |
| 12-21 09:54 | +10 stop | SOL | UP | 0.64 | 0.48 | -1.99 |
| 12-21 09:53 | +10 stop | NEAR | DOWN | 0.56 | 0.69 | 0.97 |
| 12-21 09:53 | +10 stop | ZEC | UP | 0.58 | 0.69 | 0.77 |
| 12-21 09:53 | +10 stop | XRP | DOWN | 0.62 | 0.47 | -1.85 |
| 12-21 09:53 | +15 | XRP | DOWN | 0.62 | 0.82 | 1.72 |
| 12-21 09:53 | +5 | ZEC | UP | 0.64 | 0.69 | 0.18 |
| 12-21 09:52 | +10 stop | DOGE | DOWN | 0.70 | 0.86 | 1.39 |
| 12-21 09:52 | +5 | DOGE | DOWN | 0.69 | 0.75 | 0.27 |
| 12-21 09:52 | +10 stop | ETH | DOWN | 0.69 | 0.53 | -1.93 |
| 12-21 09:52 | +10 stop | SOL | DOWN | 0.64 | 0.48 | -1.94 |
| 12-21 09:51 | +5 | NEAR | UP | 0.51 | no | -5.28 |
| 12-21 09:51 | +10 stop | DOGE | UP | 0.60 | 0.43 | -2.05 |
| 12-21 09:50 | +5 | NEAR | UP | 0.57 | 0.63 | 0.25 |
| 12-21 09:50 | +10 stop | XRP | UP | 0.70 | 0.45 | -2.83 |
| 12-21 09:50 | +10 | XRP | UP | 0.70 | yes | 2.85 |
| 12-21 09:50 | +5 | XRP | UP | 0.70 | yes | 2.85 |
| 12-21 09:50 | +10 stop | BTC | DOWN | 0.64 | 0.81 | 1.42 |
| 12-21 09:50 | +20 | BTC | DOWN | 0.64 | 0.85 | 1.84 |
| 12-21 09:50 | +15 | BTC | DOWN | 0.64 | 0.81 | 1.42 |
| 12-21 09:50 | +10 | BTC | DOWN | 0.64 | 0.81 | 1.42 |
| 12-21 09:50 | +5 | BTC | DOWN | 0.64 | 0.70 | 0.28 |
| 12-21 09:50 | +10 stop | ZEC | UP | 0.58 | 0.68 | 0.66 |
| 12-21 09:50 | +10 stop | BNB | DOWN | 0.67 | 0.47 | -2.34 |
| 12-21 09:50 | +10 | BNB | DOWN | 0.67 | 0.93 | 2.41 |
| 12-21 09:50 | +10 stop | SOL | DOWN | 0.69 | 0.52 | -2.03 |
