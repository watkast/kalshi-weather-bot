# Range-Scalp Bot

*Updated Fri Dec 18 01:55 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 89222 | 77818 | 11404 (230) | 5 | $-24043.20 | -4.3% |
| **+10¢** | 66193 | 52857 | 13336 (286) | 5 | $-22612.90 | -5.4% |
| **+15¢** | 55409 | 41060 | 14349 (363) | 6 | $-20310.31 | -5.8% |
| **+20¢** | 49306 | 34221 | 15085 (445) | 6 | $-18241.10 | -5.9% |
| **+10¢ (15¢ stop)** | 107986 | 107681 | 305 (185) | 0 | $-39283.31 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-18 01:54 | +10 stop | XRP | UP | 0.41 | 0.67 | 2.27 |
| 12-18 01:54 | +10 stop | BNB | DOWN | 0.63 | 0.74 | 0.79 |
| 12-18 01:54 | +10 stop | NEAR | DOWN | 0.65 | 0.75 | 0.70 |
| 12-18 01:54 | +10 stop | ZEC | UP | 0.71 | 0.51 | -2.33 |
| 12-18 01:53 | +10 stop | HYPE | DOWN | 0.65 | 0.48 | -2.04 |
| 12-18 01:53 | +10 stop | ETH | DOWN | 0.63 | 0.74 | 0.79 |
| 12-18 01:53 | +10 stop | XRP | UP | 0.55 | 0.66 | 0.76 |
| 12-18 01:53 | +10 stop | NEAR | UP | 0.66 | 0.50 | -1.94 |
| 12-18 01:53 | +10 | NEAR | UP | 0.66 | open |  |
| 12-18 01:53 | +5 | BNB | UP | 0.56 | open |  |
| 12-18 01:52 | +10 stop | SOL | DOWN | 0.60 | 0.82 | 1.92 |
| 12-18 01:52 | +10 stop | BNB | UP | 0.53 | 0.35 | -2.14 |
| 12-18 01:52 | +5 | BNB | UP | 0.53 | 0.58 | 0.14 |
| 12-18 01:52 | +10 stop | DOGE | DOWN | 0.68 | 0.78 | 0.71 |
| 12-18 01:52 | +10 | DOGE | DOWN | 0.68 | 0.78 | 0.71 |
| 12-18 01:52 | +5 | DOGE | DOWN | 0.68 | 0.75 | 0.40 |
| 12-18 01:51 | +10 stop | XRP | DOWN | 0.65 | 0.41 | -2.73 |
| 12-18 01:51 | +10 | XRP | DOWN | 0.65 | 0.77 | 0.91 |
| 12-18 01:51 | +10 stop | BTC | DOWN | 0.65 | 0.44 | -2.44 |
| 12-18 01:51 | +10 | BTC | DOWN | 0.65 | 0.78 | 1.01 |
| 12-18 01:51 | +5 | BTC | DOWN | 0.65 | 0.78 | 1.01 |
| 12-18 01:51 | +10 stop | ETH | DOWN | 0.70 | 0.50 | -2.33 |
| 12-18 01:51 | +10 stop | SOL | DOWN | 0.68 | 0.51 | -2.04 |
| 12-18 01:51 | +10 stop | BNB | DOWN | 0.68 | 0.35 | -3.62 |
| 12-18 01:50 | +10 stop | ZEC | UP | 0.59 | 0.79 | 1.71 |
| 12-18 01:50 | +5 | XRP | DOWN | 0.67 | 0.72 | 0.19 |
| 12-18 01:50 | +10 stop | HYPE | UP | 0.53 | 0.37 | -1.95 |
| 12-18 01:50 | +5 | NEAR | UP | 0.70 | open |  |
| 12-18 01:50 | +10 stop | XRP | DOWN | 0.60 | 0.71 | 0.78 |
| 12-18 01:50 | +20 | XRP | DOWN | 0.60 | 0.80 | 1.71 |
| 12-18 01:50 | +15 | XRP | DOWN | 0.60 | 0.77 | 1.40 |
| 12-18 01:50 | +10 | XRP | DOWN | 0.60 | 0.71 | 0.78 |
| 12-18 01:50 | +5 | XRP | DOWN | 0.60 | 0.67 | 0.37 |
| 12-18 01:50 | +10 stop | DOGE | DOWN | 0.68 | 0.78 | 0.71 |
| 12-18 01:50 | +20 | DOGE | DOWN | 0.68 | 0.92 | 2.16 |
| 12-18 01:50 | +15 | DOGE | DOWN | 0.68 | 0.83 | 1.24 |
| 12-18 01:50 | +10 | DOGE | DOWN | 0.68 | 0.78 | 0.71 |
| 12-18 01:50 | +5 | DOGE | DOWN | 0.68 | 0.73 | 0.20 |
| 12-18 01:49 | +5 | NEAR | UP | 0.64 | 0.69 | 0.18 |
| 12-18 01:49 | +10 stop | BNB | UP | 0.45 | 0.55 | 0.64 |
