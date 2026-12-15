# Range-Scalp Bot

*Updated Tue Dec 15 11:07 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 86710 | 75626 | 11084 (217) | 3 | $-23448.86 | -4.3% |
| **+10¢** | 64376 | 51410 | 12966 (271) | 3 | $-22082.03 | -5.5% |
| **+15¢** | 53888 | 39924 | 13964 (343) | 3 | $-19970.23 | -5.9% |
| **+20¢** | 47952 | 33262 | 14690 (422) | 3 | $-18057.28 | -6.0% |
| **+10¢ (15¢ stop)** | 105080 | 104792 | 288 (175) | 2 | $-38380.14 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-15 11:06 | +10 stop | ZEC | UP | 0.62 | 0.47 | -1.85 |
| 12-15 11:06 | +20 | ZEC | UP | 0.62 | open |  |
| 12-15 11:06 | +15 | ZEC | UP | 0.63 | open |  |
| 12-15 11:06 | +10 | ZEC | UP | 0.63 | open |  |
| 12-15 11:06 | +5 | ZEC | UP | 0.63 | open |  |
| 12-15 11:06 | +10 stop | SOL | UP | 0.70 | open |  |
| 12-15 11:06 | +20 | SOL | UP | 0.71 | open |  |
| 12-15 11:06 | +15 | SOL | UP | 0.71 | open |  |
| 12-15 11:06 | +10 | SOL | UP | 0.71 | open |  |
| 12-15 11:06 | +5 | SOL | UP | 0.71 | open |  |
| 12-15 11:05 | +5 | ETH | UP | 0.68 | open |  |
| 12-15 11:04 | +5 | ETH | UP | 0.59 | 0.67 | 0.47 |
| 12-15 11:02 | +10 stop | ETH | UP | 0.65 | open |  |
| 12-15 11:02 | +20 | ETH | UP | 0.65 | open |  |
| 12-15 11:02 | +15 | ETH | UP | 0.65 | open |  |
| 12-15 11:02 | +10 | ETH | UP | 0.65 | open |  |
| 12-15 11:02 | +5 | ETH | UP | 0.65 | 0.70 | 0.19 |
| 12-15 10:56 | +10 stop | NEAR | UP | 0.56 | 0.71 | 1.17 |
| 12-15 10:56 | +20 | NEAR | UP | 0.56 | 0.86 | 2.73 |
| 12-15 10:56 | +15 | NEAR | UP | 0.56 | 0.71 | 1.17 |
| 12-15 10:55 | +10 stop | BTC | UP | 0.62 | 0.35 | -3.03 |
| 12-15 10:55 | +5 | SOL | UP | 0.63 | 0.68 | 0.18 |
| 12-15 10:55 | +15 | NEAR | UP | 0.46 | 0.62 | 1.25 |
| 12-15 10:54 | +10 stop | SOL | UP | 0.55 | 0.68 | 0.96 |
| 12-15 10:54 | +20 | SOL | UP | 0.55 | 0.81 | 2.31 |
| 12-15 10:54 | +15 | SOL | UP | 0.55 | 0.72 | 1.37 |
| 12-15 10:54 | +10 | SOL | UP | 0.55 | 0.68 | 0.96 |
| 12-15 10:54 | +5 | SOL | UP | 0.55 | 0.60 | 0.15 |
| 12-15 10:54 | +10 stop | HYPE | DOWN | 0.59 | 0.74 | 1.19 |
| 12-15 10:54 | +20 | HYPE | DOWN | 0.59 | 0.91 | 2.94 |
| 12-15 10:54 | +15 | HYPE | DOWN | 0.59 | 0.74 | 1.19 |
| 12-15 10:54 | +10 | HYPE | DOWN | 0.59 | 0.74 | 1.19 |
| 12-15 10:54 | +5 | HYPE | DOWN | 0.59 | 0.64 | 0.16 |
| 12-15 10:54 | +10 stop | BTC | UP | 0.55 | 0.65 | 0.66 |
| 12-15 10:54 | +10 stop | NEAR | DOWN | 0.54 | 0.36 | -2.15 |
| 12-15 10:54 | +10 | NEAR | DOWN | 0.54 | 0.84 | 2.72 |
| 12-15 10:54 | +5 | NEAR | DOWN | 0.55 | 0.84 | 2.62 |
| 12-15 10:54 | +10 stop | ZEC | DOWN | 0.67 | 0.79 | 0.93 |
| 12-15 10:54 | +15 | ZEC | DOWN | 0.66 | 0.86 | 1.75 |
| 12-15 10:54 | +10 | ZEC | DOWN | 0.66 | 0.79 | 1.02 |
