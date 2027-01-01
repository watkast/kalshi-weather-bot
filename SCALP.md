# Range-Scalp Bot

*Updated Fri Jan 01 10:18 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 109430 | 95457 | 13973 (291) | 5 | $-29437.03 | -4.3% |
| **+10¢** | 80894 | 64516 | 16378 (362) | 6 | $-28073.20 | -5.5% |
| **+15¢** | 67622 | 50012 | 17610 (457) | 7 | $-25260.98 | -6.0% |
| **+20¢** | 60167 | 41658 | 18509 (560) | 9 | $-22650.02 | -6.0% |
| **+10¢ (15¢ stop)** | 131561 | 131165 | 396 (239) | 3 | $-46461.34 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-01 10:17 | +10 stop | XRP | UP | 0.64 | open |  |
| 01-01 10:17 | +10 stop | NEAR | UP | 0.53 | 0.66 | 0.96 |
| 01-01 10:17 | +20 | NEAR | UP | 0.53 | open |  |
| 01-01 10:17 | +15 | NEAR | UP | 0.53 | open |  |
| 01-01 10:17 | +10 | NEAR | UP | 0.53 | 0.66 | 0.96 |
| 01-01 10:17 | +5 | NEAR | UP | 0.53 | 0.66 | 0.96 |
| 01-01 10:17 | +5 | HYPE | UP | 0.70 | 0.75 | 0.21 |
| 01-01 10:17 | +10 stop | HYPE | UP | 0.71 | open |  |
| 01-01 10:17 | +20 | HYPE | UP | 0.71 | open |  |
| 01-01 10:17 | +15 | HYPE | UP | 0.71 | open |  |
| 01-01 10:17 | +10 | HYPE | UP | 0.71 | open |  |
| 01-01 10:16 | +10 stop | DOGE | UP | 0.60 | 0.70 | 0.69 |
| 01-01 10:16 | +10 | DOGE | UP | 0.60 | 0.70 | 0.69 |
| 01-01 10:16 | +5 | DOGE | UP | 0.60 | 0.65 | 0.18 |
| 01-01 10:16 | +10 stop | ZEC | DOWN | 0.70 | open |  |
| 01-01 10:16 | +20 | ZEC | DOWN | 0.70 | open |  |
| 01-01 10:16 | +15 | ZEC | DOWN | 0.70 | open |  |
| 01-01 10:16 | +10 | ZEC | DOWN | 0.71 | open |  |
| 01-01 10:16 | +5 | ZEC | DOWN | 0.71 | open |  |
| 01-01 10:16 | +10 stop | SOL | UP | 0.61 | 0.72 | 0.78 |
| 01-01 10:16 | +20 | SOL | UP | 0.61 | open |  |
| 01-01 10:16 | +15 | SOL | UP | 0.61 | 0.76 | 1.20 |
| 01-01 10:16 | +10 | SOL | UP | 0.61 | 0.72 | 0.78 |
| 01-01 10:16 | +5 | SOL | UP | 0.61 | 0.72 | 0.78 |
| 01-01 10:16 | +10 stop | DOGE | UP | 0.54 | 0.64 | 0.65 |
| 01-01 10:16 | +20 | DOGE | UP | 0.54 | open |  |
| 01-01 10:16 | +15 | DOGE | UP | 0.54 | 0.70 | 1.27 |
| 01-01 10:16 | +10 | DOGE | UP | 0.54 | 0.64 | 0.65 |
| 01-01 10:16 | +5 | DOGE | UP | 0.54 | 0.64 | 0.65 |
| 01-01 10:15 | +10 stop | BNB | DOWN | 0.66 | 0.48 | -2.14 |
| 01-01 10:15 | +20 | BNB | DOWN | 0.66 | open |  |
| 01-01 10:15 | +15 | BNB | DOWN | 0.65 | open |  |
| 01-01 10:15 | +10 | BNB | DOWN | 0.66 | open |  |
| 01-01 10:15 | +5 | BNB | DOWN | 0.66 | open |  |
| 01-01 10:15 | +10 stop | BTC | DOWN | 0.66 | 0.44 | -2.54 |
| 01-01 10:15 | +20 | BTC | DOWN | 0.66 | open |  |
| 01-01 10:15 | +15 | BTC | DOWN | 0.66 | open |  |
| 01-01 10:15 | +10 | BTC | DOWN | 0.66 | open |  |
| 01-01 10:15 | +5 | BTC | DOWN | 0.66 | open |  |
| 01-01 10:15 | +10 stop | ETH | DOWN | 0.69 | 0.52 | -2.03 |
