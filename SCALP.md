# Range-Scalp Bot

*Updated Thu Dec 24 21:28 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 99166 | 86509 | 12657 (253) | 1 | $-26709.78 | -4.3% |
| **+10¢** | 73384 | 58560 | 14824 (309) | 2 | $-25423.76 | -5.5% |
| **+15¢** | 61418 | 45484 | 15934 (393) | 3 | $-22735.51 | -5.9% |
| **+20¢** | 54613 | 37848 | 16765 (489) | 4 | $-20536.04 | -6.0% |
| **+10¢ (15¢ stop)** | 119548 | 119205 | 343 (203) | 0 | $-42918.82 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-24 21:27 | +10 stop | BTC | DOWN | 0.69 | 0.83 | 1.15 |
| 12-24 21:27 | +20 | BTC | DOWN | 0.69 | open |  |
| 12-24 21:27 | +15 | BTC | DOWN | 0.69 | open |  |
| 12-24 21:27 | +10 | BTC | DOWN | 0.67 | 0.83 | 1.34 |
| 12-24 21:27 | +5 | BTC | DOWN | 0.67 | 0.83 | 1.34 |
| 12-24 21:27 | +5 | NEAR | DOWN | 0.71 | 0.84 | 1.05 |
| 12-24 21:26 | +10 stop | NEAR | DOWN | 0.62 | 0.72 | 0.68 |
| 12-24 21:26 | +20 | NEAR | DOWN | 0.62 | 0.84 | 1.93 |
| 12-24 21:26 | +15 | NEAR | DOWN | 0.64 | 0.84 | 1.74 |
| 12-24 21:26 | +10 | NEAR | DOWN | 0.61 | 0.72 | 0.78 |
| 12-24 21:26 | +5 | NEAR | DOWN | 0.60 | 0.65 | 0.17 |
| 12-24 21:26 | +10 stop | SOL | DOWN | 0.58 | 0.17 | -4.38 |
| 12-24 21:26 | +20 | SOL | DOWN | 0.58 | open |  |
| 12-24 21:26 | +15 | SOL | DOWN | 0.58 | open |  |
| 12-24 21:26 | +10 | SOL | DOWN | 0.58 | open |  |
| 12-24 21:26 | +5 | SOL | DOWN | 0.58 | 0.67 | 0.56 |
| 12-24 21:25 | +10 | DOGE | DOWN | 0.71 | open |  |
| 12-24 21:25 | +5 | DOGE | DOWN | 0.71 | open |  |
| 12-24 21:25 | +10 stop | DOGE | DOWN | 0.69 | 0.50 | -2.23 |
| 12-24 21:25 | +20 | DOGE | DOWN | 0.70 | open |  |
| 12-24 21:25 | +15 | DOGE | DOWN | 0.71 | open |  |
| 12-24 21:24 | +10 stop | XRP | UP | 0.65 | 0.95 | 2.77 |
| 12-24 21:24 | +15 | XRP | UP | 0.66 | 0.95 | 2.67 |
| 12-24 21:24 | +10 | XRP | UP | 0.66 | 0.95 | 2.69 |
| 12-24 21:24 | +5 | XRP | UP | 0.61 | 0.66 | 0.17 |
| 12-24 21:20 | +10 stop | XRP | DOWN | 0.64 | 0.75 | 0.79 |
| 12-24 21:20 | +10 | XRP | DOWN | 0.64 | 0.75 | 0.79 |
| 12-24 21:19 | +5 | XRP | DOWN | 0.69 | 0.75 | 0.31 |
| 12-24 21:18 | +5 | XRP | DOWN | 0.57 | 0.63 | 0.25 |
| 12-24 21:18 | +5 | NEAR | DOWN | 0.71 | 0.76 | 0.22 |
| 12-24 21:18 | +10 stop | XRP | DOWN | 0.56 | 0.68 | 0.86 |
| 12-24 21:18 | +20 | XRP | DOWN | 0.56 | open |  |
| 12-24 21:18 | +15 | XRP | DOWN | 0.56 | 0.75 | 1.58 |
| 12-24 21:18 | +10 | XRP | DOWN | 0.58 | 0.68 | 0.66 |
| 12-24 21:18 | +5 | XRP | DOWN | 0.58 | 0.63 | 0.15 |
| 12-24 21:17 | +10 stop | DOGE | DOWN | 0.63 | 0.73 | 0.70 |
| 12-24 21:17 | +20 | DOGE | DOWN | 0.63 | 0.83 | 1.74 |
| 12-24 21:17 | +15 | DOGE | DOWN | 0.63 | 0.80 | 1.42 |
| 12-24 21:17 | +10 | DOGE | DOWN | 0.63 | 0.73 | 0.70 |
| 12-24 21:17 | +5 | DOGE | DOWN | 0.63 | 0.72 | 0.59 |
