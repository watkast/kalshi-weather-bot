# Range-Scalp Bot

*Updated Mon Dec 21 08:59 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 94568 | 82487 | 12081 (246) | 0 | $-25407.39 | -4.3% |
| **+10¢** | 70074 | 55942 | 14132 (303) | 0 | $-24031.73 | -5.5% |
| **+15¢** | 58639 | 43442 | 15197 (385) | 0 | $-21514.41 | -5.9% |
| **+20¢** | 52168 | 36190 | 15978 (471) | 0 | $-19344.03 | -5.9% |
| **+10¢ (15¢ stop)** | 114254 | 113926 | 328 (198) | 0 | $-41295.72 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-21 08:48 | +5 | HYPE | DOWN | 0.67 | 0.80 | 1.06 |
| 12-21 08:47 | +10 stop | NEAR | DOWN | 0.63 | 0.78 | 1.20 |
| 12-21 08:47 | +20 | NEAR | DOWN | 0.63 | 0.83 | 1.73 |
| 12-21 08:47 | +15 | NEAR | DOWN | 0.63 | 0.78 | 1.20 |
| 12-21 08:47 | +10 | NEAR | DOWN | 0.63 | 0.78 | 1.20 |
| 12-21 08:47 | +5 | NEAR | DOWN | 0.63 | 0.70 | 0.38 |
| 12-21 08:46 | +10 stop | XRP | DOWN | 0.68 | 0.79 | 0.82 |
| 12-21 08:46 | +20 | XRP | DOWN | 0.68 | 0.93 | 2.26 |
| 12-21 08:46 | +15 | XRP | DOWN | 0.68 | 0.83 | 1.24 |
| 12-21 08:46 | +10 stop | SOL | DOWN | 0.70 | 0.80 | 0.73 |
| 12-21 08:46 | +20 | SOL | DOWN | 0.70 | 0.94 | 2.17 |
| 12-21 08:46 | +15 | SOL | DOWN | 0.70 | 0.85 | 1.26 |
| 12-21 08:46 | +10 | SOL | DOWN | 0.70 | 0.85 | 1.23 |
| 12-21 08:46 | +5 | SOL | DOWN | 0.70 | 0.76 | 0.29 |
| 12-21 08:46 | +10 stop | DOGE | DOWN | 0.68 | 0.81 | 1.03 |
| 12-21 08:46 | +20 | DOGE | DOWN | 0.68 | 0.88 | 1.76 |
| 12-21 08:46 | +15 | DOGE | DOWN | 0.67 | 0.87 | 1.76 |
| 12-21 08:46 | +10 | DOGE | DOWN | 0.67 | 0.81 | 1.13 |
| 12-21 08:46 | +5 | DOGE | DOWN | 0.67 | 0.73 | 0.30 |
| 12-21 08:46 | +10 | XRP | DOWN | 0.71 | 0.81 | 0.74 |
| 12-21 08:46 | +5 | XRP | DOWN | 0.71 | 0.79 | 0.53 |
| 12-21 08:45 | +10 stop | HYPE | DOWN | 0.64 | 0.80 | 1.31 |
| 12-21 08:45 | +20 | HYPE | DOWN | 0.64 | 0.86 | 1.94 |
| 12-21 08:45 | +15 | HYPE | DOWN | 0.64 | 0.80 | 1.31 |
| 12-21 08:45 | +10 | HYPE | DOWN | 0.64 | 0.80 | 1.31 |
| 12-21 08:45 | +5 | HYPE | DOWN | 0.64 | 0.69 | 0.18 |
| 12-21 08:45 | +10 stop | ETH | DOWN | 0.70 | 0.81 | 0.84 |
| 12-21 08:45 | +20 | ETH | DOWN | 0.70 | 0.93 | 2.10 |
| 12-21 08:45 | +15 | ETH | DOWN | 0.70 | 0.88 | 1.57 |
| 12-21 08:45 | +10 | ETH | DOWN | 0.70 | 0.81 | 0.84 |
| 12-21 08:45 | +5 | ETH | DOWN | 0.70 | 0.75 | 0.21 |
| 12-21 08:45 | +10 stop | BNB | DOWN | 0.64 | 0.78 | 1.10 |
| 12-21 08:45 | +20 | BNB | DOWN | 0.64 | 0.86 | 1.94 |
| 12-21 08:45 | +15 | BNB | DOWN | 0.64 | 0.79 | 1.21 |
| 12-21 08:45 | +10 | BNB | DOWN | 0.64 | 0.78 | 1.10 |
| 12-21 08:45 | +5 | BNB | DOWN | 0.65 | 0.71 | 0.29 |
| 12-21 08:43 | +10 stop | SOL | DOWN | 0.59 | 0.42 | -2.05 |
| 12-21 08:43 | +10 | SOL | DOWN | 0.59 | yes | -6.07 |
| 12-21 08:43 | +5 | SOL | DOWN | 0.59 | yes | -6.07 |
| 12-21 08:41 | +10 stop | SOL | DOWN | 0.65 | 0.75 | 0.70 |
