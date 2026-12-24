# Range-Scalp Bot

*Updated Thu Dec 24 17:43 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 98885 | 86276 | 12609 (253) | 4 | $-26537.55 | -4.3% |
| **+10¢** | 73177 | 58406 | 14771 (309) | 4 | $-25253.97 | -5.5% |
| **+15¢** | 61252 | 45376 | 15876 (393) | 6 | $-22553.94 | -5.9% |
| **+20¢** | 54467 | 37762 | 16705 (488) | 6 | $-20358.99 | -6.0% |
| **+10¢ (15¢ stop)** | 119220 | 118877 | 343 (203) | 0 | $-42826.81 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-24 17:41 | +10 stop | XRP | UP | 0.59 | 0.71 | 0.84 |
| 12-24 17:41 | +10 | XRP | UP | 0.60 | 0.71 | 0.78 |
| 12-24 17:41 | +5 | XRP | UP | 0.61 | 0.68 | 0.37 |
| 12-24 17:41 | +10 stop | BNB | UP | 0.67 | 0.49 | -2.14 |
| 12-24 17:40 | +10 stop | HYPE | UP | 0.24 | 0.03 | -2.24 |
| 12-24 17:39 | +10 stop | XRP | DOWN | 0.56 | 0.68 | 0.86 |
| 12-24 17:39 | +10 | XRP | DOWN | 0.56 | 0.68 | 0.86 |
| 12-24 17:39 | +5 | XRP | DOWN | 0.56 | 0.68 | 0.86 |
| 12-24 17:38 | +10 stop | BNB | DOWN | 0.56 | 0.34 | -2.54 |
| 12-24 17:38 | +10 | BNB | DOWN | 0.56 | open |  |
| 12-24 17:38 | +5 | BNB | DOWN | 0.56 | open |  |
| 12-24 17:38 | +10 stop | BTC | UP | 0.63 | 0.73 | 0.69 |
| 12-24 17:38 | +15 | BTC | UP | 0.62 | 0.93 | 2.84 |
| 12-24 17:37 | +10 stop | NEAR | UP | 0.66 | 0.49 | -2.04 |
| 12-24 17:37 | +10 | NEAR | UP | 0.66 | 0.82 | 1.33 |
| 12-24 17:37 | +5 | NEAR | UP | 0.66 | 0.82 | 1.33 |
| 12-24 17:37 | +10 | BTC | UP | 0.71 | 0.93 | 1.96 |
| 12-24 17:37 | +10 stop | XRP | DOWN | 0.67 | 0.77 | 0.71 |
| 12-24 17:37 | +20 | XRP | DOWN | 0.67 | open |  |
| 12-24 17:37 | +15 | XRP | DOWN | 0.67 | open |  |
| 12-24 17:37 | +10 | XRP | DOWN | 0.67 | 0.77 | 0.71 |
| 12-24 17:37 | +5 | XRP | DOWN | 0.68 | 0.73 | 0.20 |
| 12-24 17:37 | +5 | BTC | UP | 0.69 | 0.93 | 2.16 |
| 12-24 17:36 | +10 stop | NEAR | UP | 0.64 | 0.74 | 0.69 |
| 12-24 17:36 | +10 | NEAR | UP | 0.64 | 0.74 | 0.69 |
| 12-24 17:36 | +5 | NEAR | UP | 0.64 | 0.74 | 0.69 |
| 12-24 17:36 | +5 | BTC | UP | 0.53 | 0.58 | 0.14 |
| 12-24 17:36 | +5 | HYPE | DOWN | 0.64 | 0.76 | 0.90 |
| 12-24 17:35 | +10 stop | BNB | DOWN | 0.51 | 0.66 | 1.16 |
| 12-24 17:35 | +20 | BNB | DOWN | 0.51 | open |  |
| 12-24 17:35 | +15 | BNB | DOWN | 0.52 | open |  |
| 12-24 17:35 | +10 | BNB | DOWN | 0.52 | 0.66 | 1.06 |
| 12-24 17:35 | +5 | BNB | DOWN | 0.52 | 0.66 | 1.06 |
| 12-24 17:35 | +10 stop | BTC | UP | 0.57 | 0.71 | 1.07 |
| 12-24 17:35 | +20 | BTC | UP | 0.56 | 0.93 | 3.43 |
| 12-24 17:35 | +15 | BTC | UP | 0.56 | 0.71 | 1.17 |
| 12-24 17:35 | +10 | BTC | UP | 0.56 | 0.66 | 0.66 |
| 12-24 17:35 | +5 | BTC | UP | 0.56 | 0.61 | 0.15 |
| 12-24 17:35 | +10 stop | ETH | UP | 0.65 | 0.84 | 1.64 |
| 12-24 17:35 | +10 stop | NEAR | DOWN | 0.38 | 0.59 | 1.76 |
