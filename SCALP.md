# Range-Scalp Bot

*Updated Fri Dec 18 18:37 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 90322 | 78794 | 11528 (233) | 4 | $-24225.22 | -4.3% |
| **+10¢** | 66985 | 53505 | 13480 (290) | 5 | $-22750.04 | -5.4% |
| **+15¢** | 56085 | 41585 | 14500 (367) | 7 | $-20365.52 | -5.8% |
| **+20¢** | 49901 | 34656 | 15245 (450) | 7 | $-18261.11 | -5.8% |
| **+10¢ (15¢ stop)** | 109264 | 108957 | 307 (187) | 1 | $-39605.56 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-18 18:36 | +10 stop | ETH | UP | 0.62 | 0.44 | -2.15 |
| 12-18 18:36 | +10 | ETH | UP | 0.62 | open |  |
| 12-18 18:36 | +5 | ETH | UP | 0.62 | open |  |
| 12-18 18:36 | +5 | SOL | UP | 0.66 | open |  |
| 12-18 18:35 | +10 stop | DOGE | DOWN | 0.60 | 0.73 | 0.99 |
| 12-18 18:35 | +20 | DOGE | DOWN | 0.60 | open |  |
| 12-18 18:35 | +15 | DOGE | DOWN | 0.60 | open |  |
| 12-18 18:35 | +10 | DOGE | DOWN | 0.60 | 0.73 | 0.99 |
| 12-18 18:35 | +5 | DOGE | DOWN | 0.60 | 0.66 | 0.27 |
| 12-18 18:35 | +10 stop | NEAR | DOWN | 0.63 | 0.74 | 0.79 |
| 12-18 18:35 | +5 | NEAR | DOWN | 0.63 | 0.70 | 0.38 |
| 12-18 18:35 | +10 stop | BNB | UP | 0.61 | 0.45 | -1.94 |
| 12-18 18:34 | +10 stop | XRP | UP | 0.66 | 0.78 | 0.95 |
| 12-18 18:34 | +10 | XRP | UP | 0.65 | 0.78 | 1.01 |
| 12-18 18:34 | +5 | XRP | UP | 0.66 | 0.74 | 0.50 |
| 12-18 18:34 | +10 stop | SOL | UP | 0.69 | open |  |
| 12-18 18:34 | +10 | SOL | UP | 0.68 | open |  |
| 12-18 18:34 | +5 | SOL | UP | 0.68 | 0.73 | 0.20 |
| 12-18 18:33 | +5 | BNB | UP | 0.68 | open |  |
| 12-18 18:32 | +5 | NEAR | DOWN | 0.62 | 0.71 | 0.58 |
| 12-18 18:32 | +5 | BNB | UP | 0.60 | 0.66 | 0.27 |
| 12-18 18:32 | +10 stop | ZEC | DOWN | 0.71 | 0.84 | 1.05 |
| 12-18 18:32 | +20 | ZEC | DOWN | 0.71 | 0.94 | 2.06 |
| 12-18 18:32 | +15 | ZEC | DOWN | 0.71 | 0.86 | 1.26 |
| 12-18 18:32 | +10 | ZEC | DOWN | 0.71 | 0.84 | 1.05 |
| 12-18 18:32 | +5 | ZEC | DOWN | 0.71 | 0.84 | 1.05 |
| 12-18 18:32 | +10 stop | HYPE | DOWN | 0.59 | 0.71 | 0.88 |
| 12-18 18:32 | +20 | HYPE | DOWN | 0.60 | 0.81 | 1.82 |
| 12-18 18:32 | +15 | HYPE | DOWN | 0.59 | 0.77 | 1.50 |
| 12-18 18:32 | +10 | HYPE | DOWN | 0.60 | 0.71 | 0.78 |
| 12-18 18:32 | +5 | HYPE | DOWN | 0.60 | 0.71 | 0.78 |
| 12-18 18:32 | +5 | NEAR | UP | 0.47 | 0.54 | 0.34 |
| 12-18 18:31 | +10 stop | ETH | UP | 0.70 | 0.82 | 0.94 |
| 12-18 18:31 | +20 | ETH | UP | 0.70 | open |  |
| 12-18 18:31 | +15 | ETH | UP | 0.70 | open |  |
| 12-18 18:31 | +10 | ETH | UP | 0.70 | 0.82 | 0.94 |
| 12-18 18:31 | +5 | ETH | UP | 0.70 | 0.82 | 0.94 |
| 12-18 18:30 | +20 | XRP | UP | 0.69 | open |  |
| 12-18 18:30 | +5 | XRP | UP | 0.69 | 0.74 | 0.21 |
| 12-18 18:30 | +10 stop | NEAR | UP | 0.52 | 0.37 | -1.85 |
