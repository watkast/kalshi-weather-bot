# Range-Scalp Bot

*Updated Wed Dec 30 02:58 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 106382 | 92823 | 13559 (281) | 4 | $-28453.02 | -4.3% |
| **+10¢** | 78636 | 62741 | 15895 (350) | 8 | $-27117.72 | -5.5% |
| **+15¢** | 65762 | 48675 | 17087 (438) | 8 | $-24320.63 | -5.9% |
| **+20¢** | 58527 | 40554 | 17973 (539) | 8 | $-21874.31 | -6.0% |
| **+10¢ (15¢ stop)** | 127983 | 127602 | 381 (229) | 0 | $-45293.19 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-30 02:55 | +5 | DOGE | DOWN | 0.40 | 0.60 | 1.66 |
| 12-30 02:55 | +5 | BNB | DOWN | 0.46 | 0.63 | 1.35 |
| 12-30 02:54 | +5 | BTC | DOWN | 0.68 | open |  |
| 12-30 02:54 | +5 | NEAR | UP | 0.62 | 0.82 | 1.72 |
| 12-30 02:54 | +5 | BNB | DOWN | 0.58 | 0.63 | 0.15 |
| 12-30 02:54 | +5 | NEAR | DOWN | 0.43 | 0.54 | 0.74 |
| 12-30 02:54 | +10 stop | BNB | DOWN | 0.57 | 0.42 | -1.86 |
| 12-30 02:54 | +20 | BNB | DOWN | 0.57 | open |  |
| 12-30 02:54 | +15 | BNB | DOWN | 0.57 | open |  |
| 12-30 02:54 | +10 | BNB | DOWN | 0.57 | open |  |
| 12-30 02:54 | +5 | BNB | DOWN | 0.57 | 0.66 | 0.56 |
| 12-30 02:54 | +10 stop | BTC | DOWN | 0.66 | 0.38 | -3.13 |
| 12-30 02:54 | +20 | BTC | DOWN | 0.66 | open |  |
| 12-30 02:54 | +15 | BTC | DOWN | 0.66 | open |  |
| 12-30 02:54 | +10 | BTC | DOWN | 0.66 | open |  |
| 12-30 02:54 | +5 | BTC | DOWN | 0.66 | 0.72 | 0.29 |
| 12-30 02:54 | +10 stop | SOL | UP | 0.54 | 0.79 | 2.20 |
| 12-30 02:53 | +10 stop | DOGE | DOWN | 0.68 | 0.46 | -2.51 |
| 12-30 02:53 | +20 | DOGE | DOWN | 0.68 | open |  |
| 12-30 02:53 | +15 | DOGE | DOWN | 0.68 | open |  |
| 12-30 02:53 | +10 | DOGE | DOWN | 0.66 | open |  |
| 12-30 02:53 | +5 | DOGE | DOWN | 0.66 | 0.75 | 0.60 |
| 12-30 02:53 | +10 stop | ETH | UP | 0.60 | 0.45 | -1.85 |
| 12-30 02:53 | +20 | ETH | UP | 0.60 | 0.82 | 1.92 |
| 12-30 02:53 | +15 | ETH | UP | 0.60 | 0.82 | 1.92 |
| 12-30 02:53 | +10 | ETH | UP | 0.60 | 0.82 | 1.92 |
| 12-30 02:53 | +5 | ETH | UP | 0.60 | 0.68 | 0.47 |
| 12-30 02:53 | +10 stop | NEAR | DOWN | 0.59 | 0.39 | -2.34 |
| 12-30 02:53 | +20 | NEAR | DOWN | 0.59 | open |  |
| 12-30 02:53 | +15 | NEAR | DOWN | 0.59 | open |  |
| 12-30 02:53 | +10 | NEAR | DOWN | 0.59 | open |  |
| 12-30 02:53 | +5 | NEAR | DOWN | 0.59 | 0.64 | 0.16 |
| 12-30 02:53 | +10 stop | XRP | UP | 0.62 | 0.76 | 1.10 |
| 12-30 02:53 | +5 | XRP | UP | 0.62 | 0.76 | 1.10 |
| 12-30 02:53 | +5 | XRP | DOWN | 0.37 | 0.54 | 1.35 |
| 12-30 02:52 | +10 stop | XRP | DOWN | 0.70 | 0.54 | -1.90 |
| 12-30 02:52 | +15 | XRP | DOWN | 0.69 | open |  |
| 12-30 02:52 | +10 | XRP | DOWN | 0.69 | open |  |
| 12-30 02:52 | +5 | XRP | DOWN | 0.69 | 0.76 | 0.42 |
| 12-30 02:51 | +10 stop | SOL | DOWN | 0.67 | 0.41 | -2.93 |
