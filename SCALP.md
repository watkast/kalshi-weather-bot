# Range-Scalp Bot

*Updated Sun Dec 20 13:07 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 93189 | 81283 | 11906 (246) | 3 | $-25021.68 | -4.3% |
| **+10¢** | 69082 | 55151 | 13931 (303) | 3 | $-23652.62 | -5.4% |
| **+15¢** | 57820 | 42827 | 14993 (385) | 3 | $-21249.37 | -5.9% |
| **+20¢** | 51431 | 35669 | 15762 (470) | 5 | $-19140.63 | -5.9% |
| **+10¢ (15¢ stop)** | 112651 | 112324 | 327 (197) | 1 | $-40766.65 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 13:06 | +10 stop | DOGE | UP | 0.53 | open |  |
| 12-20 13:06 | +10 stop | NEAR | UP | 0.53 | 0.38 | -1.85 |
| 12-20 13:06 | +15 | NEAR | UP | 0.53 | open |  |
| 12-20 13:06 | +10 | NEAR | UP | 0.53 | open |  |
| 12-20 13:05 | +5 | DOGE | DOWN | 0.61 | open |  |
| 12-20 13:04 | +10 stop | BNB | UP | 0.67 | 0.79 | 0.92 |
| 12-20 13:04 | +20 | BNB | UP | 0.66 | open |  |
| 12-20 13:04 | +15 | BNB | UP | 0.67 | 0.82 | 1.23 |
| 12-20 13:04 | +10 | BNB | UP | 0.67 | 0.79 | 0.92 |
| 12-20 13:04 | +5 | BNB | UP | 0.67 | 0.79 | 0.92 |
| 12-20 13:04 | +5 | HYPE | DOWN | 0.70 | open |  |
| 12-20 13:03 | +5 | ZEC | UP | 0.67 | 0.72 | 0.19 |
| 12-20 13:03 | +5 | NEAR | DOWN | 0.59 | open |  |
| 12-20 13:03 | +10 stop | DOGE | DOWN | 0.58 | 0.38 | -2.35 |
| 12-20 13:03 | +20 | DOGE | DOWN | 0.58 | open |  |
| 12-20 13:03 | +15 | DOGE | DOWN | 0.58 | open |  |
| 12-20 13:03 | +10 | DOGE | DOWN | 0.58 | open |  |
| 12-20 13:03 | +5 | DOGE | DOWN | 0.58 | 0.65 | 0.36 |
| 12-20 13:02 | +5 | ZEC | UP | 0.56 | 0.64 | 0.45 |
| 12-20 13:01 | +10 stop | HYPE | DOWN | 0.64 | 0.40 | -2.75 |
| 12-20 13:01 | +20 | HYPE | DOWN | 0.64 | open |  |
| 12-20 13:01 | +15 | HYPE | DOWN | 0.64 | open |  |
| 12-20 13:01 | +10 | HYPE | DOWN | 0.64 | open |  |
| 12-20 13:01 | +5 | HYPE | DOWN | 0.64 | 0.70 | 0.26 |
| 12-20 13:01 | +10 stop | XRP | UP | 0.68 | 0.78 | 0.71 |
| 12-20 13:01 | +20 | XRP | UP | 0.68 | 0.88 | 1.76 |
| 12-20 13:01 | +15 | XRP | UP | 0.68 | 0.84 | 1.34 |
| 12-20 13:01 | +10 | XRP | UP | 0.68 | 0.78 | 0.71 |
| 12-20 13:01 | +5 | XRP | UP | 0.69 | 0.78 | 0.62 |
| 12-20 13:01 | +10 stop | NEAR | UP | 0.53 | 0.70 | 1.37 |
| 12-20 13:01 | +20 | NEAR | UP | 0.53 | open |  |
| 12-20 13:01 | +15 | NEAR | UP | 0.53 | 0.70 | 1.37 |
| 12-20 13:01 | +10 | NEAR | UP | 0.53 | 0.70 | 1.37 |
| 12-20 13:01 | +5 | NEAR | UP | 0.53 | 0.61 | 0.45 |
| 12-20 13:01 | +10 stop | ZEC | UP | 0.63 | 0.79 | 1.31 |
| 12-20 13:01 | +20 | ZEC | UP | 0.63 | open |  |
| 12-20 13:01 | +15 | ZEC | UP | 0.63 | 0.79 | 1.31 |
| 12-20 13:01 | +10 | ZEC | UP | 0.63 | 0.79 | 1.31 |
| 12-20 13:01 | +5 | ZEC | UP | 0.63 | 0.72 | 0.58 |
| 12-20 13:01 | +10 stop | BTC | UP | 0.63 | 0.75 | 0.89 |
