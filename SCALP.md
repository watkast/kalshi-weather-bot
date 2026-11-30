# Range-Scalp Bot

*Updated Mon Nov 30 14:56 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 76550 | 66750 | 9800 (172) | 4 | $-20889.74 | -4.3% |
| **+10¢** | 56999 | 45555 | 11444 (219) | 6 | $-19534.32 | -5.5% |
| **+15¢** | 47734 | 35418 | 12316 (279) | 7 | $-17517.70 | -5.8% |
| **+20¢** | 42476 | 29519 | 12957 (348) | 7 | $-15838.94 | -5.9% |
| **+10¢ (15¢ stop)** | 93224 | 92995 | 229 (138) | 0 | $-34595.65 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-30 14:50 | +5 | BNB | DOWN | 0.70 | 0.78 | 0.55 |
| 11-30 14:49 | +10 stop | HYPE | DOWN | 0.61 | 0.73 | 0.89 |
| 11-30 14:49 | +10 stop | BTC | DOWN | 0.66 | 0.79 | 1.02 |
| 11-30 14:49 | +10 stop | SOL | DOWN | 0.69 | 0.79 | 0.73 |
| 11-30 14:49 | +10 | SOL | DOWN | 0.69 | 0.79 | 0.73 |
| 11-30 14:49 | +10 stop | BNB | UP | 0.47 | 0.31 | -1.93 |
| 11-30 14:49 | +20 | BNB | UP | 0.47 | open |  |
| 11-30 14:49 | +15 | BNB | UP | 0.47 | open |  |
| 11-30 14:49 | +10 | BNB | UP | 0.48 | open |  |
| 11-30 14:49 | +5 | BNB | UP | 0.48 | 0.56 | 0.44 |
| 11-30 14:48 | +5 | ZEC | UP | 0.55 | 0.65 | 0.66 |
| 11-30 14:48 | +10 stop | SOL | UP | 0.46 | 0.57 | 0.74 |
| 11-30 14:48 | +15 | SOL | UP | 0.47 | open |  |
| 11-30 14:48 | +10 | SOL | UP | 0.47 | 0.57 | 0.65 |
| 11-30 14:48 | +5 | ETH | UP | 0.47 | 0.55 | 0.44 |
| 11-30 14:48 | +10 stop | DOGE | DOWN | 0.64 | 0.79 | 1.21 |
| 11-30 14:48 | +20 | DOGE | DOWN | 0.64 | 0.87 | 2.05 |
| 11-30 14:48 | +15 | DOGE | DOWN | 0.64 | 0.79 | 1.21 |
| 11-30 14:48 | +10 | DOGE | DOWN | 0.64 | 0.79 | 1.21 |
| 11-30 14:48 | +5 | DOGE | DOWN | 0.64 | 0.71 | 0.38 |
| 11-30 14:48 | +10 stop | BTC | UP | 0.64 | 0.46 | -2.15 |
| 11-30 14:48 | +15 | BTC | UP | 0.64 | open |  |
| 11-30 14:48 | +10 | BTC | UP | 0.64 | open |  |
| 11-30 14:47 | +5 | SOL | UP | 0.67 | open |  |
| 11-30 14:47 | +5 | HYPE | UP | 0.71 | open |  |
| 11-30 14:47 | +10 stop | XRP | UP | 0.64 | 0.49 | -1.85 |
| 11-30 14:47 | +20 | XRP | UP | 0.64 | open |  |
| 11-30 14:47 | +15 | XRP | UP | 0.64 | open |  |
| 11-30 14:47 | +10 | XRP | UP | 0.64 | open |  |
| 11-30 14:47 | +5 | XRP | UP | 0.63 | open |  |
| 11-30 14:47 | +10 stop | ZEC | UP | 0.69 | 0.54 | -1.83 |
| 11-30 14:47 | +20 | ZEC | UP | 0.69 | open |  |
| 11-30 14:47 | +15 | ZEC | UP | 0.69 | open |  |
| 11-30 14:47 | +10 | ZEC | UP | 0.69 | open |  |
| 11-30 14:47 | +5 | ZEC | UP | 0.69 | 0.77 | 0.52 |
| 11-30 14:47 | +10 stop | ETH | UP | 0.66 | 0.49 | -2.04 |
| 11-30 14:47 | +20 | ETH | UP | 0.66 | open |  |
| 11-30 14:47 | +15 | ETH | UP | 0.66 | open |  |
| 11-30 14:47 | +10 | ETH | UP | 0.66 | open |  |
| 11-30 14:47 | +5 | ETH | UP | 0.67 | 0.74 | 0.40 |
