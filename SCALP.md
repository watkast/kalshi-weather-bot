# Range-Scalp Bot

*Updated Mon Dec 21 10:21 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 94673 | 82581 | 12092 (247) | 4 | $-25421.90 | -4.3% |
| **+10¢** | 70147 | 56001 | 14146 (304) | 4 | $-24054.99 | -5.5% |
| **+15¢** | 58698 | 43484 | 15214 (385) | 5 | $-21561.46 | -5.9% |
| **+20¢** | 52215 | 36219 | 15996 (472) | 6 | $-19387.76 | -5.9% |
| **+10¢ (15¢ stop)** | 114374 | 114046 | 328 (198) | 4 | $-41341.66 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-21 10:21 | +5 | ETH | DOWN | 0.61 | open |  |
| 12-21 10:20 | +5 | ETH | DOWN | 0.60 | 0.65 | 0.17 |
| 12-21 10:20 | +10 stop | BTC | UP | 0.59 | open |  |
| 12-21 10:20 | +10 stop | SOL | UP | 0.61 | open |  |
| 12-21 10:20 | +10 stop | XRP | DOWN | 0.70 | open |  |
| 12-21 10:20 | +20 | XRP | DOWN | 0.70 | open |  |
| 12-21 10:20 | +15 | XRP | DOWN | 0.70 | open |  |
| 12-21 10:20 | +10 | XRP | DOWN | 0.70 | open |  |
| 12-21 10:20 | +5 | XRP | DOWN | 0.70 | open |  |
| 12-21 10:20 | +10 stop | ETH | DOWN | 0.61 | open |  |
| 12-21 10:20 | +15 | ETH | DOWN | 0.61 | open |  |
| 12-21 10:20 | +10 | ETH | DOWN | 0.59 | open |  |
| 12-21 10:20 | +5 | ETH | DOWN | 0.57 | 0.62 | 0.15 |
| 12-21 10:20 | +10 stop | DOGE | DOWN | 0.63 | 0.78 | 1.20 |
| 12-21 10:20 | +15 | DOGE | DOWN | 0.63 | 0.78 | 1.20 |
| 12-21 10:20 | +10 | DOGE | DOWN | 0.66 | 0.78 | 0.91 |
| 12-21 10:20 | +5 | DOGE | DOWN | 0.66 | 0.71 | 0.19 |
| 12-21 10:20 | +10 stop | BNB | DOWN | 0.61 | 0.73 | 0.89 |
| 12-21 10:20 | +5 | BNB | DOWN | 0.61 | 0.73 | 0.89 |
| 12-21 10:20 | +10 stop | BTC | DOWN | 0.44 | 0.56 | 0.84 |
| 12-21 10:18 | +10 stop | BNB | DOWN | 0.59 | 0.72 | 0.94 |
| 12-21 10:18 | +5 | XRP | DOWN | 0.59 | 0.79 | 1.67 |
| 12-21 10:18 | +5 | DOGE | DOWN | 0.60 | 0.68 | 0.50 |
| 12-21 10:18 | +10 stop | BTC | UP | 0.64 | 0.39 | -2.84 |
| 12-21 10:18 | +10 | BTC | UP | 0.66 | open |  |
| 12-21 10:18 | +5 | BTC | UP | 0.66 | open |  |
| 12-21 10:18 | +5 | SOL | UP | 0.64 | open |  |
| 12-21 10:17 | +5 | DOGE | DOWN | 0.48 | 0.65 | 1.36 |
| 12-21 10:17 | +5 | XRP | DOWN | 0.48 | 0.65 | 1.36 |
| 12-21 10:17 | +5 | ETH | DOWN | 0.64 | 0.71 | 0.43 |
| 12-21 10:17 | +10 stop | BNB | DOWN | 0.63 | 0.48 | -1.85 |
| 12-21 10:17 | +20 | BNB | DOWN | 0.63 | open |  |
| 12-21 10:17 | +15 | BNB | DOWN | 0.63 | open |  |
| 12-21 10:17 | +10 | BNB | DOWN | 0.63 | 0.73 | 0.69 |
| 12-21 10:17 | +5 | BNB | DOWN | 0.63 | 0.72 | 0.58 |
| 12-21 10:16 | +10 stop | ETH | DOWN | 0.56 | 0.71 | 1.17 |
| 12-21 10:16 | +20 | ETH | DOWN | 0.56 | open |  |
| 12-21 10:16 | +15 | ETH | DOWN | 0.56 | 0.71 | 1.17 |
| 12-21 10:16 | +10 | ETH | DOWN | 0.56 | 0.71 | 1.17 |
| 12-21 10:16 | +5 | ETH | DOWN | 0.56 | 0.61 | 0.15 |
