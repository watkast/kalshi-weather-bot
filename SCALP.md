# Range-Scalp Bot

*Updated Mon Dec 07 20:50 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 82073 | 71562 | 10511 (195) | 1 | $-22410.62 | -4.3% |
| **+10¢** | 61000 | 48704 | 12296 (243) | 1 | $-21187.83 | -5.5% |
| **+15¢** | 51083 | 37854 | 13229 (307) | 2 | $-19088.21 | -6.0% |
| **+20¢** | 45459 | 31540 | 13919 (382) | 3 | $-17314.28 | -6.1% |
| **+10¢ (15¢ stop)** | 99678 | 99416 | 262 (156) | 0 | $-36803.51 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-07 20:48 | +10 | BTC | DOWN | 0.71 | 0.82 | 0.84 |
| 12-07 20:48 | +10 stop | ZEC | DOWN | 0.59 | 0.76 | 1.40 |
| 12-07 20:48 | +10 | ZEC | DOWN | 0.59 | 0.76 | 1.40 |
| 12-07 20:47 | +5 | ZEC | DOWN | 0.63 | 0.76 | 1.00 |
| 12-07 20:47 | +5 | BTC | DOWN | 0.64 | 0.73 | 0.59 |
| 12-07 20:47 | +5 | NEAR | DOWN | 0.64 | 0.69 | 0.18 |
| 12-07 20:47 | +5 | HYPE | DOWN | 0.64 | 0.70 | 0.28 |
| 12-07 20:47 | +10 stop | XRP | DOWN | 0.69 | 0.84 | 1.26 |
| 12-07 20:47 | +10 stop | DOGE | DOWN | 0.67 | 0.79 | 0.92 |
| 12-07 20:47 | +20 | DOGE | DOWN | 0.67 | open |  |
| 12-07 20:47 | +15 | DOGE | DOWN | 0.67 | open |  |
| 12-07 20:47 | +10 | DOGE | DOWN | 0.67 | 0.79 | 0.92 |
| 12-07 20:47 | +5 | DOGE | DOWN | 0.67 | 0.72 | 0.19 |
| 12-07 20:47 | +10 stop | SOL | DOWN | 0.63 | 0.75 | 0.89 |
| 12-07 20:47 | +20 | SOL | DOWN | 0.63 | open |  |
| 12-07 20:47 | +15 | SOL | DOWN | 0.63 | 0.78 | 1.20 |
| 12-07 20:47 | +10 | SOL | DOWN | 0.63 | 0.75 | 0.89 |
| 12-07 20:47 | +5 | SOL | DOWN | 0.63 | 0.75 | 0.89 |
| 12-07 20:47 | +5 | ZEC | UP | 0.49 | 0.54 | 0.14 |
| 12-07 20:46 | +10 stop | BNB | DOWN | 0.63 | 0.73 | 0.69 |
| 12-07 20:46 | +20 | BNB | DOWN | 0.63 | 0.84 | 1.83 |
| 12-07 20:46 | +15 | BNB | DOWN | 0.63 | 0.84 | 1.83 |
| 12-07 20:46 | +10 | BNB | DOWN | 0.63 | 0.73 | 0.69 |
| 12-07 20:46 | +5 | BNB | DOWN | 0.63 | 0.73 | 0.69 |
| 12-07 20:46 | +10 stop | ETH | DOWN | 0.63 | 0.75 | 0.89 |
| 12-07 20:46 | +20 | ETH | DOWN | 0.63 | 0.83 | 1.73 |
| 12-07 20:46 | +15 | ETH | DOWN | 0.63 | 0.83 | 1.74 |
| 12-07 20:46 | +10 | ETH | DOWN | 0.64 | 0.75 | 0.79 |
| 12-07 20:46 | +5 | ETH | DOWN | 0.64 | 0.70 | 0.28 |
| 12-07 20:46 | +5 | ZEC | DOWN | 0.43 | 0.59 | 1.25 |
| 12-07 20:46 | +10 stop | NEAR | DOWN | 0.59 | 0.69 | 0.68 |
| 12-07 20:46 | +20 | NEAR | DOWN | 0.59 | 0.82 | 2.02 |
| 12-07 20:46 | +15 | NEAR | DOWN | 0.59 | 0.82 | 2.02 |
| 12-07 20:46 | +10 | NEAR | DOWN | 0.59 | 0.69 | 0.68 |
| 12-07 20:46 | +5 | NEAR | DOWN | 0.59 | 0.68 | 0.57 |
| 12-07 20:46 | +10 stop | HYPE | DOWN | 0.56 | 0.68 | 0.86 |
| 12-07 20:46 | +20 | HYPE | DOWN | 0.55 | 0.77 | 1.89 |
| 12-07 20:46 | +15 | HYPE | DOWN | 0.55 | 0.70 | 1.17 |
| 12-07 20:46 | +10 | HYPE | DOWN | 0.55 | 0.68 | 0.96 |
| 12-07 20:46 | +5 | HYPE | DOWN | 0.55 | 0.61 | 0.25 |
