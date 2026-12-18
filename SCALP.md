# Range-Scalp Bot

*Updated Fri Dec 18 18:06 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 90286 | 78760 | 11526 (233) | 2 | $-24230.79 | -4.3% |
| **+10¢** | 66961 | 53485 | 13476 (289) | 3 | $-22758.16 | -5.4% |
| **+15¢** | 56064 | 41568 | 14496 (366) | 5 | $-20377.31 | -5.8% |
| **+20¢** | 49883 | 34642 | 15241 (449) | 6 | $-18275.38 | -5.8% |
| **+10¢ (15¢ stop)** | 109231 | 108924 | 307 (187) | 0 | $-39607.09 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-18 18:05 | +5 | SOL | UP | 0.66 | 0.75 | 0.60 |
| 12-18 18:04 | +5 | XRP | UP | 0.64 | 0.70 | 0.28 |
| 12-18 18:03 | +10 stop | ZEC | DOWN | 0.59 | 0.40 | -2.24 |
| 12-18 18:03 | +10 | ZEC | DOWN | 0.59 | open |  |
| 12-18 18:03 | +5 | ZEC | DOWN | 0.59 | open |  |
| 12-18 18:02 | +10 stop | BTC | UP | 0.70 | 0.82 | 0.94 |
| 12-18 18:02 | +5 | BTC | UP | 0.70 | 0.75 | 0.21 |
| 12-18 18:02 | +10 stop | NEAR | UP | 0.63 | 0.73 | 0.71 |
| 12-18 18:02 | +20 | NEAR | UP | 0.62 | 0.85 | 2.04 |
| 12-18 18:02 | +15 | NEAR | UP | 0.62 | 0.78 | 1.30 |
| 12-18 18:02 | +10 | NEAR | UP | 0.62 | 0.73 | 0.79 |
| 12-18 18:02 | +5 | NEAR | UP | 0.62 | 0.71 | 0.58 |
| 12-18 18:02 | +10 stop | DOGE | UP | 0.64 | 0.75 | 0.82 |
| 12-18 18:02 | +10 stop | XRP | UP | 0.56 | 0.67 | 0.76 |
| 12-18 18:02 | +20 | XRP | UP | 0.56 | open |  |
| 12-18 18:02 | +15 | XRP | UP | 0.56 | open |  |
| 12-18 18:02 | +10 | XRP | UP | 0.56 | 0.67 | 0.76 |
| 12-18 18:02 | +5 | XRP | UP | 0.56 | 0.62 | 0.25 |
| 12-18 18:02 | +10 stop | SOL | UP | 0.64 | 0.75 | 0.82 |
| 12-18 18:02 | +20 | SOL | UP | 0.64 | open |  |
| 12-18 18:02 | +15 | SOL | UP | 0.64 | open |  |
| 12-18 18:02 | +10 | SOL | UP | 0.64 | 0.75 | 0.82 |
| 12-18 18:02 | +5 | SOL | UP | 0.64 | 0.70 | 0.31 |
| 12-18 18:02 | +10 stop | HYPE | UP | 0.62 | 0.78 | 1.30 |
| 12-18 18:02 | +20 | HYPE | UP | 0.62 | open |  |
| 12-18 18:02 | +15 | HYPE | UP | 0.62 | 0.78 | 1.30 |
| 12-18 18:02 | +10 | HYPE | UP | 0.62 | 0.78 | 1.30 |
| 12-18 18:02 | +5 | HYPE | UP | 0.62 | 0.78 | 1.30 |
| 12-18 18:01 | +5 | BNB | UP | 0.71 | 0.76 | 0.22 |
| 12-18 18:01 | +10 stop | BTC | DOWN | 0.50 | 0.35 | -1.84 |
| 12-18 18:01 | +20 | BTC | DOWN | 0.50 | open |  |
| 12-18 18:01 | +15 | BTC | DOWN | 0.50 | open |  |
| 12-18 18:01 | +10 | BTC | DOWN | 0.50 | open |  |
| 12-18 18:01 | +5 | BTC | DOWN | 0.50 | 0.55 | 0.14 |
| 12-18 18:01 | +10 stop | DOGE | DOWN | 0.56 | 0.35 | -2.44 |
| 12-18 18:01 | +20 | DOGE | DOWN | 0.56 | open |  |
| 12-18 18:01 | +15 | DOGE | DOWN | 0.56 | open |  |
| 12-18 18:01 | +10 | DOGE | DOWN | 0.56 | open |  |
| 12-18 18:01 | +5 | DOGE | DOWN | 0.56 | open |  |
| 12-18 18:01 | +10 stop | ETH | UP | 0.60 | 0.70 | 0.68 |
