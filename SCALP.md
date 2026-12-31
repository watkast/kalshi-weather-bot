# Range-Scalp Bot

*Updated Thu Dec 31 15:28 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 108407 | 94580 | 13827 (284) | 1 | $-29101.70 | -4.3% |
| **+10¢** | 80135 | 63925 | 16210 (354) | 2 | $-27753.35 | -5.5% |
| **+15¢** | 67005 | 49581 | 17424 (446) | 2 | $-24902.19 | -5.9% |
| **+20¢** | 59614 | 41292 | 18322 (548) | 2 | $-22379.10 | -6.0% |
| **+10¢ (15¢ stop)** | 130305 | 129915 | 390 (235) | 0 | $-46014.01 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 15:27 | +10 stop | BTC | UP | 0.60 | 0.74 | 1.09 |
| 12-31 15:27 | +5 | BTC | UP | 0.60 | 0.74 | 1.09 |
| 12-31 15:27 | +10 stop | DOGE | UP | 0.67 | 0.91 | 2.22 |
| 12-31 15:27 | +5 | DOGE | UP | 0.65 | 0.91 | 2.42 |
| 12-31 15:27 | +10 stop | DOGE | UP | 0.54 | 0.68 | 1.06 |
| 12-31 15:27 | +15 | DOGE | UP | 0.54 | 0.91 | 3.50 |
| 12-31 15:27 | +5 | DOGE | UP | 0.54 | 0.68 | 1.06 |
| 12-31 15:27 | +10 stop | SOL | UP | 0.40 | 0.66 | 2.27 |
| 12-31 15:27 | +15 | SOL | UP | 0.40 | 0.66 | 2.27 |
| 12-31 15:27 | +10 | SOL | UP | 0.39 | 0.66 | 2.37 |
| 12-31 15:27 | +5 | SOL | UP | 0.39 | 0.66 | 2.37 |
| 12-31 15:26 | +10 stop | DOGE | DOWN | 0.66 | 0.31 | -3.81 |
| 12-31 15:26 | +10 | DOGE | DOWN | 0.66 | open |  |
| 12-31 15:26 | +5 | DOGE | DOWN | 0.66 | 0.72 | 0.29 |
| 12-31 15:26 | +10 stop | ETH | DOWN | 0.65 | 0.49 | -1.94 |
| 12-31 15:26 | +5 | ETH | DOWN | 0.60 | open |  |
| 12-31 15:24 | +10 stop | BTC | DOWN | 0.64 | 0.23 | -4.40 |
| 12-31 15:24 | +5 | BNB | UP | 0.62 | 0.92 | 2.75 |
| 12-31 15:24 | +5 | BTC | DOWN | 0.64 | 0.69 | 0.18 |
| 12-31 15:24 | +10 stop | NEAR | UP | 0.65 | 0.18 | -4.97 |
| 12-31 15:24 | +10 stop | BNB | UP | 0.64 | 0.92 | 2.55 |
| 12-31 15:24 | +5 | BNB | UP | 0.57 | 0.69 | 0.87 |
| 12-31 15:24 | +10 stop | ETH | UP | 0.50 | 0.34 | -1.94 |
| 12-31 15:24 | +10 | ETH | UP | 0.51 | 0.68 | 1.36 |
| 12-31 15:24 | +5 | ETH | UP | 0.51 | 0.58 | 0.34 |
| 12-31 15:24 | +10 stop | SOL | DOWN | 0.56 | 0.74 | 1.48 |
| 12-31 15:24 | +15 | SOL | DOWN | 0.56 | 0.74 | 1.48 |
| 12-31 15:24 | +10 | SOL | DOWN | 0.57 | 0.74 | 1.38 |
| 12-31 15:24 | +5 | SOL | DOWN | 0.58 | 0.74 | 1.28 |
| 12-31 15:23 | +10 | DOGE | DOWN | 0.47 | 0.67 | 1.66 |
| 12-31 15:23 | +5 | DOGE | DOWN | 0.48 | 0.67 | 1.56 |
| 12-31 15:23 | +10 stop | BNB | UP | 0.59 | 0.69 | 0.68 |
| 12-31 15:23 | +15 | BNB | UP | 0.59 | 0.92 | 3.05 |
| 12-31 15:23 | +5 | BNB | UP | 0.59 | 0.65 | 0.27 |
| 12-31 15:23 | +10 stop | ETH | UP | 0.50 | 0.60 | 0.65 |
| 12-31 15:23 | +10 | ETH | UP | 0.50 | 0.60 | 0.65 |
| 12-31 15:23 | +5 | ETH | UP | 0.50 | 0.60 | 0.65 |
| 12-31 15:23 | +10 stop | BTC | UP | 0.56 | 0.32 | -2.74 |
| 12-31 15:23 | +5 | BTC | UP | 0.56 | 0.62 | 0.25 |
| 12-31 15:23 | +20 | SOL | DOWN | 0.71 | open |  |
