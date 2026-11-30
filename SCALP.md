# Range-Scalp Bot

*Updated Mon Nov 30 14:46 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 76539 | 66739 | 9800 (172) | 2 | $-20895.63 | -4.3% |
| **+10¢** | 56992 | 45548 | 11444 (219) | 4 | $-19541.55 | -5.5% |
| **+15¢** | 47729 | 35413 | 12316 (279) | 4 | $-17523.86 | -5.9% |
| **+20¢** | 42473 | 29516 | 12957 (348) | 4 | $-15844.79 | -5.9% |
| **+10¢ (15¢ stop)** | 93209 | 92980 | 229 (138) | 4 | $-34592.58 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-30 14:46 | +5 | BTC | UP | 0.59 | 0.64 | 0.16 |
| 11-30 14:46 | +5 | BNB | UP | 0.63 | open |  |
| 11-30 14:46 | +10 stop | SOL | UP | 0.56 | open |  |
| 11-30 14:46 | +20 | SOL | UP | 0.56 | open |  |
| 11-30 14:46 | +15 | SOL | UP | 0.56 | open |  |
| 11-30 14:46 | +10 | SOL | UP | 0.56 | open |  |
| 11-30 14:46 | +5 | SOL | UP | 0.56 | open |  |
| 11-30 14:45 | +10 stop | NEAR | DOWN | 0.52 | open |  |
| 11-30 14:45 | +20 | NEAR | DOWN | 0.52 | open |  |
| 11-30 14:45 | +15 | NEAR | DOWN | 0.52 | open |  |
| 11-30 14:45 | +10 | NEAR | DOWN | 0.52 | open |  |
| 11-30 14:45 | +5 | NEAR | DOWN | 0.52 | 0.59 | 0.35 |
| 11-30 14:45 | +10 stop | BTC | UP | 0.57 | open |  |
| 11-30 14:45 | +20 | BTC | UP | 0.57 | open |  |
| 11-30 14:45 | +15 | BTC | UP | 0.56 | open |  |
| 11-30 14:45 | +10 | BTC | UP | 0.56 | open |  |
| 11-30 14:45 | +5 | BTC | UP | 0.57 | 0.65 | 0.46 |
| 11-30 14:45 | +10 stop | BNB | UP | 0.61 | open |  |
| 11-30 14:45 | +20 | BNB | UP | 0.61 | open |  |
| 11-30 14:45 | +15 | BNB | UP | 0.60 | open |  |
| 11-30 14:45 | +10 | BNB | UP | 0.60 | open |  |
| 11-30 14:45 | +5 | BNB | UP | 0.60 | 0.66 | 0.27 |
| 11-30 14:40 | +10 stop | ZEC | UP | 0.68 | 0.84 | 1.34 |
| 11-30 14:40 | +20 | ZEC | UP | 0.70 | 0.98 | 2.63 |
| 11-30 14:40 | +15 | ZEC | UP | 0.69 | 0.84 | 1.26 |
| 11-30 14:40 | +10 | ZEC | UP | 0.68 | 0.84 | 1.34 |
| 11-30 14:40 | +5 | ZEC | UP | 0.68 | 0.75 | 0.40 |
| 11-30 14:27 | +10 stop | BTC | UP | 0.54 | 0.64 | 0.65 |
| 11-30 14:26 | +10 stop | XRP | UP | 0.39 | 0.56 | 1.35 |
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
