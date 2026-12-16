# Range-Scalp Bot

*Updated Wed Dec 16 21:13 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 87726 | 76492 | 11234 (224) | 2 | $-23795.57 | -4.3% |
| **+10¢** | 65112 | 51983 | 13129 (279) | 2 | $-22365.91 | -5.5% |
| **+15¢** | 54501 | 40368 | 14133 (353) | 2 | $-20181.31 | -5.9% |
| **+20¢** | 48507 | 33640 | 14867 (433) | 3 | $-18228.04 | -6.0% |
| **+10¢ (15¢ stop)** | 106243 | 105943 | 300 (182) | 0 | $-38794.58 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-16 21:11 | +10 stop | BTC | UP | 0.51 | 0.65 | 1.06 |
| 12-16 21:11 | +10 | BTC | UP | 0.53 | 0.65 | 0.86 |
| 12-16 21:11 | +5 | BTC | UP | 0.46 | 0.57 | 0.74 |
| 12-16 21:10 | +10 stop | BTC | UP | 0.52 | 0.66 | 1.06 |
| 12-16 21:10 | +15 | BTC | UP | 0.52 | 0.96 | 4.21 |
| 12-16 21:10 | +10 | BTC | UP | 0.52 | 0.66 | 1.06 |
| 12-16 21:10 | +5 | BTC | UP | 0.52 | 0.57 | 0.14 |
| 12-16 21:09 | +10 stop | SOL | DOWN | 0.65 | 0.79 | 1.12 |
| 12-16 21:09 | +20 | SOL | DOWN | 0.65 | 0.89 | 2.17 |
| 12-16 21:09 | +15 | SOL | DOWN | 0.65 | 0.89 | 2.17 |
| 12-16 21:09 | +10 | SOL | DOWN | 0.65 | 0.79 | 1.12 |
| 12-16 21:09 | +5 | SOL | DOWN | 0.65 | 0.73 | 0.50 |
| 12-16 21:09 | +10 stop | ZEC | DOWN | 0.64 | 0.80 | 1.31 |
| 12-16 21:08 | +10 stop | ETH | DOWN | 0.67 | 0.78 | 0.82 |
| 12-16 21:08 | +10 | ETH | DOWN | 0.67 | 0.78 | 0.82 |
| 12-16 21:08 | +5 | ETH | DOWN | 0.66 | 0.76 | 0.71 |
| 12-16 21:08 | +15 | BNB | DOWN | 0.63 | 0.86 | 2.04 |
| 12-16 21:08 | +10 | BNB | DOWN | 0.63 | 0.74 | 0.79 |
| 12-16 21:08 | +5 | BNB | DOWN | 0.58 | 0.65 | 0.36 |
| 12-16 21:07 | +10 stop | NEAR | DOWN | 0.52 | 0.73 | 1.78 |
| 12-16 21:07 | +10 stop | ZEC | DOWN | 0.63 | 0.48 | -1.85 |
| 12-16 21:06 | +10 stop | BNB | DOWN | 0.71 | 0.86 | 1.26 |
| 12-16 21:06 | +10 stop | NEAR | UP | 0.60 | 0.44 | -1.95 |
| 12-16 21:06 | +20 | NEAR | UP | 0.60 | open |  |
| 12-16 21:06 | +15 | NEAR | UP | 0.60 | open |  |
| 12-16 21:06 | +10 | NEAR | UP | 0.60 | open |  |
| 12-16 21:06 | +5 | NEAR | UP | 0.60 | open |  |
| 12-16 21:05 | +5 | ETH | DOWN | 0.56 | 0.72 | 1.28 |
| 12-16 21:05 | +10 stop | SOL | DOWN | 0.62 | 0.74 | 0.89 |
| 12-16 21:05 | +5 | SOL | DOWN | 0.58 | 0.70 | 0.87 |
| 12-16 21:05 | +10 stop | BTC | DOWN | 0.63 | 0.77 | 1.10 |
| 12-16 21:05 | +5 | ETH | DOWN | 0.58 | 0.63 | 0.16 |
| 12-16 21:04 | +10 stop | DOGE | DOWN | 0.64 | 0.77 | 1.03 |
| 12-16 21:04 | +5 | SOL | UP | 0.54 | 0.60 | 0.25 |
| 12-16 21:04 | +10 stop | BNB | UP | 0.61 | 0.45 | -1.93 |
| 12-16 21:04 | +10 stop | SOL | UP | 0.57 | 0.41 | -1.95 |
| 12-16 21:04 | +5 | SOL | UP | 0.57 | 0.66 | 0.56 |
| 12-16 21:04 | +10 stop | BTC | UP | 0.50 | 0.34 | -1.94 |
| 12-16 21:03 | +10 stop | ZEC | UP | 0.71 | 0.46 | -2.83 |
| 12-16 21:03 | +20 | ZEC | UP | 0.71 | open |  |
