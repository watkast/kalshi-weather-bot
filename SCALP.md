# Range-Scalp Bot

*Updated Mon Dec 21 07:07 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 94459 | 82401 | 12058 (246) | 7 | $-25316.09 | -4.3% |
| **+10¢** | 69987 | 55877 | 14110 (303) | 8 | $-23969.10 | -5.5% |
| **+15¢** | 58563 | 43387 | 15176 (385) | 9 | $-21472.68 | -5.8% |
| **+20¢** | 52096 | 36139 | 15957 (470) | 9 | $-19330.05 | -5.9% |
| **+10¢ (15¢ stop)** | 114117 | 113789 | 328 (198) | 8 | $-41277.35 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-21 07:07 | +5 | ZEC | UP | 0.56 | 0.62 | 0.25 |
| 12-21 07:06 | +10 stop | BTC | DOWN | 0.62 | open |  |
| 12-21 07:06 | +10 stop | BNB | UP | 0.57 | open |  |
| 12-21 07:05 | +10 stop | XRP | DOWN | 0.54 | open |  |
| 12-21 07:05 | +10 stop | HYPE | DOWN | 0.59 | open |  |
| 12-21 07:05 | +10 stop | ETH | DOWN | 0.55 | open |  |
| 12-21 07:05 | +10 stop | BTC | DOWN | 0.48 | 0.60 | 0.85 |
| 12-21 07:05 | +10 stop | BNB | UP | 0.56 | 0.66 | 0.66 |
| 12-21 07:05 | +10 stop | NEAR | DOWN | 0.62 | open |  |
| 12-21 07:04 | +5 | XRP | DOWN | 0.58 | open |  |
| 12-21 07:04 | +10 stop | ZEC | UP | 0.56 | open |  |
| 12-21 07:04 | +20 | ZEC | UP | 0.56 | open |  |
| 12-21 07:04 | +15 | ZEC | UP | 0.56 | open |  |
| 12-21 07:04 | +10 | ZEC | UP | 0.56 | open |  |
| 12-21 07:04 | +5 | ZEC | UP | 0.56 | 0.61 | 0.15 |
| 12-21 07:03 | +5 | HYPE | UP | 0.63 | open |  |
| 12-21 07:02 | +10 stop | ETH | UP | 0.56 | 0.41 | -1.90 |
| 12-21 07:02 | +20 | ETH | UP | 0.56 | open |  |
| 12-21 07:02 | +15 | ETH | UP | 0.56 | open |  |
| 12-21 07:02 | +10 | ETH | UP | 0.56 | open |  |
| 12-21 07:02 | +5 | ETH | UP | 0.56 | open |  |
| 12-21 07:02 | +10 stop | BNB | UP | 0.64 | 0.47 | -2.05 |
| 12-21 07:02 | +20 | BNB | UP | 0.64 | open |  |
| 12-21 07:02 | +15 | BNB | UP | 0.64 | open |  |
| 12-21 07:02 | +10 | BNB | UP | 0.64 | open |  |
| 12-21 07:02 | +5 | BNB | UP | 0.64 | open |  |
| 12-21 07:02 | +10 stop | NEAR | UP | 0.58 | 0.42 | -1.96 |
| 12-21 07:02 | +20 | NEAR | UP | 0.58 | open |  |
| 12-21 07:02 | +15 | NEAR | UP | 0.58 | open |  |
| 12-21 07:02 | +10 | NEAR | UP | 0.56 | open |  |
| 12-21 07:02 | +5 | NEAR | UP | 0.56 | open |  |
| 12-21 07:01 | +10 stop | XRP | UP | 0.54 | 0.39 | -1.85 |
| 12-21 07:01 | +20 | XRP | UP | 0.55 | open |  |
| 12-21 07:01 | +15 | XRP | UP | 0.54 | open |  |
| 12-21 07:01 | +10 | XRP | UP | 0.54 | open |  |
| 12-21 07:01 | +5 | XRP | UP | 0.54 | 0.59 | 0.15 |
| 12-21 07:01 | +10 stop | BTC | UP | 0.61 | 0.46 | -1.85 |
| 12-21 07:01 | +20 | BTC | UP | 0.61 | open |  |
| 12-21 07:01 | +15 | BTC | UP | 0.61 | open |  |
| 12-21 07:01 | +10 | BTC | UP | 0.61 | open |  |
