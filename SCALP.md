# Range-Scalp Bot

*Updated Sun Dec 27 11:05 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 103056 | 89944 | 13112 (270) | 5 | $-27402.66 | -4.2% |
| **+10¢** | 76170 | 60792 | 15378 (329) | 5 | $-26220.77 | -5.5% |
| **+15¢** | 63709 | 47187 | 16522 (413) | 5 | $-23426.08 | -5.9% |
| **+20¢** | 56679 | 39290 | 17389 (513) | 5 | $-21105.96 | -5.9% |
| **+10¢ (15¢ stop)** | 123998 | 123632 | 366 (219) | 0 | $-44094.38 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 11:02 | +10 stop | ZEC | UP | 0.57 | 0.69 | 0.89 |
| 12-27 11:02 | +20 | ZEC | UP | 0.57 | 0.80 | 2.03 |
| 12-27 11:02 | +15 | ZEC | UP | 0.57 | 0.75 | 1.50 |
| 12-27 11:02 | +10 | ZEC | UP | 0.57 | 0.69 | 0.89 |
| 12-27 11:02 | +5 | ZEC | UP | 0.57 | 0.62 | 0.17 |
| 12-27 11:02 | +10 stop | SOL | UP | 0.60 | 0.79 | 1.61 |
| 12-27 11:02 | +10 stop | ETH | UP | 0.61 | 0.83 | 1.93 |
| 12-27 11:02 | +20 | ETH | UP | 0.61 | 0.83 | 1.93 |
| 12-27 11:02 | +15 | ETH | UP | 0.61 | 0.83 | 1.93 |
| 12-27 11:02 | +10 | ETH | UP | 0.61 | 0.83 | 1.93 |
| 12-27 11:02 | +5 | ETH | UP | 0.61 | 0.69 | 0.48 |
| 12-27 11:02 | +5 | HYPE | DOWN | 0.56 | open |  |
| 12-27 11:01 | +10 stop | BTC | UP | 0.66 | 0.82 | 1.33 |
| 12-27 11:01 | +20 | BTC | UP | 0.66 | 0.87 | 1.86 |
| 12-27 11:01 | +15 | BTC | UP | 0.66 | 0.82 | 1.33 |
| 12-27 11:01 | +10 | BTC | UP | 0.66 | 0.82 | 1.33 |
| 12-27 11:01 | +5 | BTC | UP | 0.66 | 0.82 | 1.33 |
| 12-27 11:01 | +10 stop | HYPE | DOWN | 0.55 | 0.29 | -2.93 |
| 12-27 11:01 | +20 | HYPE | DOWN | 0.55 | open |  |
| 12-27 11:01 | +15 | HYPE | DOWN | 0.55 | open |  |
| 12-27 11:01 | +10 | HYPE | DOWN | 0.55 | open |  |
| 12-27 11:01 | +5 | HYPE | DOWN | 0.55 | 0.62 | 0.35 |
| 12-27 11:01 | +10 stop | XRP | UP | 0.67 | 0.77 | 0.71 |
| 12-27 11:01 | +20 | XRP | UP | 0.67 | 0.87 | 1.76 |
| 12-27 11:01 | +15 | XRP | UP | 0.67 | 0.84 | 1.44 |
| 12-27 11:01 | +10 | XRP | UP | 0.67 | 0.77 | 0.71 |
| 12-27 11:01 | +5 | XRP | UP | 0.67 | 0.76 | 0.61 |
| 12-27 11:01 | +10 stop | BNB | DOWN | 0.55 | 0.38 | -2.05 |
| 12-27 11:01 | +20 | BNB | DOWN | 0.53 | open |  |
| 12-27 11:01 | +15 | BNB | DOWN | 0.53 | open |  |
| 12-27 11:01 | +10 | BNB | DOWN | 0.53 | open |  |
| 12-27 11:01 | +5 | BNB | DOWN | 0.53 | open |  |
| 12-27 11:01 | +10 stop | DOGE | DOWN | 0.51 | 0.25 | -2.92 |
| 12-27 11:01 | +20 | DOGE | DOWN | 0.51 | open |  |
| 12-27 11:01 | +15 | DOGE | DOWN | 0.50 | open |  |
| 12-27 11:01 | +10 | DOGE | DOWN | 0.51 | open |  |
| 12-27 11:01 | +5 | DOGE | DOWN | 0.55 | open |  |
| 12-27 11:01 | +10 stop | NEAR | DOWN | 0.56 | 0.39 | -2.05 |
| 12-27 11:01 | +20 | NEAR | DOWN | 0.56 | open |  |
| 12-27 11:01 | +15 | NEAR | DOWN | 0.56 | open |  |
