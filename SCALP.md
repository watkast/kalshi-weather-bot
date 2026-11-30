# Range-Scalp Bot

*Updated Mon Nov 30 17:30 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 76750 | 66922 | 9828 (172) | 6 | $-20959.72 | -4.3% |
| **+10¢** | 57142 | 45659 | 11483 (219) | 7 | $-19650.32 | -5.5% |
| **+15¢** | 47850 | 35489 | 12361 (279) | 8 | $-17666.46 | -5.9% |
| **+20¢** | 42578 | 29576 | 13002 (348) | 8 | $-15978.02 | -6.0% |
| **+10¢ (15¢ stop)** | 93512 | 93283 | 229 (138) | 0 | $-34808.78 | -6.0% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-30 17:28 | +10 stop | ETH | UP | 0.70 | 0.96 | 2.42 |
| 11-30 17:28 | +15 | ETH | UP | 0.70 | 0.96 | 2.42 |
| 11-30 17:28 | +5 | ETH | UP | 0.70 | 0.75 | 0.21 |
| 11-30 17:26 | +10 stop | ETH | DOWN | 0.70 | 0.52 | -2.13 |
| 11-30 17:25 | +20 | ETH | UP | 0.59 | 0.96 | 3.50 |
| 11-30 17:25 | +15 | ETH | UP | 0.59 | 0.74 | 1.19 |
| 11-30 17:25 | +10 stop | ETH | UP | 0.63 | 0.36 | -3.04 |
| 11-30 17:25 | +10 | ETH | UP | 0.65 | 0.75 | 0.70 |
| 11-30 17:25 | +10 stop | SOL | UP | 0.56 | 0.27 | -3.22 |
| 11-30 17:25 | +10 stop | ZEC | DOWN | 0.53 | 0.69 | 1.27 |
| 11-30 17:25 | +5 | ETH | UP | 0.65 | 0.74 | 0.60 |
| 11-30 17:24 | +5 | DOGE | UP | 0.62 | open |  |
| 11-30 17:23 | +10 stop | XRP | DOWN | 0.71 | 0.91 | 1.80 |
| 11-30 17:23 | +10 | XRP | DOWN | 0.71 | 0.91 | 1.80 |
| 11-30 17:23 | +5 | XRP | DOWN | 0.71 | 0.79 | 0.53 |
| 11-30 17:23 | +10 stop | BNB | DOWN | 0.62 | 0.74 | 0.89 |
| 11-30 17:23 | +10 stop | ETH | UP | 0.48 | 0.63 | 1.15 |
| 11-30 17:23 | +20 | ETH | UP | 0.48 | 0.68 | 1.66 |
| 11-30 17:23 | +15 | ETH | UP | 0.49 | 0.68 | 1.56 |
| 11-30 17:23 | +10 | ETH | UP | 0.49 | 0.63 | 1.05 |
| 11-30 17:23 | +5 | ETH | UP | 0.49 | 0.56 | 0.34 |
| 11-30 17:23 | +10 stop | BTC | DOWN | 0.69 | 0.79 | 0.73 |
| 11-30 17:23 | +10 stop | DOGE | UP | 0.59 | 0.29 | -3.32 |
| 11-30 17:23 | +15 | DOGE | UP | 0.59 | open |  |
| 11-30 17:23 | +10 | DOGE | UP | 0.59 | open |  |
| 11-30 17:23 | +5 | DOGE | UP | 0.59 | 0.64 | 0.16 |
| 11-30 17:23 | +10 stop | ZEC | UP | 0.61 | 0.31 | -3.32 |
| 11-30 17:23 | +20 | ZEC | UP | 0.61 | open |  |
| 11-30 17:23 | +15 | ZEC | UP | 0.61 | open |  |
| 11-30 17:23 | +10 | ZEC | UP | 0.61 | open |  |
| 11-30 17:23 | +5 | ZEC | UP | 0.61 | open |  |
| 11-30 17:22 | +10 stop | SOL | UP | 0.61 | 0.46 | -1.85 |
| 11-30 17:22 | +20 | SOL | UP | 0.61 | open |  |
| 11-30 17:22 | +15 | SOL | UP | 0.61 | open |  |
| 11-30 17:22 | +10 | SOL | UP | 0.61 | open |  |
| 11-30 17:22 | +5 | SOL | UP | 0.62 | open |  |
| 11-30 17:22 | +10 stop | XRP | UP | 0.57 | 0.67 | 0.66 |
| 11-30 17:22 | +20 | XRP | UP | 0.57 | open |  |
| 11-30 17:22 | +15 | XRP | UP | 0.57 | open |  |
| 11-30 17:22 | +10 | XRP | UP | 0.57 | 0.67 | 0.66 |
