# Range-Scalp Bot

*Updated Sat Dec 12 20:27 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 85399 | 74476 | 10923 (213) | 3 | $-23151.92 | -4.3% |
| **+10¢** | 63411 | 50630 | 12781 (266) | 3 | $-21857.17 | -5.5% |
| **+15¢** | 53069 | 39311 | 13758 (332) | 3 | $-19781.55 | -5.9% |
| **+20¢** | 47221 | 32750 | 14471 (408) | 5 | $-17909.87 | -6.0% |
| **+10¢ (15¢ stop)** | 103560 | 103277 | 283 (172) | 1 | $-38057.28 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-12 20:25 | +10 stop | BNB | UP | 0.69 | open |  |
| 12-12 20:25 | +20 | BNB | UP | 0.69 | open |  |
| 12-12 20:25 | +15 | BNB | UP | 0.69 | open |  |
| 12-12 20:25 | +10 | BNB | UP | 0.69 | open |  |
| 12-12 20:25 | +5 | BNB | UP | 0.69 | open |  |
| 12-12 20:24 | +10 stop | ETH | DOWN | 0.70 | 0.51 | -2.23 |
| 12-12 20:24 | +10 stop | BTC | UP | 0.68 | 0.78 | 0.71 |
| 12-12 20:24 | +20 | BTC | UP | 0.71 | open |  |
| 12-12 20:24 | +15 | BTC | UP | 0.71 | 0.87 | 1.37 |
| 12-12 20:24 | +10 | BTC | UP | 0.71 | 0.81 | 0.74 |
| 12-12 20:24 | +5 | BTC | UP | 0.71 | 0.78 | 0.42 |
| 12-12 20:24 | +10 stop | NEAR | UP | 0.67 | 0.51 | -1.94 |
| 12-12 20:24 | +20 | NEAR | UP | 0.67 | open |  |
| 12-12 20:24 | +15 | NEAR | UP | 0.67 | open |  |
| 12-12 20:24 | +10 | NEAR | UP | 0.67 | open |  |
| 12-12 20:24 | +5 | NEAR | UP | 0.67 | open |  |
| 12-12 20:23 | +10 stop | BNB | UP | 0.37 | 0.60 | 1.96 |
| 12-12 20:23 | +20 | BNB | UP | 0.37 | 0.60 | 1.96 |
| 12-12 20:23 | +15 | BNB | UP | 0.37 | 0.60 | 1.96 |
| 12-12 20:23 | +10 | BNB | UP | 0.37 | 0.60 | 1.96 |
| 12-12 20:23 | +5 | BNB | UP | 0.37 | 0.60 | 1.96 |
| 12-12 20:22 | +10 stop | SOL | DOWN | 0.63 | 0.83 | 1.73 |
| 12-12 20:21 | +10 stop | XRP | DOWN | 0.60 | 0.76 | 1.30 |
| 12-12 20:21 | +10 | ETH | UP | 0.66 | open |  |
| 12-12 20:21 | +10 stop | XRP | UP | 0.41 | 0.60 | 1.56 |
| 12-12 20:21 | +5 | ETH | UP | 0.71 | open |  |
| 12-12 20:20 | +10 stop | ETH | UP | 0.69 | 0.38 | -3.42 |
| 12-12 20:20 | +10 stop | SOL | UP | 0.62 | 0.40 | -2.54 |
| 12-12 20:20 | +10 stop | DOGE | UP | 0.64 | 0.31 | -3.62 |
| 12-12 20:19 | +10 stop | ETH | DOWN | 0.60 | 0.37 | -2.64 |
| 12-12 20:19 | +5 | XRP | DOWN | 0.68 | 0.76 | 0.51 |
| 12-12 20:19 | +5 | HYPE | UP | 0.68 | 0.74 | 0.30 |
| 12-12 20:19 | +10 stop | SOL | DOWN | 0.64 | 0.47 | -2.05 |
| 12-12 20:19 | +5 | BNB | UP | 0.61 | 0.75 | 1.09 |
| 12-12 20:17 | +10 stop | BTC | UP | 0.58 | 0.74 | 1.28 |
| 12-12 20:17 | +20 | BTC | UP | 0.58 | 0.79 | 1.80 |
| 12-12 20:17 | +15 | BTC | UP | 0.58 | 0.74 | 1.28 |
| 12-12 20:17 | +10 | BTC | UP | 0.58 | 0.74 | 1.28 |
| 12-12 20:17 | +5 | BTC | UP | 0.58 | 0.65 | 0.36 |
| 12-12 20:17 | +10 stop | ETH | UP | 0.59 | 0.43 | -1.95 |
