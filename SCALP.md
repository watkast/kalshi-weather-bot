# Range-Scalp Bot

*Updated Thu Dec 31 14:44 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 108331 | 94517 | 13814 (284) | 3 | $-29063.31 | -4.3% |
| **+10¢** | 80082 | 63885 | 16197 (354) | 3 | $-27715.84 | -5.5% |
| **+15¢** | 66966 | 49556 | 17410 (446) | 4 | $-24856.24 | -5.9% |
| **+20¢** | 59581 | 41272 | 18309 (548) | 4 | $-22341.85 | -6.0% |
| **+10¢ (15¢ stop)** | 130215 | 129825 | 390 (235) | 0 | $-45984.51 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 14:43 | +10 stop | SOL | UP | 0.25 | 0.63 | 3.49 |
| 12-31 14:43 | +5 | NEAR | UP | 0.56 | 0.67 | 0.76 |
| 12-31 14:42 | +10 stop | HYPE | DOWN | 0.67 | 0.34 | -3.62 |
| 12-31 14:42 | +10 stop | NEAR | UP | 0.54 | 0.67 | 0.96 |
| 12-31 14:42 | +15 | NEAR | UP | 0.54 | open |  |
| 12-31 14:42 | +10 | NEAR | UP | 0.53 | 0.67 | 1.06 |
| 12-31 14:42 | +5 | NEAR | UP | 0.53 | 0.59 | 0.25 |
| 12-31 14:41 | +10 stop | SOL | UP | 0.61 | 0.36 | -2.82 |
| 12-31 14:41 | +10 | SOL | UP | 0.60 | open |  |
| 12-31 14:41 | +5 | SOL | UP | 0.61 | open |  |
| 12-31 14:40 | +10 stop | SOL | UP | 0.68 | 0.82 | 1.13 |
| 12-31 14:40 | +15 | SOL | UP | 0.68 | open |  |
| 12-31 14:40 | +10 | SOL | UP | 0.68 | 0.82 | 1.13 |
| 12-31 14:40 | +5 | SOL | UP | 0.68 | 0.82 | 1.13 |
| 12-31 14:39 | +10 stop | HYPE | UP | 0.64 | 0.34 | -3.33 |
| 12-31 14:39 | +10 stop | NEAR | DOWN | 0.71 | 0.27 | -4.69 |
| 12-31 14:38 | +10 stop | XRP | UP | 0.60 | 0.88 | 2.55 |
| 12-31 14:38 | +15 | XRP | UP | 0.60 | 0.88 | 2.57 |
| 12-31 14:38 | +10 | XRP | UP | 0.60 | 0.88 | 2.57 |
| 12-31 14:38 | +5 | XRP | UP | 0.59 | 0.69 | 0.68 |
| 12-31 14:38 | +10 stop | DOGE | UP | 0.62 | 0.74 | 0.89 |
| 12-31 14:38 | +5 | DOGE | UP | 0.62 | 0.74 | 0.89 |
| 12-31 14:38 | +10 stop | HYPE | DOWN | 0.54 | 0.37 | -2.05 |
| 12-31 14:38 | +10 stop | NEAR | DOWN | 0.61 | 0.78 | 1.43 |
| 12-31 14:38 | +10 stop | SOL | UP | 0.60 | 0.83 | 2.03 |
| 12-31 14:37 | +5 | XRP | UP | 0.44 | 0.55 | 0.74 |
| 12-31 14:36 | +10 stop | ETH | UP | 0.70 | 0.94 | 2.16 |
| 12-31 14:36 | +10 | ETH | UP | 0.70 | 0.94 | 2.16 |
| 12-31 14:36 | +5 | ETH | UP | 0.71 | 0.79 | 0.53 |
| 12-31 14:36 | +10 stop | HYPE | DOWN | 0.60 | 0.72 | 0.88 |
| 12-31 14:35 | +10 stop | BNB | UP | 0.66 | 0.76 | 0.71 |
| 12-31 14:35 | +20 | BNB | UP | 0.66 | 0.88 | 1.94 |
| 12-31 14:35 | +15 | BNB | UP | 0.66 | 0.88 | 1.96 |
| 12-31 14:35 | +10 | BNB | UP | 0.65 | 0.76 | 0.81 |
| 12-31 14:35 | +5 | BNB | UP | 0.65 | 0.76 | 0.81 |
| 12-31 14:35 | +10 stop | ETH | UP | 0.63 | 0.74 | 0.79 |
| 12-31 14:35 | +20 | ETH | UP | 0.64 | 0.94 | 2.74 |
| 12-31 14:35 | +15 | ETH | UP | 0.64 | 0.79 | 1.21 |
| 12-31 14:35 | +10 | ETH | UP | 0.64 | 0.74 | 0.69 |
| 12-31 14:35 | +5 | ETH | UP | 0.63 | 0.74 | 0.79 |
