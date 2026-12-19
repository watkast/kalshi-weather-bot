# Range-Scalp Bot

*Updated Sat Dec 19 03:04 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 90905 | 79307 | 11598 (235) | 4 | $-24344.54 | -4.3% |
| **+10¢** | 67409 | 53842 | 13567 (292) | 4 | $-22896.68 | -5.4% |
| **+15¢** | 56437 | 41833 | 14604 (373) | 7 | $-20541.05 | -5.8% |
| **+20¢** | 50217 | 34866 | 15351 (457) | 7 | $-18399.83 | -5.8% |
| **+10¢ (15¢ stop)** | 109927 | 109618 | 309 (188) | 3 | $-39836.01 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 03:04 | +10 stop | SOL | DOWN | 0.54 | open |  |
| 12-19 03:04 | +20 | SOL | DOWN | 0.54 | open |  |
| 12-19 03:04 | +15 | SOL | DOWN | 0.54 | open |  |
| 12-19 03:04 | +10 | SOL | DOWN | 0.54 | open |  |
| 12-19 03:04 | +5 | SOL | DOWN | 0.54 | open |  |
| 12-19 03:03 | +10 stop | ZEC | DOWN | 0.63 | open |  |
| 12-19 03:03 | +10 stop | BNB | DOWN | 0.69 | open |  |
| 12-19 03:03 | +10 | BNB | DOWN | 0.69 | open |  |
| 12-19 03:03 | +5 | BNB | DOWN | 0.69 | open |  |
| 12-19 03:02 | +10 stop | HYPE | DOWN | 0.60 | 0.70 | 0.72 |
| 12-19 03:02 | +20 | HYPE | DOWN | 0.60 | open |  |
| 12-19 03:02 | +15 | HYPE | DOWN | 0.59 | open |  |
| 12-19 03:02 | +10 | HYPE | DOWN | 0.59 | 0.70 | 0.73 |
| 12-19 03:02 | +5 | HYPE | DOWN | 0.59 | 0.67 | 0.47 |
| 12-19 03:02 | +10 stop | BNB | DOWN | 0.59 | 0.69 | 0.68 |
| 12-19 03:02 | +20 | BNB | DOWN | 0.59 | open |  |
| 12-19 03:02 | +15 | BNB | DOWN | 0.59 | open |  |
| 12-19 03:02 | +10 | BNB | DOWN | 0.59 | 0.69 | 0.68 |
| 12-19 03:02 | +5 | BNB | DOWN | 0.61 | 0.69 | 0.48 |
| 12-19 03:01 | +10 stop | ZEC | UP | 0.57 | 0.38 | -2.25 |
| 12-19 03:01 | +20 | ZEC | UP | 0.57 | open |  |
| 12-19 03:01 | +15 | ZEC | UP | 0.57 | open |  |
| 12-19 03:01 | +10 | ZEC | UP | 0.60 | open |  |
| 12-19 03:01 | +5 | ZEC | UP | 0.60 | open |  |
| 12-19 03:01 | +10 stop | XRP | DOWN | 0.59 | 0.73 | 1.09 |
| 12-19 03:01 | +20 | XRP | DOWN | 0.59 | 0.79 | 1.71 |
| 12-19 03:01 | +15 | XRP | DOWN | 0.59 | 0.77 | 1.50 |
| 12-19 03:01 | +10 | XRP | DOWN | 0.59 | 0.73 | 1.09 |
| 12-19 03:01 | +5 | XRP | DOWN | 0.59 | 0.65 | 0.27 |
| 12-19 03:01 | +10 stop | BTC | DOWN | 0.54 | 0.69 | 1.17 |
| 12-19 03:01 | +20 | BTC | DOWN | 0.55 | 0.77 | 1.89 |
| 12-19 03:01 | +15 | BTC | DOWN | 0.59 | 0.74 | 1.19 |
| 12-19 03:01 | +10 | BTC | DOWN | 0.59 | 0.69 | 0.68 |
| 12-19 03:01 | +5 | BTC | DOWN | 0.58 | 0.69 | 0.77 |
| 12-19 03:01 | +10 stop | DOGE | DOWN | 0.65 | 0.75 | 0.70 |
| 12-19 03:01 | +20 | DOGE | DOWN | 0.65 | open |  |
| 12-19 03:01 | +15 | DOGE | DOWN | 0.65 | open |  |
| 12-19 03:01 | +10 | DOGE | DOWN | 0.65 | 0.75 | 0.70 |
| 12-19 03:01 | +5 | DOGE | DOWN | 0.65 | 0.72 | 0.39 |
| 12-19 03:01 | +10 stop | NEAR | DOWN | 0.67 | 0.79 | 0.92 |
