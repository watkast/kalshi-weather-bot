# Range-Scalp Bot

*Updated Tue Dec 29 23:43 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 106143 | 92606 | 13537 (281) | 6 | $-28444.60 | -4.3% |
| **+10¢** | 78461 | 62594 | 15867 (350) | 8 | $-27108.13 | -5.5% |
| **+15¢** | 65612 | 48555 | 17057 (438) | 8 | $-24320.73 | -5.9% |
| **+20¢** | 58402 | 40462 | 17940 (539) | 8 | $-21850.51 | -6.0% |
| **+10¢ (15¢ stop)** | 127726 | 127345 | 381 (229) | 0 | $-45246.36 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-29 23:42 | +5 | ETH | DOWN | 0.33 | 0.57 | 2.06 |
| 12-29 23:41 | +5 | ETH | DOWN | 0.52 | 0.59 | 0.35 |
| 12-29 23:41 | +10 stop | ETH | DOWN | 0.58 | 0.32 | -2.94 |
| 12-29 23:41 | +20 | ETH | DOWN | 0.58 | open |  |
| 12-29 23:41 | +15 | ETH | DOWN | 0.58 | open |  |
| 12-29 23:41 | +10 | ETH | DOWN | 0.59 | open |  |
| 12-29 23:41 | +5 | ETH | DOWN | 0.59 | 0.64 | 0.16 |
| 12-29 23:40 | +10 stop | HYPE | DOWN | 0.69 | 0.81 | 0.94 |
| 12-29 23:40 | +5 | NEAR | UP | 0.65 | open |  |
| 12-29 23:39 | +10 stop | NEAR | UP | 0.64 | 0.25 | -4.21 |
| 12-29 23:39 | +15 | NEAR | UP | 0.64 | open |  |
| 12-29 23:39 | +10 | NEAR | UP | 0.65 | open |  |
| 12-29 23:39 | +5 | NEAR | UP | 0.65 | 0.72 | 0.39 |
| 12-29 23:39 | +5 | XRP | UP | 0.49 | 0.66 | 1.36 |
| 12-29 23:39 | +10 stop | SOL | DOWN | 0.70 | 0.96 | 2.45 |
| 12-29 23:39 | +10 stop | BNB | DOWN | 0.63 | 0.91 | 2.59 |
| 12-29 23:39 | +10 stop | HYPE | DOWN | 0.56 | 0.71 | 1.17 |
| 12-29 23:36 | +5 | XRP | UP | 0.66 | 0.73 | 0.40 |
| 12-29 23:35 | +5 | NEAR | UP | 0.69 | 0.76 | 0.42 |
| 12-29 23:35 | +10 stop | ZEC | DOWN | 0.63 | 0.78 | 1.20 |
| 12-29 23:35 | +10 stop | DOGE | UP | 0.59 | 0.38 | -2.44 |
| 12-29 23:34 | +10 stop | SOL | DOWN | 0.54 | 0.65 | 0.76 |
| 12-29 23:34 | +10 stop | HYPE | UP | 0.69 | 0.47 | -2.53 |
| 12-29 23:34 | +10 | HYPE | UP | 0.69 | open |  |
| 12-29 23:34 | +10 stop | ETH | UP | 0.66 | 0.76 | 0.71 |
| 12-29 23:34 | +15 | ETH | UP | 0.66 | 0.81 | 1.23 |
| 12-29 23:34 | +10 | ETH | UP | 0.66 | 0.76 | 0.71 |
| 12-29 23:34 | +5 | ETH | UP | 0.66 | 0.76 | 0.71 |
| 12-29 23:33 | +10 stop | XRP | UP | 0.64 | 0.36 | -3.14 |
| 12-29 23:33 | +10 | XRP | UP | 0.64 | open |  |
| 12-29 23:33 | +10 stop | ZEC | UP | 0.55 | 0.38 | -2.04 |
| 12-29 23:33 | +20 | ZEC | UP | 0.54 | 0.81 | 2.41 |
| 12-29 23:33 | +15 | ZEC | UP | 0.55 | 0.81 | 2.32 |
| 12-29 23:33 | +10 | ZEC | UP | 0.55 | 0.81 | 2.32 |
| 12-29 23:33 | +5 | ZEC | UP | 0.55 | 0.81 | 2.32 |
| 12-29 23:33 | +5 | HYPE | UP | 0.71 | open |  |
| 12-29 23:32 | +10 stop | DOGE | UP | 0.67 | 0.51 | -1.94 |
| 12-29 23:32 | +10 | DOGE | UP | 0.69 | open |  |
| 12-29 23:31 | +5 | DOGE | UP | 0.64 | open |  |
| 12-29 23:31 | +5 | XRP | UP | 0.65 | 0.72 | 0.39 |
