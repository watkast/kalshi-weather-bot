# Range-Scalp Bot

*Updated Mon Nov 30 01:43 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 76035 | 66301 | 9734 (172) | 0 | $-20730.74 | -4.3% |
| **+10¢** | 56630 | 45270 | 11360 (219) | 2 | $-19326.25 | -5.4% |
| **+15¢** | 47427 | 35200 | 12227 (278) | 2 | $-17311.16 | -5.8% |
| **+20¢** | 42207 | 29344 | 12863 (347) | 2 | $-15620.52 | -5.9% |
| **+10¢ (15¢ stop)** | 92592 | 92368 | 224 (136) | 0 | $-34325.42 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-30 01:34 | +5 | BNB | DOWN | 0.67 | 0.72 | 0.19 |
| 11-30 01:34 | +10 stop | DOGE | DOWN | 0.64 | 0.89 | 2.26 |
| 11-30 01:34 | +5 | DOGE | DOWN | 0.63 | 0.70 | 0.38 |
| 11-30 01:33 | +5 | XRP | DOWN | 0.69 | 0.76 | 0.42 |
| 11-30 01:33 | +5 | ETH | DOWN | 0.66 | 0.74 | 0.50 |
| 11-30 01:33 | +5 | ZEC | DOWN | 0.64 | 0.70 | 0.28 |
| 11-30 01:33 | +5 | DOGE | DOWN | 0.60 | 0.67 | 0.37 |
| 11-30 01:32 | +10 stop | BNB | DOWN | 0.62 | 0.72 | 0.68 |
| 11-30 01:32 | +20 | BNB | DOWN | 0.62 | 0.93 | 2.86 |
| 11-30 01:32 | +15 | BNB | DOWN | 0.62 | 0.93 | 2.86 |
| 11-30 01:32 | +10 | BNB | DOWN | 0.62 | 0.72 | 0.68 |
| 11-30 01:32 | +5 | BNB | DOWN | 0.62 | 0.68 | 0.27 |
| 11-30 01:32 | +10 stop | BTC | DOWN | 0.63 | 0.79 | 1.31 |
| 11-30 01:32 | +20 | BTC | DOWN | 0.63 | 0.84 | 1.83 |
| 11-30 01:32 | +15 | BTC | DOWN | 0.63 | 0.79 | 1.31 |
| 11-30 01:32 | +10 | BTC | DOWN | 0.63 | 0.79 | 1.31 |
| 11-30 01:32 | +5 | BTC | DOWN | 0.63 | 0.71 | 0.48 |
| 11-30 01:32 | +10 stop | SOL | DOWN | 0.58 | 0.70 | 0.87 |
| 11-30 01:32 | +20 | SOL | DOWN | 0.58 | 0.80 | 1.90 |
| 11-30 01:32 | +15 | SOL | DOWN | 0.59 | 0.80 | 1.81 |
| 11-30 01:32 | +10 | SOL | DOWN | 0.59 | 0.70 | 0.78 |
| 11-30 01:32 | +5 | SOL | DOWN | 0.59 | 0.70 | 0.78 |
| 11-30 01:32 | +10 stop | ETH | DOWN | 0.54 | 0.66 | 0.86 |
| 11-30 01:32 | +20 | ETH | DOWN | 0.54 | 0.74 | 1.68 |
| 11-30 01:32 | +15 | ETH | DOWN | 0.54 | 0.70 | 1.27 |
| 11-30 01:32 | +10 | ETH | DOWN | 0.54 | 0.66 | 0.86 |
| 11-30 01:32 | +5 | ETH | DOWN | 0.54 | 0.62 | 0.45 |
| 11-30 01:32 | +10 stop | ZEC | UP | 0.47 | 0.28 | -2.23 |
| 11-30 01:32 | +20 | ZEC | UP | 0.48 | open |  |
| 11-30 01:32 | +15 | ZEC | UP | 0.48 | open |  |
| 11-30 01:32 | +10 | ZEC | UP | 0.48 | open |  |
| 11-30 01:32 | +5 | ZEC | UP | 0.48 | 0.56 | 0.44 |
| 11-30 01:32 | +10 stop | DOGE | UP | 0.47 | 0.32 | -1.84 |
| 11-30 01:32 | +20 | DOGE | UP | 0.46 | open |  |
| 11-30 01:32 | +15 | DOGE | UP | 0.46 | open |  |
| 11-30 01:32 | +10 | DOGE | UP | 0.46 | open |  |
| 11-30 01:32 | +5 | DOGE | UP | 0.45 | 0.55 | 0.64 |
| 11-30 01:31 | +10 stop | NEAR | DOWN | 0.59 | 0.70 | 0.73 |
| 11-30 01:31 | +20 | NEAR | DOWN | 0.60 | 0.83 | 2.03 |
| 11-30 01:31 | +15 | NEAR | DOWN | 0.60 | 0.79 | 1.61 |
