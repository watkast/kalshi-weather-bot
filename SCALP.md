# Range-Scalp Bot

*Updated Fri Dec 18 19:31 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 90355 | 78823 | 11532 (233) | 3 | $-24229.07 | -4.3% |
| **+10¢** | 67014 | 53529 | 13485 (290) | 3 | $-22749.79 | -5.4% |
| **+15¢** | 56112 | 41603 | 14509 (368) | 3 | $-20378.45 | -5.8% |
| **+20¢** | 49926 | 34672 | 15254 (451) | 3 | $-18268.88 | -5.8% |
| **+10¢ (15¢ stop)** | 109308 | 109001 | 307 (187) | 3 | $-39614.78 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-18 19:31 | +10 stop | ETH | UP | 0.61 | open |  |
| 12-18 19:31 | +20 | ETH | UP | 0.61 | open |  |
| 12-18 19:31 | +15 | ETH | UP | 0.61 | open |  |
| 12-18 19:31 | +10 | ETH | UP | 0.61 | open |  |
| 12-18 19:31 | +5 | ETH | UP | 0.61 | open |  |
| 12-18 19:31 | +10 stop | DOGE | DOWN | 0.57 | open |  |
| 12-18 19:31 | +20 | DOGE | DOWN | 0.57 | open |  |
| 12-18 19:31 | +15 | DOGE | DOWN | 0.57 | open |  |
| 12-18 19:31 | +10 | DOGE | DOWN | 0.57 | open |  |
| 12-18 19:31 | +5 | DOGE | DOWN | 0.57 | open |  |
| 12-18 19:31 | +10 stop | BTC | UP | 0.64 | open |  |
| 12-18 19:31 | +20 | BTC | UP | 0.63 | open |  |
| 12-18 19:31 | +15 | BTC | UP | 0.63 | open |  |
| 12-18 19:31 | +10 | BTC | UP | 0.63 | open |  |
| 12-18 19:31 | +5 | BTC | UP | 0.63 | open |  |
| 12-18 19:26 | +10 stop | ZEC | UP | 0.62 | 0.73 | 0.79 |
| 12-18 19:25 | +10 stop | ZEC | DOWN | 0.55 | 0.40 | -1.87 |
| 12-18 19:25 | +20 | ZEC | DOWN | 0.55 | yes | -5.70 |
| 12-18 19:25 | +15 | ZEC | DOWN | 0.55 | yes | -5.70 |
| 12-18 19:25 | +10 | ZEC | DOWN | 0.55 | yes | -5.70 |
| 12-18 19:25 | +5 | ZEC | DOWN | 0.55 | yes | -5.70 |
| 12-18 19:24 | +5 | ETH | DOWN | 0.71 | 0.77 | 0.32 |
| 12-18 19:24 | +5 | BTC | DOWN | 0.64 | 0.69 | 0.18 |
| 12-18 19:24 | +10 stop | BNB | UP | 0.69 | 0.51 | -2.13 |
| 12-18 19:23 | +10 stop | XRP | UP | 0.59 | 0.80 | 1.81 |
| 12-18 19:23 | +10 | XRP | UP | 0.59 | 0.80 | 1.81 |
| 12-18 19:23 | +5 | XRP | UP | 0.59 | 0.80 | 1.81 |
| 12-18 19:23 | +10 stop | ETH | DOWN | 0.58 | 0.71 | 0.97 |
| 12-18 19:23 | +20 | ETH | DOWN | 0.58 | 0.78 | 1.69 |
| 12-18 19:23 | +15 | ETH | DOWN | 0.58 | 0.77 | 1.59 |
| 12-18 19:23 | +10 | ETH | DOWN | 0.58 | 0.71 | 0.97 |
| 12-18 19:23 | +5 | ETH | DOWN | 0.58 | 0.63 | 0.15 |
| 12-18 19:23 | +10 stop | DOGE | UP | 0.68 | 0.90 | 2.00 |
| 12-18 19:23 | +10 stop | XRP | DOWN | 0.51 | 0.64 | 0.95 |
| 12-18 19:23 | +20 | XRP | DOWN | 0.51 | yes | -5.28 |
| 12-18 19:23 | +15 | XRP | DOWN | 0.52 | yes | -5.38 |
| 12-18 19:23 | +10 | XRP | DOWN | 0.52 | 0.64 | 0.85 |
| 12-18 19:23 | +5 | XRP | DOWN | 0.52 | 0.64 | 0.85 |
| 12-18 19:22 | +10 stop | BNB | DOWN | 0.59 | 0.35 | -2.73 |
| 12-18 19:22 | +20 | BNB | DOWN | 0.59 | yes | -6.07 |
