# Range-Scalp Bot

*Updated Thu Dec 24 04:14 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 98303 | 85770 | 12533 (252) | 1 | $-26370.46 | -4.3% |
| **+10¢** | 72750 | 58073 | 14677 (308) | 1 | $-25044.88 | -5.5% |
| **+15¢** | 60912 | 45128 | 15784 (392) | 1 | $-22389.89 | -5.9% |
| **+20¢** | 54162 | 37561 | 16601 (486) | 2 | $-20160.75 | -5.9% |
| **+10¢ (15¢ stop)** | 118551 | 118208 | 343 (203) | 0 | $-42624.58 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-24 04:13 | +10 stop | HYPE | UP | 0.47 | 0.59 | 0.87 |
| 12-24 04:13 | +10 | HYPE | UP | 0.46 | 0.59 | 0.92 |
| 12-24 04:13 | +5 | HYPE | UP | 0.57 | 0.92 | 3.29 |
| 12-24 04:12 | +10 stop | HYPE | UP | 0.47 | 0.58 | 0.74 |
| 12-24 04:12 | +15 | HYPE | UP | 0.46 | 0.92 | 4.34 |
| 12-24 04:12 | +10 | HYPE | UP | 0.46 | 0.58 | 0.84 |
| 12-24 04:12 | +5 | HYPE | UP | 0.46 | 0.52 | 0.24 |
| 12-24 04:12 | +10 stop | NEAR | DOWN | 0.62 | 0.72 | 0.68 |
| 12-24 04:12 | +10 stop | BTC | DOWN | 0.64 | 0.74 | 0.69 |
| 12-24 04:12 | +20 | BTC | DOWN | 0.65 | open |  |
| 12-24 04:12 | +15 | BTC | DOWN | 0.68 | 0.83 | 1.24 |
| 12-24 04:12 | +10 | BTC | DOWN | 0.68 | 0.83 | 1.24 |
| 12-24 04:12 | +5 | BTC | DOWN | 0.68 | 0.74 | 0.30 |
| 12-24 04:12 | +10 stop | XRP | DOWN | 0.56 | 0.19 | -3.99 |
| 12-24 04:12 | +10 stop | HYPE | UP | 0.50 | 0.69 | 1.57 |
| 12-24 04:12 | +20 | HYPE | UP | 0.50 | 0.92 | 3.94 |
| 12-24 04:12 | +15 | HYPE | UP | 0.50 | 0.69 | 1.57 |
| 12-24 04:12 | +10 | HYPE | UP | 0.50 | 0.69 | 1.57 |
| 12-24 04:12 | +5 | HYPE | UP | 0.50 | 0.69 | 1.57 |
| 12-24 04:11 | +10 stop | SOL | DOWN | 0.67 | 0.78 | 0.81 |
| 12-24 04:11 | +20 | SOL | DOWN | 0.67 | 0.91 | 2.17 |
| 12-24 04:11 | +15 | SOL | DOWN | 0.67 | 0.83 | 1.34 |
| 12-24 04:11 | +10 | SOL | DOWN | 0.66 | 0.78 | 0.91 |
| 12-24 04:11 | +5 | SOL | DOWN | 0.67 | 0.78 | 0.81 |
| 12-24 04:11 | +10 stop | BNB | DOWN | 0.32 | 0.58 | 2.26 |
| 12-24 04:09 | +10 stop | HYPE | UP | 0.57 | 0.85 | 2.53 |
| 12-24 04:09 | +15 | HYPE | UP | 0.60 | 0.85 | 2.24 |
| 12-24 04:08 | +10 stop | BNB | DOWN | 0.65 | 0.50 | -1.84 |
| 12-24 04:08 | +10 stop | NEAR | DOWN | 0.67 | 0.52 | -1.84 |
| 12-24 04:08 | +10 stop | ZEC | UP | 0.69 | 0.81 | 0.94 |
| 12-24 04:08 | +20 | ZEC | UP | 0.68 | 0.89 | 1.87 |
| 12-24 04:08 | +15 | ZEC | UP | 0.68 | 0.89 | 1.87 |
| 12-24 04:08 | +10 | ZEC | UP | 0.68 | 0.78 | 0.71 |
| 12-24 04:08 | +5 | ZEC | UP | 0.68 | 0.76 | 0.51 |
| 12-24 04:08 | +10 stop | HYPE | UP | 0.68 | 0.53 | -1.84 |
| 12-24 04:08 | +10 | HYPE | UP | 0.68 | 0.85 | 1.45 |
| 12-24 04:08 | +5 | HYPE | UP | 0.68 | 0.85 | 1.45 |
| 12-24 04:05 | +10 stop | BNB | DOWN | 0.58 | 0.68 | 0.66 |
| 12-24 04:05 | +10 stop | NEAR | DOWN | 0.55 | 0.69 | 1.07 |
| 12-24 04:05 | +10 stop | ETH | DOWN | 0.65 | 0.80 | 1.22 |
