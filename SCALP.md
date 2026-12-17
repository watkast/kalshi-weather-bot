# Range-Scalp Bot

*Updated Thu Dec 17 20:19 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 88825 | 77462 | 11363 (229) | 2 | $-24000.35 | -4.3% |
| **+10¢** | 65894 | 52610 | 13284 (285) | 4 | $-22568.99 | -5.5% |
| **+15¢** | 55160 | 40868 | 14292 (362) | 4 | $-20263.47 | -5.9% |
| **+20¢** | 49091 | 34062 | 15029 (443) | 6 | $-18247.25 | -5.9% |
| **+10¢ (15¢ stop)** | 107522 | 107218 | 304 (185) | 2 | $-39135.32 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 20:18 | +10 stop | HYPE | DOWN | 0.62 | open |  |
| 12-17 20:18 | +5 | HYPE | DOWN | 0.62 | 0.67 | 0.17 |
| 12-17 20:18 | +5 | NEAR | DOWN | 0.53 | 0.61 | 0.45 |
| 12-17 20:18 | +10 stop | ETH | UP | 0.57 | 0.35 | -2.54 |
| 12-17 20:18 | +20 | ETH | UP | 0.57 | open |  |
| 12-17 20:18 | +15 | ETH | UP | 0.57 | open |  |
| 12-17 20:18 | +10 | ETH | UP | 0.57 | open |  |
| 12-17 20:18 | +5 | ETH | UP | 0.57 | open |  |
| 12-17 20:16 | +10 stop | ZEC | UP | 0.62 | open |  |
| 12-17 20:16 | +20 | ZEC | UP | 0.62 | open |  |
| 12-17 20:16 | +15 | ZEC | UP | 0.62 | open |  |
| 12-17 20:16 | +10 | ZEC | UP | 0.62 | open |  |
| 12-17 20:16 | +5 | ZEC | UP | 0.62 | open |  |
| 12-17 20:16 | +10 stop | NEAR | DOWN | 0.56 | 0.40 | -1.95 |
| 12-17 20:16 | +20 | NEAR | DOWN | 0.55 | open |  |
| 12-17 20:16 | +15 | NEAR | DOWN | 0.55 | open |  |
| 12-17 20:16 | +10 | NEAR | DOWN | 0.55 | open |  |
| 12-17 20:16 | +5 | NEAR | DOWN | 0.55 | 0.64 | 0.55 |
| 12-17 20:15 | +10 stop | XRP | UP | 0.65 | 0.75 | 0.70 |
| 12-17 20:15 | +20 | XRP | UP | 0.65 | 0.85 | 1.75 |
| 12-17 20:15 | +15 | XRP | UP | 0.65 | 0.85 | 1.75 |
| 12-17 20:15 | +10 | XRP | UP | 0.65 | 0.75 | 0.70 |
| 12-17 20:15 | +5 | XRP | UP | 0.65 | 0.71 | 0.29 |
| 12-17 20:15 | +10 stop | SOL | UP | 0.61 | 0.74 | 0.99 |
| 12-17 20:15 | +20 | SOL | UP | 0.61 | open |  |
| 12-17 20:15 | +15 | SOL | UP | 0.61 | 0.79 | 1.51 |
| 12-17 20:15 | +10 | SOL | UP | 0.61 | 0.74 | 0.99 |
| 12-17 20:15 | +5 | SOL | UP | 0.61 | 0.68 | 0.37 |
| 12-17 20:15 | +10 stop | HYPE | DOWN | 0.63 | 0.48 | -1.85 |
| 12-17 20:15 | +20 | HYPE | DOWN | 0.63 | open |  |
| 12-17 20:15 | +15 | HYPE | DOWN | 0.63 | open |  |
| 12-17 20:15 | +10 | HYPE | DOWN | 0.62 | open |  |
| 12-17 20:15 | +5 | HYPE | DOWN | 0.62 | 0.70 | 0.48 |
| 12-17 20:15 | +10 stop | BNB | UP | 0.71 | 0.81 | 0.78 |
| 12-17 20:15 | +20 | BNB | UP | 0.71 | open |  |
| 12-17 20:15 | +15 | BNB | UP | 0.71 | 0.89 | 1.62 |
| 12-17 20:15 | +10 | BNB | UP | 0.71 | 0.81 | 0.78 |
| 12-17 20:15 | +5 | BNB | UP | 0.71 | 0.76 | 0.26 |
| 12-17 20:13 | +5 | HYPE | DOWN | 0.58 | yes | -5.98 |
| 12-17 20:13 | +10 stop | HYPE | DOWN | 0.55 | 0.08 | -4.94 |
