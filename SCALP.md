# Range-Scalp Bot

*Updated Tue Dec 15 09:45 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 86604 | 75528 | 11076 (217) | 0 | $-23453.88 | -4.3% |
| **+10¢** | 64304 | 51348 | 12956 (271) | 0 | $-22091.84 | -5.5% |
| **+15¢** | 53830 | 39877 | 13953 (343) | 0 | $-19977.82 | -5.9% |
| **+20¢** | 47901 | 33220 | 14681 (422) | 0 | $-18090.23 | -6.0% |
| **+10¢ (15¢ stop)** | 104976 | 104688 | 288 (175) | 0 | $-38354.55 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-15 09:43 | +10 stop | NEAR | UP | 0.70 | 0.52 | -2.13 |
| 12-15 09:43 | +20 | NEAR | UP | 0.70 | 0.99 | 2.79 |
| 12-15 09:43 | +15 | NEAR | UP | 0.71 | 0.99 | 2.69 |
| 12-15 09:43 | +5 | NEAR | UP | 0.66 | 0.78 | 0.91 |
| 12-15 09:43 | +10 stop | HYPE | UP | 0.67 | 0.89 | 1.96 |
| 12-15 09:42 | +10 stop | HYPE | DOWN | 0.55 | 0.34 | -2.44 |
| 12-15 09:42 | +15 | HYPE | DOWN | 0.55 | yes | -5.68 |
| 12-15 09:42 | +10 | HYPE | DOWN | 0.55 | yes | -5.68 |
| 12-15 09:42 | +5 | HYPE | DOWN | 0.56 | yes | -5.78 |
| 12-15 09:41 | +10 stop | XRP | DOWN | 0.64 | 0.47 | -2.05 |
| 12-15 09:40 | +10 stop | XRP | UP | 0.52 | 0.32 | -2.34 |
| 12-15 09:40 | +10 stop | NEAR | UP | 0.50 | 0.67 | 1.36 |
| 12-15 09:40 | +20 | NEAR | UP | 0.50 | 0.76 | 2.29 |
| 12-15 09:40 | +15 | NEAR | UP | 0.49 | 0.67 | 1.46 |
| 12-15 09:40 | +10 | NEAR | UP | 0.49 | 0.67 | 1.46 |
| 12-15 09:40 | +5 | NEAR | UP | 0.49 | 0.55 | 0.24 |
| 12-15 09:40 | +10 stop | ZEC | DOWN | 0.68 | 0.85 | 1.45 |
| 12-15 09:39 | +10 stop | BNB | DOWN | 0.68 | 0.50 | -2.14 |
| 12-15 09:39 | +5 | BTC | UP | 0.58 | 0.65 | 0.36 |
| 12-15 09:38 | +10 stop | XRP | UP | 0.62 | 0.47 | -1.85 |
| 12-15 09:37 | +10 stop | BNB | DOWN | 0.51 | 0.66 | 1.16 |
| 12-15 09:37 | +5 | BTC | UP | 0.66 | 0.72 | 0.29 |
| 12-15 09:37 | +10 stop | ZEC | DOWN | 0.51 | 0.61 | 0.65 |
| 12-15 09:36 | +5 | ZEC | DOWN | 0.59 | 0.70 | 0.78 |
| 12-15 09:35 | +10 stop | DOGE | DOWN | 0.67 | 0.84 | 1.44 |
| 12-15 09:35 | +10 stop | ETH | DOWN | 0.63 | 0.74 | 0.79 |
| 12-15 09:35 | +5 | ZEC | UP | 0.56 | 0.64 | 0.45 |
| 12-15 09:34 | +10 stop | BTC | UP | 0.69 | 0.49 | -2.33 |
| 12-15 09:34 | +20 | BTC | UP | 0.69 | 0.91 | 1.97 |
| 12-15 09:34 | +15 | BTC | UP | 0.70 | 0.91 | 1.87 |
| 12-15 09:34 | +10 | BTC | UP | 0.70 | 0.91 | 1.87 |
| 12-15 09:34 | +5 | BTC | UP | 0.70 | 0.78 | 0.52 |
| 12-15 09:34 | +10 stop | NEAR | UP | 0.66 | 0.77 | 0.81 |
| 12-15 09:34 | +15 | NEAR | UP | 0.66 | 0.81 | 1.23 |
| 12-15 09:34 | +10 | NEAR | UP | 0.67 | 0.77 | 0.71 |
| 12-15 09:34 | +5 | NEAR | UP | 0.67 | 0.73 | 0.30 |
| 12-15 09:34 | +10 stop | SOL | DOWN | 0.69 | 0.80 | 0.83 |
| 12-15 09:34 | +10 stop | XRP | UP | 0.70 | 0.52 | -2.13 |
| 12-15 09:34 | +20 | XRP | UP | 0.71 | 0.94 | 2.06 |
| 12-15 09:34 | +15 | XRP | UP | 0.71 | 0.94 | 2.06 |
