# Range-Scalp Bot

*Updated Fri Dec 18 22:21 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 90576 | 79019 | 11557 (233) | 3 | $-24281.71 | -4.3% |
| **+10¢** | 67157 | 53638 | 13519 (290) | 6 | $-22841.37 | -5.4% |
| **+15¢** | 56230 | 41683 | 14547 (369) | 6 | $-20477.72 | -5.8% |
| **+20¢** | 50030 | 34740 | 15290 (452) | 7 | $-18340.43 | -5.8% |
| **+10¢ (15¢ stop)** | 109559 | 109252 | 307 (187) | 3 | $-39758.41 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-18 22:20 | +10 stop | HYPE | DOWN | 0.54 | open |  |
| 12-18 22:20 | +15 | HYPE | DOWN | 0.54 | open |  |
| 12-18 22:20 | +10 | HYPE | DOWN | 0.54 | open |  |
| 12-18 22:20 | +5 | HYPE | DOWN | 0.55 | open |  |
| 12-18 22:20 | +10 stop | ZEC | DOWN | 0.71 | open |  |
| 12-18 22:20 | +10 stop | DOGE | DOWN | 0.68 | open |  |
| 12-18 22:20 | +15 | DOGE | DOWN | 0.68 | open |  |
| 12-18 22:20 | +10 | DOGE | DOWN | 0.68 | open |  |
| 12-18 22:20 | +5 | DOGE | DOWN | 0.70 | open |  |
| 12-18 22:19 | +5 | ZEC | UP | 0.70 | open |  |
| 12-18 22:18 | +10 stop | ZEC | UP | 0.60 | 0.45 | -1.85 |
| 12-18 22:18 | +10 | ZEC | UP | 0.60 | open |  |
| 12-18 22:18 | +5 | ZEC | UP | 0.60 | 0.65 | 0.17 |
| 12-18 22:18 | +5 | NEAR | UP | 0.63 | 0.71 | 0.48 |
| 12-18 22:18 | +10 stop | XRP | UP | 0.54 | 0.16 | -4.08 |
| 12-18 22:18 | +10 stop | ETH | UP | 0.66 | 0.26 | -4.30 |
| 12-18 22:18 | +5 | HYPE | UP | 0.64 | 0.69 | 0.18 |
| 12-18 22:18 | +10 stop | BNB | UP | 0.62 | 0.43 | -2.25 |
| 12-18 22:18 | +20 | BNB | UP | 0.62 | open |  |
| 12-18 22:18 | +15 | BNB | UP | 0.62 | open |  |
| 12-18 22:18 | +10 | BNB | UP | 0.62 | open |  |
| 12-18 22:18 | +5 | BNB | UP | 0.62 | 0.68 | 0.27 |
| 12-18 22:16 | +10 stop | NEAR | UP | 0.55 | 0.67 | 0.86 |
| 12-18 22:16 | +20 | NEAR | UP | 0.55 | open |  |
| 12-18 22:16 | +15 | NEAR | UP | 0.55 | 0.71 | 1.27 |
| 12-18 22:16 | +10 | NEAR | UP | 0.55 | 0.67 | 0.86 |
| 12-18 22:16 | +5 | NEAR | UP | 0.55 | 0.62 | 0.35 |
| 12-18 22:16 | +10 stop | ZEC | UP | 0.62 | 0.72 | 0.68 |
| 12-18 22:16 | +20 | ZEC | UP | 0.62 | open |  |
| 12-18 22:16 | +15 | ZEC | UP | 0.62 | open |  |
| 12-18 22:16 | +10 | ZEC | UP | 0.62 | 0.72 | 0.68 |
| 12-18 22:16 | +5 | ZEC | UP | 0.62 | 0.67 | 0.17 |
| 12-18 22:16 | +10 stop | HYPE | UP | 0.58 | 0.69 | 0.77 |
| 12-18 22:16 | +20 | HYPE | UP | 0.58 | open |  |
| 12-18 22:16 | +15 | HYPE | UP | 0.58 | 0.74 | 1.28 |
| 12-18 22:16 | +10 | HYPE | UP | 0.58 | 0.69 | 0.77 |
| 12-18 22:16 | +5 | HYPE | UP | 0.58 | 0.64 | 0.25 |
| 12-18 22:16 | +10 stop | DOGE | UP | 0.60 | 0.72 | 0.88 |
| 12-18 22:16 | +20 | DOGE | UP | 0.60 | open |  |
| 12-18 22:16 | +15 | DOGE | UP | 0.60 | 0.79 | 1.61 |
