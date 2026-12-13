# Range-Scalp Bot

*Updated Sun Dec 13 11:18 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 85726 | 74754 | 10972 (214) | 4 | $-23278.07 | -4.3% |
| **+10¢** | 63653 | 50818 | 12835 (267) | 4 | $-21971.39 | -5.5% |
| **+15¢** | 53273 | 39453 | 13820 (336) | 5 | $-19902.81 | -6.0% |
| **+20¢** | 47402 | 32866 | 14536 (411) | 5 | $-18035.21 | -6.1% |
| **+10¢ (15¢ stop)** | 103998 | 103712 | 286 (174) | 3 | $-38250.80 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-13 11:18 | +10 stop | ZEC | UP | 0.55 | open |  |
| 12-13 11:17 | +10 stop | ZEC | DOWN | 0.42 | 0.55 | 0.95 |
| 12-13 11:17 | +5 | NEAR | UP | 0.67 | open |  |
| 12-13 11:17 | +5 | SOL | UP | 0.71 | open |  |
| 12-13 11:17 | +10 stop | NEAR | UP | 0.62 | open |  |
| 12-13 11:17 | +20 | NEAR | UP | 0.62 | open |  |
| 12-13 11:17 | +15 | NEAR | UP | 0.61 | open |  |
| 12-13 11:17 | +10 | NEAR | UP | 0.61 | open |  |
| 12-13 11:17 | +5 | NEAR | UP | 0.61 | 0.67 | 0.27 |
| 12-13 11:16 | +10 stop | SOL | UP | 0.63 | open |  |
| 12-13 11:16 | +20 | SOL | UP | 0.63 | open |  |
| 12-13 11:16 | +15 | SOL | UP | 0.63 | open |  |
| 12-13 11:16 | +10 | SOL | UP | 0.63 | open |  |
| 12-13 11:16 | +5 | SOL | UP | 0.63 | 0.69 | 0.28 |
| 12-13 11:16 | +10 stop | HYPE | UP | 0.61 | 0.45 | -1.95 |
| 12-13 11:16 | +20 | HYPE | UP | 0.61 | open |  |
| 12-13 11:16 | +15 | HYPE | UP | 0.61 | open |  |
| 12-13 11:16 | +10 | HYPE | UP | 0.61 | open |  |
| 12-13 11:16 | +5 | HYPE | UP | 0.61 | open |  |
| 12-13 11:16 | +10 stop | DOGE | UP | 0.69 | 0.80 | 0.83 |
| 12-13 11:16 | +20 | DOGE | UP | 0.69 | open |  |
| 12-13 11:16 | +15 | DOGE | UP | 0.69 | open |  |
| 12-13 11:16 | +10 | DOGE | UP | 0.69 | 0.80 | 0.83 |
| 12-13 11:16 | +5 | DOGE | UP | 0.69 | 0.78 | 0.62 |
| 12-13 11:16 | +10 stop | ZEC | UP | 0.62 | 0.45 | -2.05 |
| 12-13 11:16 | +20 | ZEC | UP | 0.62 | open |  |
| 12-13 11:16 | +15 | ZEC | UP | 0.62 | open |  |
| 12-13 11:16 | +10 | ZEC | UP | 0.62 | open |  |
| 12-13 11:16 | +5 | ZEC | UP | 0.62 | open |  |
| 12-13 11:13 | +10 stop | XRP | DOWN | 0.62 | 0.87 | 2.25 |
| 12-13 11:13 | +10 | XRP | DOWN | 0.71 | 0.87 | 1.37 |
| 12-13 11:13 | +5 | XRP | DOWN | 0.70 | 0.87 | 1.47 |
| 12-13 11:13 | +10 stop | BTC | DOWN | 0.62 | 0.91 | 2.66 |
| 12-13 11:13 | +10 | BTC | DOWN | 0.63 | 0.91 | 2.56 |
| 12-13 11:13 | +5 | BTC | DOWN | 0.64 | 0.91 | 2.46 |
| 12-13 11:12 | +10 stop | XRP | UP | 0.45 | 0.56 | 0.74 |
| 12-13 11:12 | +10 | XRP | UP | 0.45 | 0.56 | 0.74 |
| 12-13 11:12 | +5 | XRP | UP | 0.43 | 0.56 | 0.94 |
| 12-13 11:11 | +10 stop | BTC | DOWN | 0.51 | 0.65 | 1.06 |
| 12-13 11:10 | +10 stop | HYPE | UP | 0.65 | 0.78 | 1.01 |
