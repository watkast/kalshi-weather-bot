# Range-Scalp Bot

*Updated Tue Dec 15 08:44 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 86550 | 75485 | 11065 (217) | 1 | $-23409.58 | -4.3% |
| **+10¢** | 64267 | 51325 | 12942 (271) | 1 | $-22030.19 | -5.5% |
| **+15¢** | 53792 | 39854 | 13938 (343) | 2 | $-19923.07 | -5.9% |
| **+20¢** | 47864 | 33197 | 14667 (422) | 2 | $-18050.85 | -6.0% |
| **+10¢ (15¢ stop)** | 104921 | 104633 | 288 (175) | 1 | $-38337.10 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-15 08:43 | +10 stop | XRP | DOWN | 0.60 | open |  |
| 12-15 08:43 | +20 | XRP | DOWN | 0.59 | open |  |
| 12-15 08:43 | +15 | XRP | DOWN | 0.60 | open |  |
| 12-15 08:43 | +10 | XRP | DOWN | 0.60 | open |  |
| 12-15 08:43 | +5 | XRP | DOWN | 0.60 | 0.67 | 0.37 |
| 12-15 08:43 | +10 stop | ZEC | DOWN | 0.70 | 0.80 | 0.73 |
| 12-15 08:43 | +10 | ZEC | DOWN | 0.71 | 0.95 | 2.17 |
| 12-15 08:41 | +10 stop | ZEC | UP | 0.60 | 0.43 | -2.05 |
| 12-15 08:41 | +20 | ZEC | UP | 0.59 | open |  |
| 12-15 08:41 | +15 | ZEC | UP | 0.60 | open |  |
| 12-15 08:41 | +5 | ZEC | UP | 0.60 | open |  |
| 12-15 08:39 | +10 stop | XRP | UP | 0.58 | 0.70 | 0.87 |
| 12-15 08:39 | +20 | XRP | UP | 0.58 | 0.81 | 2.01 |
| 12-15 08:39 | +15 | XRP | UP | 0.58 | 0.81 | 2.01 |
| 12-15 08:39 | +10 | XRP | UP | 0.58 | 0.70 | 0.87 |
| 12-15 08:39 | +5 | XRP | UP | 0.58 | 0.63 | 0.15 |
| 12-15 08:38 | +5 | XRP | UP | 0.52 | 0.71 | 1.57 |
| 12-15 08:38 | +5 | NEAR | UP | 0.69 | 0.80 | 0.83 |
| 12-15 08:37 | +10 stop | XRP | UP | 0.51 | 0.71 | 1.67 |
| 12-15 08:37 | +20 | XRP | UP | 0.51 | 0.71 | 1.67 |
| 12-15 08:37 | +15 | XRP | UP | 0.51 | 0.71 | 1.67 |
| 12-15 08:37 | +10 | XRP | UP | 0.51 | 0.71 | 1.67 |
| 12-15 08:37 | +5 | XRP | UP | 0.51 | 0.57 | 0.24 |
| 12-15 08:37 | +10 stop | NEAR | UP | 0.64 | 0.80 | 1.31 |
| 12-15 08:37 | +10 | NEAR | UP | 0.64 | 0.80 | 1.31 |
| 12-15 08:37 | +5 | NEAR | UP | 0.63 | 0.68 | 0.17 |
| 12-15 08:37 | +10 stop | ZEC | UP | 0.56 | 0.70 | 1.06 |
| 12-15 08:37 | +20 | ZEC | UP | 0.57 | 0.81 | 2.11 |
| 12-15 08:37 | +15 | ZEC | UP | 0.57 | 0.73 | 1.28 |
| 12-15 08:37 | +5 | ZEC | UP | 0.58 | 0.63 | 0.15 |
| 12-15 08:33 | +10 stop | DOGE | UP | 0.70 | 0.93 | 2.13 |
| 12-15 08:33 | +10 stop | ZEC | UP | 0.58 | 0.78 | 1.68 |
| 12-15 08:33 | +5 | ZEC | UP | 0.58 | 0.65 | 0.35 |
| 12-15 08:32 | +5 | DOGE | UP | 0.70 | 0.93 | 2.17 |
| 12-15 08:32 | +10 stop | NEAR | DOWN | 0.49 | 0.26 | -2.62 |
| 12-15 08:32 | +10 stop | ZEC | DOWN | 0.44 | 0.54 | 0.64 |
| 12-15 08:32 | +10 | ZEC | DOWN | 0.45 | 0.56 | 0.74 |
| 12-15 08:32 | +5 | ZEC | DOWN | 0.45 | 0.54 | 0.54 |
| 12-15 08:31 | +10 stop | XRP | UP | 0.57 | 0.70 | 0.97 |
| 12-15 08:31 | +20 | XRP | UP | 0.57 | 0.77 | 1.69 |
