# Range-Scalp Bot

*Updated Tue Dec 15 13:00 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 86820 | 75719 | 11101 (217) | 2 | $-23492.84 | -4.3% |
| **+10¢** | 64454 | 51468 | 12986 (271) | 3 | $-22140.40 | -5.5% |
| **+15¢** | 53953 | 39971 | 13982 (344) | 3 | $-19995.26 | -5.9% |
| **+20¢** | 48013 | 33304 | 14709 (424) | 3 | $-18065.20 | -6.0% |
| **+10¢ (15¢ stop)** | 105214 | 104925 | 289 (176) | 0 | $-38457.49 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-15 12:58 | +10 stop | DOGE | UP | 0.47 | 0.59 | 0.85 |
| 12-15 12:58 | +15 | DOGE | UP | 0.48 | open |  |
| 12-15 12:58 | +10 | DOGE | UP | 0.49 | open |  |
| 12-15 12:58 | +5 | DOGE | UP | 0.52 | 0.59 | 0.35 |
| 12-15 12:56 | +10 stop | BNB | DOWN | 0.61 | 0.82 | 1.82 |
| 12-15 12:56 | +10 stop | DOGE | UP | 0.66 | 0.81 | 1.21 |
| 12-15 12:56 | +20 | DOGE | UP | 0.66 | open |  |
| 12-15 12:56 | +15 | DOGE | UP | 0.65 | 0.81 | 1.35 |
| 12-15 12:56 | +10 | DOGE | UP | 0.65 | 0.81 | 1.35 |
| 12-15 12:56 | +5 | DOGE | UP | 0.65 | 0.81 | 1.35 |
| 12-15 12:55 | +10 stop | XRP | DOWN | 0.63 | 0.81 | 1.52 |
| 12-15 12:55 | +20 | XRP | DOWN | 0.63 | 0.89 | 2.34 |
| 12-15 12:55 | +15 | XRP | DOWN | 0.63 | 0.81 | 1.50 |
| 12-15 12:55 | +10 | XRP | DOWN | 0.63 | 0.81 | 1.52 |
| 12-15 12:55 | +5 | XRP | DOWN | 0.63 | 0.70 | 0.38 |
| 12-15 12:55 | +5 | BTC | UP | 0.68 | 0.76 | 0.51 |
| 12-15 12:54 | +5 | BTC | UP | 0.59 | 0.67 | 0.47 |
| 12-15 12:54 | +10 stop | BTC | UP | 0.59 | 0.76 | 1.40 |
| 12-15 12:54 | +10 stop | BNB | DOWN | 0.58 | 0.68 | 0.66 |
| 12-15 12:52 | +10 stop | ZEC | DOWN | 0.69 | 0.29 | -4.30 |
| 12-15 12:52 | +5 | ZEC | DOWN | 0.69 | 0.87 | 1.57 |
| 12-15 12:52 | +20 | BTC | DOWN | 0.68 | yes | -6.96 |
| 12-15 12:52 | +10 stop | DOGE | DOWN | 0.58 | 0.21 | -4.00 |
| 12-15 12:52 | +15 | BTC | DOWN | 0.71 | yes | -7.25 |
| 12-15 12:51 | +10 stop | BTC | DOWN | 0.69 | 0.46 | -2.63 |
| 12-15 12:51 | +10 | BTC | DOWN | 0.68 | yes | -6.96 |
| 12-15 12:51 | +10 stop | DOGE | DOWN | 0.51 | 0.64 | 0.95 |
| 12-15 12:51 | +5 | SOL | DOWN | 0.48 | 0.56 | 0.44 |
| 12-15 12:51 | +5 | XRP | DOWN | 0.59 | 0.64 | 0.16 |
| 12-15 12:50 | +10 stop | NEAR | UP | 0.71 | 0.81 | 0.74 |
| 12-15 12:50 | +10 stop | SOL | DOWN | 0.59 | 0.43 | -1.95 |
| 12-15 12:50 | +10 stop | BNB | DOWN | 0.63 | 0.75 | 0.89 |
| 12-15 12:49 | +5 | BTC | UP | 0.56 | 0.68 | 0.86 |
| 12-15 12:48 | +10 stop | HYPE | UP | 0.60 | 0.70 | 0.68 |
| 12-15 12:47 | +10 stop | SOL | UP | 0.44 | 0.58 | 1.04 |
| 12-15 12:47 | +10 stop | ETH | UP | 0.56 | 0.74 | 1.48 |
| 12-15 12:47 | +10 stop | DOGE | UP | 0.52 | 0.34 | -2.14 |
| 12-15 12:47 | +20 | DOGE | UP | 0.52 | 0.78 | 2.29 |
| 12-15 12:47 | +15 | DOGE | UP | 0.52 | 0.78 | 2.29 |
| 12-15 12:47 | +10 | DOGE | UP | 0.52 | 0.78 | 2.29 |
