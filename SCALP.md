# Range-Scalp Bot

*Updated Fri Dec 18 02:36 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 89258 | 77843 | 11415 (230) | 0 | $-24093.79 | -4.3% |
| **+10¢** | 66225 | 52876 | 13349 (286) | 0 | $-22672.52 | -5.4% |
| **+15¢** | 55441 | 41078 | 14363 (363) | 0 | $-20366.89 | -5.9% |
| **+20¢** | 49336 | 34237 | 15099 (445) | 2 | $-18292.77 | -5.9% |
| **+10¢ (15¢ stop)** | 108023 | 107718 | 305 (185) | 0 | $-39278.10 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-18 02:32 | +5 | HYPE | DOWN | 0.65 | 0.71 | 0.29 |
| 12-18 02:32 | +10 stop | HYPE | DOWN | 0.56 | 0.67 | 0.76 |
| 12-18 02:32 | +20 | HYPE | DOWN | 0.56 | 0.81 | 2.21 |
| 12-18 02:32 | +15 | HYPE | DOWN | 0.56 | 0.71 | 1.17 |
| 12-18 02:32 | +10 | HYPE | DOWN | 0.56 | 0.67 | 0.76 |
| 12-18 02:32 | +5 | HYPE | DOWN | 0.57 | 0.62 | 0.15 |
| 12-18 02:31 | +10 stop | NEAR | DOWN | 0.69 | 0.81 | 0.94 |
| 12-18 02:31 | +20 | NEAR | DOWN | 0.69 | open |  |
| 12-18 02:31 | +15 | NEAR | DOWN | 0.69 | 0.84 | 1.25 |
| 12-18 02:31 | +10 | NEAR | DOWN | 0.69 | 0.81 | 0.94 |
| 12-18 02:31 | +5 | NEAR | DOWN | 0.69 | 0.74 | 0.21 |
| 12-18 02:31 | +10 stop | XRP | DOWN | 0.67 | 0.77 | 0.71 |
| 12-18 02:31 | +20 | XRP | DOWN | 0.67 | open |  |
| 12-18 02:31 | +15 | XRP | DOWN | 0.67 | 0.85 | 1.55 |
| 12-18 02:31 | +10 | XRP | DOWN | 0.67 | 0.77 | 0.71 |
| 12-18 02:31 | +5 | XRP | DOWN | 0.67 | 0.73 | 0.30 |
| 12-18 02:30 | +10 stop | BNB | DOWN | 0.69 | 0.86 | 1.46 |
| 12-18 02:30 | +20 | BNB | DOWN | 0.69 | 0.91 | 1.95 |
| 12-18 02:30 | +15 | BNB | DOWN | 0.69 | 0.86 | 1.46 |
| 12-18 02:30 | +10 | BNB | DOWN | 0.69 | 0.86 | 1.46 |
| 12-18 02:30 | +5 | BNB | DOWN | 0.69 | 0.86 | 1.46 |
| 12-18 02:30 | +10 stop | DOGE | DOWN | 0.67 | 0.79 | 0.92 |
| 12-18 02:30 | +20 | DOGE | DOWN | 0.67 | 0.87 | 1.76 |
| 12-18 02:30 | +15 | DOGE | DOWN | 0.67 | 0.82 | 1.23 |
| 12-18 02:30 | +10 | DOGE | DOWN | 0.68 | 0.79 | 0.86 |
| 12-18 02:30 | +5 | DOGE | DOWN | 0.68 | 0.79 | 0.86 |
| 12-18 02:30 | +10 stop | SOL | DOWN | 0.66 | 0.81 | 1.23 |
| 12-18 02:30 | +20 | SOL | DOWN | 0.66 | 0.86 | 1.75 |
| 12-18 02:30 | +15 | SOL | DOWN | 0.66 | 0.81 | 1.23 |
| 12-18 02:30 | +10 | SOL | DOWN | 0.66 | 0.81 | 1.23 |
| 12-18 02:30 | +5 | SOL | DOWN | 0.66 | 0.71 | 0.19 |
| 12-18 02:30 | +10 stop | ZEC | DOWN | 0.70 | 0.84 | 1.15 |
| 12-18 02:30 | +20 | ZEC | DOWN | 0.70 | 0.91 | 1.93 |
| 12-18 02:30 | +15 | ZEC | DOWN | 0.70 | 0.85 | 1.26 |
| 12-18 02:30 | +10 | ZEC | DOWN | 0.71 | 0.84 | 1.05 |
| 12-18 02:30 | +5 | ZEC | DOWN | 0.71 | 0.79 | 0.53 |
| 12-18 02:30 | +10 stop | ETH | DOWN | 0.71 | 0.82 | 0.84 |
| 12-18 02:30 | +20 | ETH | DOWN | 0.71 | 0.94 | 2.07 |
| 12-18 02:30 | +15 | ETH | DOWN | 0.71 | 0.94 | 2.07 |
| 12-18 02:30 | +10 | ETH | DOWN | 0.71 | 0.82 | 0.84 |
