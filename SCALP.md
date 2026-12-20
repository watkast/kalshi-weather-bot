# Range-Scalp Bot

*Updated Sun Dec 20 23:20 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 93904 | 81913 | 11991 (246) | 7 | $-25186.66 | -4.3% |
| **+10¢** | 69594 | 55556 | 14038 (303) | 8 | $-23869.10 | -5.5% |
| **+15¢** | 58240 | 43144 | 15096 (385) | 8 | $-21379.01 | -5.9% |
| **+20¢** | 51797 | 35927 | 15870 (470) | 8 | $-19252.01 | -5.9% |
| **+10¢ (15¢ stop)** | 113477 | 113149 | 328 (198) | 5 | $-41105.18 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 23:20 | +10 stop | DOGE | UP | 0.60 | open |  |
| 12-20 23:20 | +10 stop | XRP | UP | 0.65 | open |  |
| 12-20 23:20 | +10 | XRP | UP | 0.64 | open |  |
| 12-20 23:20 | +5 | XRP | UP | 0.64 | open |  |
| 12-20 23:20 | +10 stop | BNB | UP | 0.70 | open |  |
| 12-20 23:20 | +10 stop | ETH | UP | 0.69 | open |  |
| 12-20 23:20 | +10 stop | ZEC | UP | 0.61 | open |  |
| 12-20 23:20 | +10 | ZEC | UP | 0.61 | open |  |
| 12-20 23:20 | +5 | ZEC | UP | 0.60 | 0.65 | 0.17 |
| 12-20 23:20 | +10 stop | XRP | DOWN | 0.33 | 0.55 | 1.89 |
| 12-20 23:20 | +10 | XRP | DOWN | 0.33 | 0.55 | 1.89 |
| 12-20 23:20 | +5 | XRP | DOWN | 0.32 | 0.55 | 1.96 |
| 12-20 23:20 | +10 stop | ZEC | DOWN | 0.43 | 0.65 | 1.86 |
| 12-20 23:20 | +10 | ZEC | DOWN | 0.43 | 0.65 | 1.86 |
| 12-20 23:18 | +5 | BNB | DOWN | 0.63 | open |  |
| 12-20 23:18 | +5 | SOL | DOWN | 0.62 | open |  |
| 12-20 23:18 | +10 stop | DOGE | DOWN | 0.62 | 0.39 | -2.63 |
| 12-20 23:18 | +10 | DOGE | DOWN | 0.63 | open |  |
| 12-20 23:18 | +5 | DOGE | DOWN | 0.63 | open |  |
| 12-20 23:18 | +5 | ZEC | DOWN | 0.58 | 0.65 | 0.36 |
| 12-20 23:17 | +5 | HYPE | DOWN | 0.62 | open |  |
| 12-20 23:16 | +10 stop | XRP | DOWN | 0.58 | 0.68 | 0.66 |
| 12-20 23:16 | +20 | XRP | DOWN | 0.58 | open |  |
| 12-20 23:16 | +15 | XRP | DOWN | 0.58 | open |  |
| 12-20 23:16 | +10 | XRP | DOWN | 0.58 | 0.68 | 0.66 |
| 12-20 23:16 | +5 | XRP | DOWN | 0.58 | 0.68 | 0.66 |
| 12-20 23:16 | +10 stop | BNB | DOWN | 0.60 | 0.44 | -1.95 |
| 12-20 23:16 | +20 | BNB | DOWN | 0.60 | open |  |
| 12-20 23:16 | +15 | BNB | DOWN | 0.60 | open |  |
| 12-20 23:16 | +10 | BNB | DOWN | 0.60 | open |  |
| 12-20 23:16 | +5 | BNB | DOWN | 0.60 | 0.67 | 0.37 |
| 12-20 23:16 | +10 stop | ZEC | DOWN | 0.51 | 0.61 | 0.65 |
| 12-20 23:16 | +20 | ZEC | DOWN | 0.51 | open |  |
| 12-20 23:16 | +15 | ZEC | DOWN | 0.51 | open |  |
| 12-20 23:16 | +10 | ZEC | DOWN | 0.51 | 0.61 | 0.65 |
| 12-20 23:16 | +5 | ZEC | DOWN | 0.51 | 0.60 | 0.55 |
| 12-20 23:16 | +10 stop | ETH | DOWN | 0.61 | 0.39 | -2.54 |
| 12-20 23:16 | +20 | ETH | DOWN | 0.61 | open |  |
| 12-20 23:16 | +15 | ETH | DOWN | 0.61 | open |  |
| 12-20 23:16 | +10 | ETH | DOWN | 0.61 | open |  |
