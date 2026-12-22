# Range-Scalp Bot

*Updated Tue Dec 22 02:54 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 95515 | 83328 | 12187 (250) | 1 | $-25570.89 | -4.3% |
| **+10¢** | 70744 | 56487 | 14257 (306) | 1 | $-24178.36 | -5.4% |
| **+15¢** | 59202 | 43865 | 15337 (390) | 2 | $-21656.58 | -5.8% |
| **+20¢** | 52646 | 36516 | 16130 (480) | 2 | $-19502.72 | -5.9% |
| **+10¢ (15¢ stop)** | 115315 | 114984 | 331 (199) | 0 | $-41646.49 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 02:49 | +10 stop | ETH | DOWN | 0.71 | 0.84 | 1.06 |
| 12-22 02:49 | +20 | ETH | DOWN | 0.71 | 0.92 | 1.95 |
| 12-22 02:49 | +10 | ETH | DOWN | 0.71 | 0.84 | 1.06 |
| 12-22 02:49 | +5 | ETH | DOWN | 0.71 | 0.78 | 0.43 |
| 12-22 02:49 | +5 | DOGE | DOWN | 0.67 | 0.73 | 0.30 |
| 12-22 02:49 | +10 stop | NEAR | DOWN | 0.55 | 0.67 | 0.86 |
| 12-22 02:49 | +15 | NEAR | DOWN | 0.55 | 0.74 | 1.58 |
| 12-22 02:49 | +10 | NEAR | DOWN | 0.55 | 0.67 | 0.86 |
| 12-22 02:49 | +5 | NEAR | DOWN | 0.55 | 0.67 | 0.86 |
| 12-22 02:49 | +10 stop | HYPE | DOWN | 0.64 | 0.78 | 1.10 |
| 12-22 02:48 | +15 | ETH | DOWN | 0.66 | 0.84 | 1.54 |
| 12-22 02:47 | +5 | BTC | DOWN | 0.71 | 0.76 | 0.22 |
| 12-22 02:47 | +10 stop | ETH | DOWN | 0.62 | 0.73 | 0.79 |
| 12-22 02:47 | +10 | ETH | DOWN | 0.62 | 0.73 | 0.79 |
| 12-22 02:47 | +5 | ETH | DOWN | 0.62 | 0.68 | 0.27 |
| 12-22 02:47 | +5 | NEAR | DOWN | 0.61 | 0.73 | 0.89 |
| 12-22 02:47 | +10 stop | HYPE | UP | 0.55 | 0.31 | -2.73 |
| 12-22 02:47 | +5 | BNB | DOWN | 0.64 | 0.73 | 0.59 |
| 12-22 02:47 | +10 stop | ETH | DOWN | 0.47 | 0.58 | 0.74 |
| 12-22 02:47 | +20 | ETH | DOWN | 0.47 | 0.68 | 1.76 |
| 12-22 02:47 | +15 | ETH | DOWN | 0.48 | 0.66 | 1.46 |
| 12-22 02:47 | +10 | ETH | DOWN | 0.48 | 0.58 | 0.64 |
| 12-22 02:47 | +5 | ETH | DOWN | 0.49 | 0.58 | 0.54 |
| 12-22 02:47 | +10 stop | NEAR | DOWN | 0.54 | 0.73 | 1.58 |
| 12-22 02:47 | +20 | NEAR | DOWN | 0.54 | 0.74 | 1.68 |
| 12-22 02:47 | +15 | NEAR | DOWN | 0.54 | 0.73 | 1.58 |
| 12-22 02:47 | +10 | NEAR | DOWN | 0.54 | 0.73 | 1.58 |
| 12-22 02:47 | +5 | NEAR | DOWN | 0.54 | 0.59 | 0.15 |
| 12-22 02:47 | +10 stop | XRP | DOWN | 0.51 | 0.63 | 0.85 |
| 12-22 02:47 | +20 | XRP | DOWN | 0.51 | 0.73 | 1.88 |
| 12-22 02:47 | +15 | XRP | DOWN | 0.51 | 0.73 | 1.88 |
| 12-22 02:47 | +10 | XRP | DOWN | 0.51 | 0.63 | 0.85 |
| 12-22 02:47 | +5 | XRP | DOWN | 0.51 | 0.57 | 0.24 |
| 12-22 02:46 | +10 stop | DOGE | DOWN | 0.65 | 0.79 | 1.12 |
| 12-22 02:46 | +20 | DOGE | DOWN | 0.65 | 0.85 | 1.75 |
| 12-22 02:46 | +15 | DOGE | DOWN | 0.65 | 0.80 | 1.22 |
| 12-22 02:46 | +10 | DOGE | DOWN | 0.65 | 0.79 | 1.12 |
| 12-22 02:46 | +5 | DOGE | DOWN | 0.65 | 0.72 | 0.39 |
| 12-22 02:46 | +10 stop | HYPE | UP | 0.68 | 0.52 | -1.94 |
| 12-22 02:46 | +20 | HYPE | UP | 0.68 | open |  |
