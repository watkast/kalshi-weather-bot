# Range-Scalp Bot

*Updated Tue Dec 15 09:25 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 86575 | 75507 | 11068 (217) | 3 | $-23415.65 | -4.3% |
| **+10¢** | 64282 | 51337 | 12945 (271) | 5 | $-22037.69 | -5.5% |
| **+15¢** | 53808 | 39866 | 13942 (343) | 5 | $-19928.82 | -5.9% |
| **+20¢** | 47881 | 33210 | 14671 (422) | 5 | $-18049.10 | -6.0% |
| **+10¢ (15¢ stop)** | 104948 | 104660 | 288 (175) | 0 | $-38343.87 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-15 09:19 | +5 | ZEC | DOWN | 0.65 | 0.71 | 0.29 |
| 12-15 09:19 | +5 | DOGE | DOWN | 0.71 | 0.78 | 0.43 |
| 12-15 09:18 | +5 | NEAR | DOWN | 0.70 | 0.77 | 0.42 |
| 12-15 09:18 | +10 stop | XRP | DOWN | 0.62 | 0.72 | 0.71 |
| 12-15 09:18 | +10 stop | DOGE | DOWN | 0.68 | 0.78 | 0.71 |
| 12-15 09:18 | +10 stop | BNB | DOWN | 0.59 | 0.73 | 1.09 |
| 12-15 09:18 | +5 | DOGE | DOWN | 0.62 | 0.67 | 0.17 |
| 12-15 09:18 | +5 | NEAR | DOWN | 0.59 | 0.66 | 0.37 |
| 12-15 09:18 | +10 stop | SOL | DOWN | 0.65 | 0.77 | 0.91 |
| 12-15 09:18 | +5 | XRP | DOWN | 0.64 | 0.72 | 0.48 |
| 12-15 09:18 | +10 stop | ZEC | DOWN | 0.66 | 0.76 | 0.75 |
| 12-15 09:18 | +20 | ZEC | DOWN | 0.66 | 0.89 | 2.07 |
| 12-15 09:18 | +15 | ZEC | DOWN | 0.66 | 0.81 | 1.27 |
| 12-15 09:18 | +10 | ZEC | DOWN | 0.66 | 0.76 | 0.71 |
| 12-15 09:18 | +5 | ZEC | DOWN | 0.66 | 0.71 | 0.19 |
| 12-15 09:17 | +10 stop | ETH | DOWN | 0.69 | 0.80 | 0.83 |
| 12-15 09:17 | +20 | ETH | DOWN | 0.69 | 0.91 | 2.01 |
| 12-15 09:17 | +15 | ETH | DOWN | 0.69 | 0.91 | 2.01 |
| 12-15 09:17 | +10 | ETH | DOWN | 0.68 | 0.80 | 0.92 |
| 12-15 09:17 | +5 | ETH | DOWN | 0.69 | 0.80 | 0.83 |
| 12-15 09:17 | +10 stop | NEAR | DOWN | 0.63 | 0.74 | 0.79 |
| 12-15 09:17 | +20 | NEAR | DOWN | 0.63 | 0.84 | 1.83 |
| 12-15 09:17 | +15 | NEAR | DOWN | 0.63 | 0.84 | 1.83 |
| 12-15 09:17 | +10 | NEAR | DOWN | 0.63 | 0.74 | 0.79 |
| 12-15 09:17 | +5 | NEAR | DOWN | 0.63 | 0.68 | 0.17 |
| 12-15 09:17 | +10 stop | XRP | UP | 0.50 | 0.34 | -1.94 |
| 12-15 09:17 | +20 | XRP | UP | 0.49 | open |  |
| 12-15 09:17 | +15 | XRP | UP | 0.49 | open |  |
| 12-15 09:17 | +10 | XRP | UP | 0.50 | open |  |
| 12-15 09:17 | +5 | XRP | UP | 0.50 | 0.59 | 0.54 |
| 12-15 09:17 | +10 stop | DOGE | UP | 0.51 | 0.34 | -2.04 |
| 12-15 09:17 | +20 | DOGE | UP | 0.51 | open |  |
| 12-15 09:17 | +15 | DOGE | UP | 0.51 | open |  |
| 12-15 09:17 | +10 | DOGE | UP | 0.51 | open |  |
| 12-15 09:17 | +5 | DOGE | UP | 0.51 | 0.60 | 0.55 |
| 12-15 09:16 | +10 stop | SOL | UP | 0.60 | 0.43 | -2.05 |
| 12-15 09:16 | +20 | SOL | UP | 0.60 | open |  |
| 12-15 09:16 | +15 | SOL | UP | 0.60 | open |  |
| 12-15 09:16 | +10 | SOL | UP | 0.60 | open |  |
| 12-15 09:16 | +5 | SOL | UP | 0.59 | open |  |
