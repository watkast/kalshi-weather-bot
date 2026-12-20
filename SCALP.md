# Range-Scalp Bot

*Updated Sun Dec 20 13:38 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 93219 | 81304 | 11915 (246) | 6 | $-25068.80 | -4.3% |
| **+10¢** | 69106 | 55165 | 13941 (303) | 7 | $-23699.26 | -5.5% |
| **+15¢** | 57843 | 42840 | 15003 (385) | 7 | $-21292.27 | -5.9% |
| **+20¢** | 51451 | 35679 | 15772 (470) | 7 | $-19179.85 | -5.9% |
| **+10¢ (15¢ stop)** | 112695 | 112368 | 327 (197) | 4 | $-40795.21 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 13:37 | +10 stop | XRP | UP | 0.68 | open |  |
| 12-20 13:37 | +20 | XRP | UP | 0.68 | open |  |
| 12-20 13:37 | +15 | XRP | UP | 0.68 | open |  |
| 12-20 13:37 | +10 | XRP | UP | 0.68 | open |  |
| 12-20 13:37 | +5 | XRP | UP | 0.68 | open |  |
| 12-20 13:36 | +10 stop | SOL | UP | 0.66 | 0.51 | -1.84 |
| 12-20 13:36 | +20 | SOL | UP | 0.66 | open |  |
| 12-20 13:36 | +15 | SOL | UP | 0.66 | open |  |
| 12-20 13:36 | +10 | SOL | UP | 0.66 | open |  |
| 12-20 13:36 | +5 | SOL | UP | 0.66 | open |  |
| 12-20 13:36 | +10 stop | ETH | DOWN | 0.67 | open |  |
| 12-20 13:35 | +10 stop | HYPE | UP | 0.69 | 0.52 | -2.03 |
| 12-20 13:35 | +10 stop | BTC | UP | 0.68 | open |  |
| 12-20 13:34 | +10 stop | BNB | UP | 0.70 | open |  |
| 12-20 13:33 | +10 stop | ZEC | UP | 0.58 | 0.70 | 0.87 |
| 12-20 13:33 | +5 | DOGE | DOWN | 0.64 | 0.70 | 0.28 |
| 12-20 13:33 | +10 stop | HYPE | DOWN | 0.69 | 0.52 | -2.03 |
| 12-20 13:32 | +10 stop | NEAR | UP | 0.69 | 0.83 | 1.15 |
| 12-20 13:32 | +10 stop | XRP | UP | 0.64 | 0.74 | 0.69 |
| 12-20 13:32 | +20 | XRP | UP | 0.64 | 0.84 | 1.73 |
| 12-20 13:32 | +15 | XRP | UP | 0.64 | 0.82 | 1.52 |
| 12-20 13:32 | +10 | XRP | UP | 0.64 | 0.74 | 0.69 |
| 12-20 13:32 | +5 | XRP | UP | 0.65 | 0.71 | 0.29 |
| 12-20 13:32 | +10 stop | ZEC | DOWN | 0.53 | 0.33 | -2.34 |
| 12-20 13:31 | +10 stop | BNB | DOWN | 0.59 | 0.44 | -1.85 |
| 12-20 13:31 | +20 | BNB | DOWN | 0.59 | open |  |
| 12-20 13:31 | +15 | BNB | DOWN | 0.59 | open |  |
| 12-20 13:31 | +10 | BNB | DOWN | 0.59 | open |  |
| 12-20 13:31 | +5 | BNB | DOWN | 0.59 | open |  |
| 12-20 13:31 | +10 stop | NEAR | DOWN | 0.58 | 0.40 | -2.15 |
| 12-20 13:31 | +20 | NEAR | DOWN | 0.58 | open |  |
| 12-20 13:31 | +15 | NEAR | DOWN | 0.58 | open |  |
| 12-20 13:31 | +10 | NEAR | DOWN | 0.59 | open |  |
| 12-20 13:31 | +5 | NEAR | DOWN | 0.59 | open |  |
| 12-20 13:31 | +10 stop | DOGE | DOWN | 0.55 | 0.68 | 0.96 |
| 12-20 13:31 | +20 | DOGE | DOWN | 0.55 | 0.81 | 2.31 |
| 12-20 13:31 | +15 | DOGE | DOWN | 0.56 | 0.81 | 2.21 |
| 12-20 13:31 | +10 | DOGE | DOWN | 0.56 | 0.68 | 0.86 |
| 12-20 13:31 | +5 | DOGE | DOWN | 0.56 | 0.62 | 0.25 |
| 12-20 13:31 | +10 stop | BTC | DOWN | 0.62 | 0.36 | -2.94 |
