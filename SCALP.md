# Range-Scalp Bot

*Updated Fri Dec 18 06:01 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 89486 | 78036 | 11450 (230) | 1 | $-24193.53 | -4.3% |
| **+10¢** | 66391 | 53003 | 13388 (286) | 2 | $-22770.07 | -5.5% |
| **+15¢** | 55578 | 41174 | 14404 (363) | 3 | $-20466.26 | -5.9% |
| **+20¢** | 49459 | 34318 | 15141 (445) | 3 | $-18379.42 | -5.9% |
| **+10¢ (15¢ stop)** | 108282 | 107977 | 305 (185) | 2 | $-39321.78 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-18 06:01 | +10 stop | ETH | DOWN | 0.48 | 0.59 | 0.75 |
| 12-18 06:01 | +20 | ETH | DOWN | 0.48 | open |  |
| 12-18 06:01 | +15 | ETH | DOWN | 0.48 | open |  |
| 12-18 06:01 | +10 | ETH | DOWN | 0.48 | 0.59 | 0.75 |
| 12-18 06:01 | +5 | ETH | DOWN | 0.48 | 0.59 | 0.75 |
| 12-18 06:01 | +10 stop | SOL | DOWN | 0.48 | open |  |
| 12-18 06:01 | +20 | SOL | DOWN | 0.48 | open |  |
| 12-18 06:01 | +15 | SOL | DOWN | 0.48 | open |  |
| 12-18 06:01 | +10 | SOL | DOWN | 0.48 | open |  |
| 12-18 06:01 | +5 | SOL | DOWN | 0.48 | 0.56 | 0.44 |
| 12-18 06:01 | +10 stop | ZEC | DOWN | 0.56 | open |  |
| 12-18 06:01 | +20 | ZEC | DOWN | 0.56 | open |  |
| 12-18 06:01 | +15 | ZEC | DOWN | 0.56 | open |  |
| 12-18 06:01 | +10 | ZEC | DOWN | 0.56 | open |  |
| 12-18 06:01 | +5 | ZEC | DOWN | 0.60 | open |  |
| 12-18 05:57 | +5 | NEAR | UP | 0.51 | 0.67 | 1.26 |
| 12-18 05:56 | +10 stop | NEAR | UP | 0.58 | 0.74 | 1.29 |
| 12-18 05:56 | +10 | NEAR | UP | 0.57 | 0.67 | 0.66 |
| 12-18 05:56 | +5 | NEAR | UP | 0.57 | 0.64 | 0.35 |
| 12-18 05:56 | +10 stop | HYPE | UP | 0.64 | 0.79 | 1.21 |
| 12-18 05:56 | +20 | HYPE | UP | 0.65 | 0.86 | 1.85 |
| 12-18 05:56 | +5 | HYPE | UP | 0.65 | 0.79 | 1.12 |
| 12-18 05:56 | +10 stop | NEAR | UP | 0.56 | 0.66 | 0.66 |
| 12-18 05:56 | +10 | NEAR | UP | 0.56 | 0.66 | 0.66 |
| 12-18 05:56 | +5 | NEAR | UP | 0.56 | 0.66 | 0.66 |
| 12-18 05:56 | +10 stop | XRP | UP | 0.65 | 0.87 | 1.96 |
| 12-18 05:56 | +15 | XRP | UP | 0.65 | 0.87 | 1.96 |
| 12-18 05:56 | +10 | XRP | UP | 0.65 | 0.87 | 1.96 |
| 12-18 05:56 | +5 | XRP | UP | 0.65 | 0.87 | 1.96 |
| 12-18 05:53 | +5 | NEAR | UP | 0.66 | 0.79 | 1.02 |
| 12-18 05:53 | +10 stop | HYPE | DOWN | 0.56 | 0.35 | -2.48 |
| 12-18 05:53 | +5 | NEAR | UP | 0.58 | 0.64 | 0.25 |
| 12-18 05:53 | +10 stop | BTC | DOWN | 0.60 | 0.79 | 1.61 |
| 12-18 05:52 | +5 | XRP | UP | 0.65 | 0.79 | 1.12 |
| 12-18 05:51 | +10 stop | HYPE | DOWN | 0.56 | 0.67 | 0.76 |
| 12-18 05:51 | +10 stop | BTC | DOWN | 0.65 | 0.75 | 0.70 |
| 12-18 05:51 | +10 stop | XRP | UP | 0.66 | 0.79 | 1.02 |
| 12-18 05:51 | +20 | XRP | UP | 0.67 | 0.87 | 1.76 |
| 12-18 05:51 | +15 | XRP | UP | 0.68 | 0.86 | 1.55 |
| 12-18 05:51 | +10 | XRP | UP | 0.68 | 0.79 | 0.82 |
