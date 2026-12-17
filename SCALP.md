# Range-Scalp Bot

*Updated Thu Dec 17 19:48 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 88775 | 77418 | 11357 (229) | 7 | $-23981.20 | -4.3% |
| **+10¢** | 65864 | 52588 | 13276 (285) | 7 | $-22544.92 | -5.4% |
| **+15¢** | 55134 | 40850 | 14284 (362) | 7 | $-20243.04 | -5.9% |
| **+20¢** | 49071 | 34050 | 15021 (443) | 7 | $-18224.72 | -5.9% |
| **+10¢ (15¢ stop)** | 107472 | 107168 | 304 (185) | 6 | $-39122.16 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 19:47 | +10 stop | SOL | DOWN | 0.61 | open |  |
| 12-17 19:47 | +10 stop | NEAR | UP | 0.64 | open |  |
| 12-17 19:47 | +5 | XRP | UP | 0.60 | open |  |
| 12-17 19:47 | +10 stop | SOL | UP | 0.58 | 0.42 | -1.96 |
| 12-17 19:47 | +20 | SOL | UP | 0.57 | open |  |
| 12-17 19:47 | +15 | SOL | UP | 0.57 | open |  |
| 12-17 19:47 | +10 | SOL | UP | 0.58 | open |  |
| 12-17 19:47 | +5 | SOL | UP | 0.58 | open |  |
| 12-17 19:46 | +10 stop | HYPE | DOWN | 0.54 | 0.37 | -2.05 |
| 12-17 19:46 | +20 | HYPE | DOWN | 0.54 | open |  |
| 12-17 19:46 | +15 | HYPE | DOWN | 0.54 | open |  |
| 12-17 19:46 | +10 | HYPE | DOWN | 0.54 | open |  |
| 12-17 19:46 | +5 | HYPE | DOWN | 0.54 | open |  |
| 12-17 19:46 | +5 | BNB | UP | 0.60 | open |  |
| 12-17 19:46 | +10 stop | XRP | UP | 0.59 | open |  |
| 12-17 19:46 | +20 | XRP | UP | 0.59 | open |  |
| 12-17 19:46 | +15 | XRP | UP | 0.59 | open |  |
| 12-17 19:46 | +10 | XRP | UP | 0.59 | open |  |
| 12-17 19:46 | +5 | XRP | UP | 0.59 | 0.64 | 0.16 |
| 12-17 19:46 | +10 stop | ZEC | DOWN | 0.70 | open |  |
| 12-17 19:46 | +20 | ZEC | DOWN | 0.70 | open |  |
| 12-17 19:46 | +15 | ZEC | DOWN | 0.70 | open |  |
| 12-17 19:46 | +10 | ZEC | DOWN | 0.70 | open |  |
| 12-17 19:46 | +5 | ZEC | DOWN | 0.70 | open |  |
| 12-17 19:46 | +10 stop | ETH | UP | 0.59 | open |  |
| 12-17 19:46 | +20 | ETH | UP | 0.59 | open |  |
| 12-17 19:46 | +15 | ETH | UP | 0.59 | open |  |
| 12-17 19:46 | +10 | ETH | UP | 0.59 | open |  |
| 12-17 19:46 | +5 | ETH | UP | 0.59 | open |  |
| 12-17 19:45 | +10 stop | NEAR | DOWN | 0.64 | 0.42 | -2.55 |
| 12-17 19:45 | +20 | NEAR | DOWN | 0.64 | open |  |
| 12-17 19:45 | +15 | NEAR | DOWN | 0.64 | open |  |
| 12-17 19:45 | +10 | NEAR | DOWN | 0.64 | open |  |
| 12-17 19:45 | +5 | NEAR | DOWN | 0.64 | open |  |
| 12-17 19:45 | +10 stop | BNB | DOWN | 0.49 | open |  |
| 12-17 19:45 | +20 | BNB | DOWN | 0.49 | open |  |
| 12-17 19:45 | +15 | BNB | DOWN | 0.49 | open |  |
| 12-17 19:45 | +10 | BNB | DOWN | 0.49 | open |  |
| 12-17 19:45 | +5 | BNB | DOWN | 0.49 | 0.56 | 0.34 |
| 12-17 19:42 | +10 stop | HYPE | DOWN | 0.60 | 0.24 | -3.86 |
