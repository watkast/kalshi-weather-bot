# Range-Scalp Bot

*Updated Tue Dec 15 12:09 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 86769 | 75675 | 11094 (217) | 2 | $-23477.94 | -4.3% |
| **+10¢** | 64416 | 51439 | 12977 (271) | 2 | $-22119.22 | -5.5% |
| **+15¢** | 53919 | 39946 | 13973 (343) | 2 | $-19990.53 | -5.9% |
| **+20¢** | 47982 | 33283 | 14699 (423) | 2 | $-18057.06 | -6.0% |
| **+10¢ (15¢ stop)** | 105153 | 104865 | 288 (175) | 0 | $-38437.58 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-15 12:07 | +10 stop | NEAR | UP | 0.55 | 0.34 | -2.45 |
| 12-15 12:05 | +10 stop | HYPE | UP | 0.64 | 0.74 | 0.69 |
| 12-15 12:02 | +10 stop | HYPE | DOWN | 0.61 | 0.46 | -1.85 |
| 12-15 12:02 | +20 | HYPE | DOWN | 0.60 | open |  |
| 12-15 12:02 | +15 | HYPE | DOWN | 0.60 | open |  |
| 12-15 12:02 | +10 | HYPE | DOWN | 0.58 | open |  |
| 12-15 12:02 | +5 | HYPE | DOWN | 0.58 | open |  |
| 12-15 12:02 | +10 stop | NEAR | UP | 0.66 | 0.51 | -1.84 |
| 12-15 12:02 | +20 | NEAR | UP | 0.66 | open |  |
| 12-15 12:02 | +15 | NEAR | UP | 0.66 | open |  |
| 12-15 12:02 | +10 | NEAR | UP | 0.66 | open |  |
| 12-15 12:02 | +5 | NEAR | UP | 0.66 | open |  |
| 12-15 12:01 | +10 stop | ZEC | UP | 0.62 | 0.73 | 0.79 |
| 12-15 12:01 | +20 | ZEC | UP | 0.65 | 0.85 | 1.75 |
| 12-15 12:01 | +15 | ZEC | UP | 0.65 | 0.82 | 1.43 |
| 12-15 12:01 | +10 | ZEC | UP | 0.65 | 0.78 | 1.01 |
| 12-15 12:01 | +5 | ZEC | UP | 0.65 | 0.73 | 0.50 |
| 12-15 11:58 | +10 stop | BNB | DOWN | 0.54 | 0.21 | -3.60 |
| 12-15 11:57 | +10 stop | HYPE | DOWN | 0.57 | 0.38 | -2.25 |
| 12-15 11:52 | +10 stop | HYPE | DOWN | 0.67 | 0.77 | 0.71 |
| 12-15 11:50 | +10 stop | SOL | DOWN | 0.64 | 0.76 | 0.90 |
| 12-15 11:49 | +10 | HYPE | UP | 0.60 | 0.77 | 1.40 |
| 12-15 11:49 | +5 | HYPE | UP | 0.60 | 0.77 | 1.40 |
| 12-15 11:48 | +10 stop | ZEC | DOWN | 0.63 | 0.74 | 0.79 |
| 12-15 11:48 | +20 | ZEC | DOWN | 0.63 | 0.84 | 1.83 |
| 12-15 11:48 | +15 | ZEC | DOWN | 0.63 | 0.79 | 1.31 |
| 12-15 11:48 | +10 | ZEC | DOWN | 0.63 | 0.74 | 0.79 |
| 12-15 11:48 | +5 | ZEC | DOWN | 0.63 | 0.74 | 0.79 |
| 12-15 11:47 | +10 stop | ETH | DOWN | 0.65 | 0.78 | 1.01 |
| 12-15 11:47 | +10 stop | XRP | DOWN | 0.67 | 0.78 | 0.81 |
| 12-15 11:47 | +10 stop | SOL | UP | 0.59 | 0.43 | -1.92 |
| 12-15 11:47 | +20 | SOL | UP | 0.59 | no | -6.04 |
| 12-15 11:47 | +15 | SOL | UP | 0.59 | no | -6.04 |
| 12-15 11:47 | +10 | SOL | UP | 0.59 | no | -6.04 |
| 12-15 11:47 | +5 | SOL | UP | 0.59 | no | -6.04 |
| 12-15 11:47 | +10 stop | BNB | UP | 0.57 | 0.35 | -2.54 |
| 12-15 11:47 | +20 | BNB | UP | 0.57 | 0.98 | 3.95 |
| 12-15 11:47 | +15 | BNB | UP | 0.57 | 0.76 | 1.59 |
| 12-15 11:47 | +10 | BNB | UP | 0.57 | 0.76 | 1.59 |
| 12-15 11:47 | +5 | BNB | UP | 0.57 | 0.76 | 1.59 |
