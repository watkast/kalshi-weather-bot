# Range-Scalp Bot

*Updated Wed Dec 30 04:40 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 106493 | 92917 | 13576 (281) | 6 | $-28510.74 | -4.3% |
| **+10¢** | 78726 | 62809 | 15917 (350) | 6 | $-27183.55 | -5.5% |
| **+15¢** | 65835 | 48724 | 17111 (440) | 8 | $-24377.53 | -5.9% |
| **+20¢** | 58590 | 40593 | 17997 (541) | 9 | $-21926.20 | -6.0% |
| **+10¢ (15¢ stop)** | 128118 | 127737 | 381 (229) | 2 | $-45298.00 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-30 04:40 | +5 | BNB | UP | 0.56 | 0.61 | 0.15 |
| 12-30 04:39 | +5 | DOGE | DOWN | 0.56 | open |  |
| 12-30 04:39 | +10 stop | SOL | DOWN | 0.64 | 0.48 | -1.95 |
| 12-30 04:39 | +10 | SOL | DOWN | 0.64 | open |  |
| 12-30 04:39 | +10 stop | DOGE | DOWN | 0.57 | open |  |
| 12-30 04:39 | +10 stop | ETH | UP | 0.69 | 0.79 | 0.73 |
| 12-30 04:39 | +10 stop | HYPE | DOWN | 0.62 | open |  |
| 12-30 04:39 | +5 | SOL | DOWN | 0.64 | open |  |
| 12-30 04:39 | +10 stop | DOGE | UP | 0.38 | 0.60 | 1.86 |
| 12-30 04:39 | +10 stop | BNB | UP | 0.57 | 0.73 | 1.28 |
| 12-30 04:39 | +10 | BNB | UP | 0.57 | 0.73 | 1.28 |
| 12-30 04:39 | +5 | BNB | UP | 0.57 | 0.66 | 0.56 |
| 12-30 04:39 | +10 stop | XRP | DOWN | 0.67 | 0.80 | 1.02 |
| 12-30 04:39 | +15 | XRP | DOWN | 0.66 | open |  |
| 12-30 04:39 | +10 | XRP | DOWN | 0.66 | 0.76 | 0.71 |
| 12-30 04:39 | +5 | XRP | DOWN | 0.66 | 0.76 | 0.71 |
| 12-30 04:39 | +10 stop | BTC | DOWN | 0.63 | 0.80 | 1.41 |
| 12-30 04:39 | +15 | BTC | DOWN | 0.63 | 0.80 | 1.41 |
| 12-30 04:39 | +10 | BTC | DOWN | 0.63 | 0.80 | 1.41 |
| 12-30 04:39 | +5 | BTC | DOWN | 0.63 | 0.68 | 0.17 |
| 12-30 04:39 | +10 stop | SOL | DOWN | 0.49 | 0.67 | 1.46 |
| 12-30 04:39 | +10 | SOL | DOWN | 0.49 | 0.67 | 1.46 |
| 12-30 04:39 | +5 | SOL | DOWN | 0.49 | 0.55 | 0.24 |
| 12-30 04:38 | +20 | DOGE | DOWN | 0.53 | open |  |
| 12-30 04:38 | +15 | DOGE | DOWN | 0.53 | open |  |
| 12-30 04:38 | +10 | DOGE | DOWN | 0.53 | open |  |
| 12-30 04:38 | +5 | DOGE | DOWN | 0.53 | 0.62 | 0.55 |
| 12-30 04:38 | +10 stop | ZEC | UP | 0.67 | 0.81 | 1.13 |
| 12-30 04:38 | +10 stop | HYPE | DOWN | 0.64 | 0.45 | -2.25 |
| 12-30 04:38 | +10 stop | NEAR | DOWN | 0.49 | 0.60 | 0.75 |
| 12-30 04:36 | +10 stop | ZEC | UP | 0.67 | 0.47 | -2.33 |
| 12-30 04:36 | +10 stop | DOGE | DOWN | 0.68 | 0.45 | -2.64 |
| 12-30 04:36 | +10 stop | SOL | DOWN | 0.68 | 0.78 | 0.71 |
| 12-30 04:36 | +5 | SOL | DOWN | 0.68 | 0.78 | 0.71 |
| 12-30 04:36 | +10 stop | BNB | DOWN | 0.64 | 0.74 | 0.69 |
| 12-30 04:36 | +10 | BNB | DOWN | 0.63 | 0.74 | 0.79 |
| 12-30 04:36 | +5 | BNB | DOWN | 0.63 | 0.69 | 0.28 |
| 12-30 04:36 | +10 stop | ETH | UP | 0.54 | 0.67 | 0.96 |
| 12-30 04:36 | +10 stop | NEAR | UP | 0.60 | 0.40 | -2.34 |
| 12-30 04:36 | +10 stop | HYPE | UP | 0.59 | 0.38 | -2.44 |
