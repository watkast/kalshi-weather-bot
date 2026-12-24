# Range-Scalp Bot

*Updated Thu Dec 24 18:44 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 98943 | 86327 | 12616 (253) | 0 | $-26553.69 | -4.3% |
| **+10¢** | 73220 | 58440 | 14780 (309) | 0 | $-25274.21 | -5.5% |
| **+15¢** | 61291 | 45403 | 15888 (393) | 0 | $-22582.40 | -5.9% |
| **+20¢** | 54504 | 37786 | 16718 (488) | 0 | $-20389.13 | -6.0% |
| **+10¢ (15¢ stop)** | 119272 | 118929 | 343 (203) | 0 | $-42804.27 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-24 18:34 | +20 | BNB | DOWN | 0.65 | 0.93 | 2.61 |
| 12-24 18:34 | +15 | BNB | DOWN | 0.65 | 0.84 | 1.64 |
| 12-24 18:34 | +5 | BNB | DOWN | 0.65 | 0.71 | 0.29 |
| 12-24 18:34 | +10 stop | NEAR | DOWN | 0.64 | 0.83 | 1.63 |
| 12-24 18:34 | +10 | NEAR | DOWN | 0.64 | 0.83 | 1.63 |
| 12-24 18:34 | +5 | NEAR | DOWN | 0.64 | 0.70 | 0.28 |
| 12-24 18:33 | +10 stop | XRP | DOWN | 0.71 | 0.81 | 0.74 |
| 12-24 18:33 | +10 | XRP | DOWN | 0.71 | 0.81 | 0.74 |
| 12-24 18:33 | +5 | XRP | DOWN | 0.71 | 0.81 | 0.74 |
| 12-24 18:33 | +10 stop | DOGE | DOWN | 0.61 | 0.74 | 0.99 |
| 12-24 18:33 | +10 | DOGE | DOWN | 0.61 | 0.74 | 0.99 |
| 12-24 18:33 | +15 | HYPE | DOWN | 0.54 | 0.75 | 1.78 |
| 12-24 18:33 | +5 | HYPE | DOWN | 0.54 | 0.61 | 0.35 |
| 12-24 18:33 | +5 | DOGE | DOWN | 0.62 | 0.74 | 0.91 |
| 12-24 18:33 | +10 stop | ETH | DOWN | 0.56 | 0.67 | 0.76 |
| 12-24 18:33 | +10 | ETH | DOWN | 0.56 | 0.67 | 0.76 |
| 12-24 18:33 | +5 | ETH | DOWN | 0.56 | 0.67 | 0.76 |
| 12-24 18:33 | +5 | SOL | DOWN | 0.62 | 0.69 | 0.38 |
| 12-24 18:33 | +5 | BTC | DOWN | 0.70 | 0.87 | 1.47 |
| 12-24 18:32 | +10 stop | BNB | DOWN | 0.64 | 0.75 | 0.79 |
| 12-24 18:32 | +10 | BNB | DOWN | 0.64 | 0.75 | 0.79 |
| 12-24 18:32 | +10 stop | HYPE | DOWN | 0.56 | 0.75 | 1.58 |
| 12-24 18:32 | +10 | HYPE | DOWN | 0.56 | 0.75 | 1.58 |
| 12-24 18:32 | +5 | XRP | DOWN | 0.57 | 0.62 | 0.15 |
| 12-24 18:32 | +5 | NEAR | DOWN | 0.64 | 0.71 | 0.38 |
| 12-24 18:32 | +5 | BNB | DOWN | 0.60 | 0.66 | 0.27 |
| 12-24 18:32 | +10 stop | BTC | DOWN | 0.58 | 0.72 | 1.07 |
| 12-24 18:32 | +10 | BTC | DOWN | 0.58 | 0.72 | 1.07 |
| 12-24 18:32 | +5 | BTC | DOWN | 0.57 | 0.63 | 0.25 |
| 12-24 18:32 | +10 stop | ETH | DOWN | 0.47 | 0.60 | 0.95 |
| 12-24 18:32 | +20 | ETH | DOWN | 0.47 | 0.67 | 1.66 |
| 12-24 18:32 | +15 | ETH | DOWN | 0.47 | 0.67 | 1.66 |
| 12-24 18:32 | +10 | ETH | DOWN | 0.47 | 0.60 | 0.95 |
| 12-24 18:32 | +5 | ETH | DOWN | 0.49 | 0.60 | 0.75 |
| 12-24 18:32 | +5 | HYPE | DOWN | 0.57 | 0.63 | 0.25 |
| 12-24 18:31 | +10 stop | HYPE | DOWN | 0.45 | 0.58 | 0.94 |
| 12-24 18:31 | +20 | HYPE | DOWN | 0.45 | 0.75 | 2.68 |
| 12-24 18:31 | +15 | HYPE | DOWN | 0.45 | 0.63 | 1.45 |
| 12-24 18:31 | +10 | HYPE | DOWN | 0.45 | 0.58 | 0.94 |
| 12-24 18:31 | +5 | HYPE | DOWN | 0.45 | 0.54 | 0.54 |
