# Range-Scalp Bot

*Updated Mon Dec 21 19:55 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 95112 | 82965 | 12147 (248) | 5 | $-25536.96 | -4.3% |
| **+10¢** | 70449 | 56238 | 14211 (304) | 5 | $-24188.16 | -5.5% |
| **+15¢** | 58954 | 43671 | 15283 (386) | 5 | $-21660.72 | -5.9% |
| **+20¢** | 52431 | 36360 | 16071 (473) | 5 | $-19523.54 | -5.9% |
| **+10¢ (15¢ stop)** | 114880 | 114552 | 328 (198) | 3 | $-41549.74 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-21 19:54 | +10 stop | ETH | UP | 0.60 | open |  |
| 12-21 19:54 | +5 | ETH | UP | 0.60 | open |  |
| 12-21 19:54 | +10 stop | BNB | UP | 0.65 | open |  |
| 12-21 19:54 | +10 stop | ETH | DOWN | 0.43 | 0.59 | 1.25 |
| 12-21 19:54 | +5 | ETH | DOWN | 0.43 | 0.59 | 1.25 |
| 12-21 19:53 | +10 stop | BTC | UP | 0.47 | 0.71 | 2.07 |
| 12-21 19:53 | +20 | BTC | UP | 0.46 | 0.71 | 2.17 |
| 12-21 19:53 | +15 | BTC | UP | 0.46 | 0.71 | 2.17 |
| 12-21 19:53 | +10 | BTC | UP | 0.46 | 0.71 | 2.17 |
| 12-21 19:53 | +5 | BTC | UP | 0.46 | 0.71 | 2.17 |
| 12-21 19:53 | +10 stop | BNB | UP | 0.68 | 0.36 | -3.53 |
| 12-21 19:53 | +20 | BNB | UP | 0.68 | open |  |
| 12-21 19:53 | +15 | BNB | UP | 0.68 | open |  |
| 12-21 19:53 | +10 | BNB | UP | 0.68 | open |  |
| 12-21 19:53 | +5 | BNB | UP | 0.68 | open |  |
| 12-21 19:52 | +10 stop | NEAR | DOWN | 0.62 | 0.39 | -2.64 |
| 12-21 19:52 | +15 | NEAR | DOWN | 0.62 | open |  |
| 12-21 19:52 | +10 | NEAR | DOWN | 0.62 | open |  |
| 12-21 19:52 | +5 | NEAR | DOWN | 0.62 | open |  |
| 12-21 19:52 | +10 stop | ZEC | DOWN | 0.66 | open |  |
| 12-21 19:50 | +5 | BTC | UP | 0.69 | 0.74 | 0.21 |
| 12-21 19:49 | +5 | BNB | UP | 0.69 | 0.75 | 0.31 |
| 12-21 19:49 | +10 stop | ETH | UP | 0.71 | 0.39 | -3.52 |
| 12-21 19:49 | +15 | ETH | UP | 0.71 | open |  |
| 12-21 19:49 | +10 | ETH | UP | 0.71 | open |  |
| 12-21 19:49 | +5 | ETH | UP | 0.71 | 0.76 | 0.22 |
| 12-21 19:49 | +10 stop | DOGE | DOWN | 0.64 | 0.74 | 0.69 |
| 12-21 19:49 | +5 | BTC | UP | 0.57 | 0.64 | 0.35 |
| 12-21 19:49 | +10 stop | NEAR | DOWN | 0.57 | 0.73 | 1.30 |
| 12-21 19:49 | +15 | NEAR | DOWN | 0.57 | 0.73 | 1.30 |
| 12-21 19:49 | +10 | NEAR | DOWN | 0.57 | 0.73 | 1.30 |
| 12-21 19:49 | +5 | NEAR | DOWN | 0.57 | 0.65 | 0.48 |
| 12-21 19:49 | +10 stop | XRP | UP | 0.66 | 0.76 | 0.71 |
| 12-21 19:49 | +20 | XRP | UP | 0.66 | 0.86 | 1.75 |
| 12-21 19:49 | +15 | XRP | UP | 0.66 | 0.85 | 1.65 |
| 12-21 19:49 | +10 | XRP | UP | 0.66 | 0.76 | 0.71 |
| 12-21 19:49 | +5 | XRP | UP | 0.66 | 0.71 | 0.19 |
| 12-21 19:48 | +5 | BTC | UP | 0.59 | 0.66 | 0.37 |
| 12-21 19:48 | +10 stop | BNB | UP | 0.61 | 0.72 | 0.78 |
| 12-21 19:48 | +15 | BNB | UP | 0.61 | 0.76 | 1.20 |
