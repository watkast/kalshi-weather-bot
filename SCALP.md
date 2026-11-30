# Range-Scalp Bot

*Updated Mon Nov 30 14:26 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 76526 | 66733 | 9793 (172) | 8 | $-20852.66 | -4.3% |
| **+10¢** | 56983 | 45546 | 11437 (219) | 8 | $-19498.86 | -5.4% |
| **+15¢** | 47720 | 35411 | 12309 (279) | 8 | $-17480.62 | -5.8% |
| **+20¢** | 42464 | 29514 | 12950 (348) | 8 | $-15804.41 | -5.9% |
| **+10¢ (15¢ stop)** | 93206 | 92977 | 229 (138) | 0 | $-34595.92 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-30 14:24 | +10 stop | BTC | UP | 0.68 | 0.84 | 1.34 |
| 11-30 14:21 | +10 stop | XRP | UP | 0.61 | 0.77 | 1.30 |
| 11-30 14:20 | +10 stop | HYPE | DOWN | 0.56 | 0.38 | -2.20 |
| 11-30 14:20 | +10 stop | NEAR | UP | 0.63 | 0.73 | 0.69 |
| 11-30 14:20 | +10 stop | BTC | UP | 0.60 | 0.71 | 0.78 |
| 11-30 14:20 | +10 stop | ETH | UP | 0.65 | 0.76 | 0.81 |
| 11-30 14:20 | +10 stop | ZEC | UP | 0.71 | 0.82 | 0.84 |
| 11-30 14:20 | +20 | ZEC | UP | 0.71 | 0.91 | 1.80 |
| 11-30 14:20 | +15 | ZEC | UP | 0.71 | 0.88 | 1.47 |
| 11-30 14:20 | +10 | ZEC | UP | 0.70 | 0.82 | 0.94 |
| 11-30 14:20 | +5 | ZEC | UP | 0.68 | 0.73 | 0.20 |
| 11-30 14:19 | +10 stop | SOL | UP | 0.70 | 0.82 | 0.94 |
| 11-30 14:19 | +10 stop | DOGE | UP | 0.69 | 0.79 | 0.73 |
| 11-30 14:19 | +10 stop | HYPE | DOWN | 0.66 | 0.41 | -2.83 |
| 11-30 14:19 | +20 | HYPE | DOWN | 0.66 | open |  |
| 11-30 14:19 | +15 | HYPE | DOWN | 0.66 | open |  |
| 11-30 14:19 | +10 | HYPE | DOWN | 0.66 | open |  |
| 11-30 14:19 | +5 | HYPE | DOWN | 0.66 | open |  |
| 11-30 14:17 | +10 stop | BTC | DOWN | 0.65 | 0.45 | -2.34 |
| 11-30 14:17 | +20 | BTC | DOWN | 0.65 | open |  |
| 11-30 14:17 | +15 | BTC | DOWN | 0.65 | open |  |
| 11-30 14:17 | +10 | BTC | DOWN | 0.65 | open |  |
| 11-30 14:17 | +5 | BTC | DOWN | 0.65 | open |  |
| 11-30 14:17 | +5 | XRP | DOWN | 0.70 | open |  |
| 11-30 14:17 | +10 stop | BNB | DOWN | 0.63 | 0.48 | -1.87 |
| 11-30 14:17 | +20 | BNB | DOWN | 0.64 | open |  |
| 11-30 14:17 | +15 | BNB | DOWN | 0.64 | open |  |
| 11-30 14:17 | +10 | BNB | DOWN | 0.61 | open |  |
| 11-30 14:17 | +5 | BNB | DOWN | 0.61 | open |  |
| 11-30 14:17 | +10 stop | DOGE | DOWN | 0.64 | 0.43 | -2.45 |
| 11-30 14:17 | +20 | DOGE | DOWN | 0.64 | open |  |
| 11-30 14:17 | +15 | DOGE | DOWN | 0.64 | open |  |
| 11-30 14:17 | +10 | DOGE | DOWN | 0.64 | open |  |
| 11-30 14:17 | +5 | DOGE | DOWN | 0.64 | open |  |
| 11-30 14:16 | +10 stop | ETH | DOWN | 0.67 | 0.52 | -1.84 |
| 11-30 14:16 | +20 | ETH | DOWN | 0.67 | open |  |
| 11-30 14:16 | +15 | ETH | DOWN | 0.67 | open |  |
| 11-30 14:16 | +10 | ETH | DOWN | 0.67 | open |  |
| 11-30 14:16 | +5 | ETH | DOWN | 0.67 | open |  |
| 11-30 14:16 | +5 | SOL | DOWN | 0.60 | open |  |
