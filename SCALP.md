# Range-Scalp Bot

*Updated Fri Dec 25 17:25 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 100224 | 87434 | 12790 (263) | 4 | $-26901.51 | -4.3% |
| **+10¢** | 74157 | 59181 | 14976 (321) | 4 | $-25574.82 | -5.5% |
| **+15¢** | 62055 | 45960 | 16095 (404) | 5 | $-22853.84 | -5.9% |
| **+20¢** | 55190 | 38252 | 16938 (503) | 7 | $-20602.37 | -6.0% |
| **+10¢ (15¢ stop)** | 120725 | 120365 | 360 (214) | 3 | $-43192.23 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-25 17:24 | +10 stop | XRP | DOWN | 0.66 | open |  |
| 12-25 17:24 | +10 stop | BTC | DOWN | 0.64 | 0.74 | 0.69 |
| 12-25 17:24 | +10 stop | ETH | DOWN | 0.62 | open |  |
| 12-25 17:24 | +10 stop | HYPE | DOWN | 0.68 | open |  |
| 12-25 17:24 | +10 stop | ZEC | DOWN | 0.55 | 0.67 | 0.86 |
| 12-25 17:24 | +10 stop | DOGE | DOWN | 0.63 | 0.74 | 0.79 |
| 12-25 17:24 | +10 stop | NEAR | DOWN | 0.64 | 0.82 | 1.52 |
| 12-25 17:23 | +10 stop | NEAR | UP | 0.66 | 0.38 | -3.13 |
| 12-25 17:23 | +10 stop | SOL | DOWN | 0.63 | 0.74 | 0.79 |
| 12-25 17:23 | +10 stop | XRP | UP | 0.56 | 0.40 | -1.95 |
| 12-25 17:23 | +10 stop | ZEC | UP | 0.59 | 0.43 | -1.94 |
| 12-25 17:22 | +10 stop | BNB | DOWN | 0.63 | 0.74 | 0.79 |
| 12-25 17:22 | +20 | BNB | DOWN | 0.63 | 0.91 | 2.60 |
| 12-25 17:22 | +15 | BNB | DOWN | 0.63 | 0.91 | 2.60 |
| 12-25 17:22 | +10 | BNB | DOWN | 0.64 | 0.74 | 0.69 |
| 12-25 17:22 | +5 | BNB | DOWN | 0.63 | 0.72 | 0.56 |
| 12-25 17:21 | +10 stop | BTC | UP | 0.63 | 0.38 | -2.84 |
| 12-25 17:21 | +10 stop | DOGE | UP | 0.65 | 0.38 | -3.03 |
| 12-25 17:21 | +10 stop | ETH | UP | 0.64 | 0.40 | -2.74 |
| 12-25 17:21 | +10 stop | ZEC | UP | 0.67 | 0.79 | 0.92 |
| 12-25 17:21 | +10 stop | HYPE | UP | 0.69 | 0.48 | -2.42 |
| 12-25 17:21 | +5 | DOGE | UP | 0.70 | open |  |
| 12-25 17:20 | +10 stop | SOL | DOWN | 0.66 | 0.51 | -1.84 |
| 12-25 17:20 | +20 | SOL | DOWN | 0.66 | 0.87 | 1.86 |
| 12-25 17:20 | +15 | SOL | DOWN | 0.68 | 0.85 | 1.45 |
| 12-25 17:20 | +10 | SOL | DOWN | 0.68 | 0.81 | 1.03 |
| 12-25 17:20 | +5 | SOL | DOWN | 0.68 | 0.74 | 0.30 |
| 12-25 17:20 | +10 stop | BTC | DOWN | 0.62 | 0.44 | -2.15 |
| 12-25 17:20 | +20 | BTC | DOWN | 0.62 | open |  |
| 12-25 17:20 | +15 | BTC | DOWN | 0.62 | open |  |
| 12-25 17:20 | +10 | BTC | DOWN | 0.62 | 0.74 | 0.89 |
| 12-25 17:20 | +5 | BTC | DOWN | 0.62 | 0.74 | 0.89 |
| 12-25 17:20 | +10 stop | NEAR | UP | 0.61 | 0.73 | 0.89 |
| 12-25 17:20 | +5 | DOGE | DOWN | 0.51 | 0.61 | 0.65 |
| 12-25 17:20 | +10 stop | ZEC | DOWN | 0.69 | 0.41 | -3.12 |
| 12-25 17:20 | +10 | ZEC | DOWN | 0.69 | open |  |
| 12-25 17:20 | +5 | ZEC | DOWN | 0.69 | open |  |
| 12-25 17:20 | +10 stop | ETH | DOWN | 0.68 | 0.45 | -2.64 |
| 12-25 17:20 | +20 | ETH | DOWN | 0.68 | open |  |
| 12-25 17:20 | +15 | ETH | DOWN | 0.68 | open |  |
