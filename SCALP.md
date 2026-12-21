# Range-Scalp Bot

*Updated Mon Dec 21 16:30 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 94827 | 82712 | 12115 (248) | 0 | $-25482.98 | -4.3% |
| **+10¢** | 70250 | 56078 | 14172 (304) | 1 | $-24130.07 | -5.5% |
| **+15¢** | 58783 | 43541 | 15242 (386) | 1 | $-21626.42 | -5.9% |
| **+20¢** | 52288 | 36263 | 16025 (473) | 2 | $-19459.37 | -5.9% |
| **+10¢ (15¢ stop)** | 114553 | 114225 | 328 (198) | 0 | $-41429.70 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-21 16:26 | +10 stop | ETH | DOWN | 0.63 | 0.73 | 0.69 |
| 12-21 16:25 | +10 stop | DOGE | DOWN | 0.51 | 0.61 | 0.65 |
| 12-21 16:25 | +10 stop | ETH | DOWN | 0.46 | 0.57 | 0.74 |
| 12-21 16:25 | +5 | DOGE | DOWN | 0.53 | 0.61 | 0.45 |
| 12-21 16:24 | +10 stop | DOGE | UP | 0.62 | 0.42 | -2.35 |
| 12-21 16:24 | +20 | DOGE | UP | 0.62 | open |  |
| 12-21 16:24 | +15 | DOGE | UP | 0.62 | open |  |
| 12-21 16:24 | +10 | DOGE | UP | 0.62 | open |  |
| 12-21 16:24 | +5 | DOGE | UP | 0.62 | 0.69 | 0.38 |
| 12-21 16:24 | +10 stop | ETH | UP | 0.65 | 0.49 | -1.94 |
| 12-21 16:24 | +20 | ETH | UP | 0.64 | 0.89 | 2.26 |
| 12-21 16:24 | +15 | ETH | UP | 0.62 | 0.89 | 2.46 |
| 12-21 16:24 | +10 | ETH | UP | 0.58 | 0.73 | 1.18 |
| 12-21 16:24 | +5 | ETH | UP | 0.58 | 0.63 | 0.15 |
| 12-21 16:24 | +10 stop | ZEC | UP | 0.59 | 0.77 | 1.50 |
| 12-21 16:23 | +10 stop | NEAR | DOWN | 0.57 | 0.72 | 1.22 |
| 12-21 16:23 | +5 | NEAR | DOWN | 0.56 | 0.72 | 1.27 |
| 12-21 16:22 | +5 | BTC | DOWN | 0.54 | 0.68 | 1.06 |
| 12-21 16:22 | +5 | SOL | DOWN | 0.61 | 0.69 | 0.48 |
| 12-21 16:22 | +15 | ZEC | DOWN | 0.64 | 0.83 | 1.63 |
| 12-21 16:21 | +10 stop | ZEC | DOWN | 0.64 | 0.47 | -2.05 |
| 12-21 16:21 | +10 | ZEC | DOWN | 0.64 | 0.83 | 1.63 |
| 12-21 16:21 | +5 | SOL | DOWN | 0.63 | 0.69 | 0.24 |
| 12-21 16:21 | +10 stop | XRP | DOWN | 0.63 | 0.46 | -2.05 |
| 12-21 16:21 | +20 | XRP | DOWN | 0.63 | 0.83 | 1.73 |
| 12-21 16:21 | +15 | XRP | DOWN | 0.63 | 0.83 | 1.73 |
| 12-21 16:21 | +10 | XRP | DOWN | 0.63 | 0.83 | 1.73 |
| 12-21 16:21 | +5 | XRP | DOWN | 0.63 | 0.70 | 0.38 |
| 12-21 16:21 | +5 | ZEC | DOWN | 0.67 | 0.83 | 1.34 |
| 12-21 16:20 | +10 stop | BNB | UP | 0.59 | 0.77 | 1.50 |
| 12-21 16:20 | +20 | BNB | UP | 0.59 | open |  |
| 12-21 16:20 | +15 | BNB | UP | 0.60 | 0.77 | 1.36 |
| 12-21 16:20 | +10 | BNB | UP | 0.61 | 0.77 | 1.31 |
| 12-21 16:20 | +5 | BNB | UP | 0.59 | 0.68 | 0.53 |
| 12-21 16:20 | +5 | BTC | DOWN | 0.65 | 0.70 | 0.19 |
| 12-21 16:20 | +10 stop | NEAR | DOWN | 0.71 | 0.55 | -1.93 |
| 12-21 16:20 | +20 | NEAR | DOWN | 0.71 | 0.93 | 2.00 |
| 12-21 16:20 | +15 | NEAR | DOWN | 0.71 | 0.93 | 2.00 |
| 12-21 16:20 | +10 | NEAR | DOWN | 0.71 | 0.81 | 0.74 |
| 12-21 16:20 | +5 | NEAR | DOWN | 0.71 | 0.78 | 0.42 |
