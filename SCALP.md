# Range-Scalp Bot

*Updated Fri Dec 18 16:23 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 90162 | 78651 | 11511 (233) | 2 | $-24196.97 | -4.3% |
| **+10¢** | 66876 | 53416 | 13460 (289) | 4 | $-22728.38 | -5.4% |
| **+15¢** | 55990 | 41510 | 14480 (366) | 5 | $-20368.29 | -5.8% |
| **+20¢** | 49818 | 34592 | 15226 (449) | 5 | $-18285.08 | -5.9% |
| **+10¢ (15¢ stop)** | 109065 | 108758 | 307 (187) | 1 | $-39529.48 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-18 16:22 | +5 | XRP | UP | 0.67 | 0.75 | 0.50 |
| 12-18 16:22 | +10 stop | DOGE | UP | 0.68 | 0.79 | 0.82 |
| 12-18 16:22 | +15 | DOGE | UP | 0.68 | open |  |
| 12-18 16:22 | +10 | DOGE | UP | 0.68 | 0.79 | 0.82 |
| 12-18 16:22 | +5 | DOGE | UP | 0.68 | 0.76 | 0.51 |
| 12-18 16:21 | +5 | ETH | UP | 0.61 | 0.66 | 0.17 |
| 12-18 16:20 | +5 | HYPE | UP | 0.64 | open |  |
| 12-18 16:18 | +10 stop | XRP | UP | 0.68 | open |  |
| 12-18 16:18 | +20 | XRP | UP | 0.68 | open |  |
| 12-18 16:18 | +15 | XRP | UP | 0.68 | open |  |
| 12-18 16:18 | +10 | XRP | UP | 0.68 | open |  |
| 12-18 16:18 | +5 | XRP | UP | 0.68 | 0.73 | 0.22 |
| 12-18 16:18 | +10 stop | ETH | UP | 0.69 | 0.53 | -1.93 |
| 12-18 16:18 | +20 | ETH | UP | 0.69 | open |  |
| 12-18 16:18 | +15 | ETH | UP | 0.69 | open |  |
| 12-18 16:18 | +10 | ETH | UP | 0.69 | open |  |
| 12-18 16:18 | +5 | ETH | UP | 0.69 | 0.74 | 0.21 |
| 12-18 16:16 | +10 stop | ZEC | UP | 0.61 | 0.74 | 0.99 |
| 12-18 16:16 | +10 stop | NEAR | UP | 0.69 | 0.79 | 0.73 |
| 12-18 16:16 | +20 | NEAR | UP | 0.69 | 0.89 | 1.78 |
| 12-18 16:16 | +15 | NEAR | UP | 0.67 | 0.86 | 1.65 |
| 12-18 16:16 | +10 | NEAR | UP | 0.68 | 0.79 | 0.82 |
| 12-18 16:16 | +5 | NEAR | UP | 0.69 | 0.76 | 0.42 |
| 12-18 16:16 | +10 stop | HYPE | UP | 0.56 | 0.40 | -1.95 |
| 12-18 16:16 | +20 | HYPE | UP | 0.56 | open |  |
| 12-18 16:16 | +15 | HYPE | UP | 0.56 | open |  |
| 12-18 16:16 | +10 | HYPE | UP | 0.57 | open |  |
| 12-18 16:16 | +5 | HYPE | UP | 0.57 | 0.63 | 0.25 |
| 12-18 16:16 | +10 stop | BNB | UP | 0.66 | 0.79 | 1.02 |
| 12-18 16:16 | +20 | BNB | UP | 0.66 | 0.88 | 1.96 |
| 12-18 16:16 | +15 | BNB | UP | 0.66 | 0.84 | 1.54 |
| 12-18 16:16 | +10 | BNB | UP | 0.67 | 0.79 | 0.92 |
| 12-18 16:16 | +5 | BNB | UP | 0.67 | 0.79 | 0.92 |
| 12-18 16:16 | +10 stop | DOGE | UP | 0.64 | 0.75 | 0.79 |
| 12-18 16:16 | +20 | DOGE | UP | 0.64 | open |  |
| 12-18 16:16 | +15 | DOGE | UP | 0.64 | 0.79 | 1.21 |
| 12-18 16:16 | +10 | DOGE | UP | 0.64 | 0.75 | 0.79 |
| 12-18 16:16 | +5 | DOGE | UP | 0.64 | 0.72 | 0.48 |
| 12-18 16:16 | +10 stop | SOL | UP | 0.68 | 0.80 | 0.92 |
| 12-18 16:16 | +20 | SOL | UP | 0.68 | 0.88 | 1.76 |
