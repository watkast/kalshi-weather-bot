# Range-Scalp Bot

*Updated Thu Dec 17 10:06 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 88228 | 76938 | 11290 (228) | 7 | $-23844.42 | -4.3% |
| **+10¢** | 65481 | 52287 | 13194 (283) | 7 | $-22393.60 | -5.4% |
| **+15¢** | 54808 | 40605 | 14203 (359) | 7 | $-20170.51 | -5.9% |
| **+20¢** | 48773 | 33832 | 14941 (440) | 8 | $-18218.79 | -6.0% |
| **+10¢ (15¢ stop)** | 106803 | 106500 | 303 (185) | 4 | $-38824.61 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 10:05 | +10 stop | HYPE | UP | 0.64 | open |  |
| 12-17 10:05 | +10 stop | DOGE | DOWN | 0.70 | open |  |
| 12-17 10:05 | +15 | DOGE | DOWN | 0.70 | open |  |
| 12-17 10:05 | +10 | DOGE | DOWN | 0.70 | open |  |
| 12-17 10:05 | +5 | DOGE | DOWN | 0.70 | open |  |
| 12-17 10:05 | +10 stop | NEAR | DOWN | 0.53 | open |  |
| 12-17 10:04 | +5 | DOGE | DOWN | 0.69 | 0.74 | 0.21 |
| 12-17 10:04 | +10 stop | BNB | UP | 0.61 | 0.71 | 0.68 |
| 12-17 10:04 | +20 | BNB | UP | 0.61 | 0.84 | 2.03 |
| 12-17 10:04 | +15 | BNB | UP | 0.61 | 0.84 | 2.03 |
| 12-17 10:04 | +10 | BNB | UP | 0.61 | 0.71 | 0.68 |
| 12-17 10:04 | +5 | BNB | UP | 0.61 | 0.71 | 0.68 |
| 12-17 10:04 | +5 | SOL | UP | 0.53 | 0.59 | 0.25 |
| 12-17 10:03 | +10 stop | ZEC | DOWN | 0.64 | 0.47 | -2.02 |
| 12-17 10:03 | +10 | ZEC | DOWN | 0.64 | open |  |
| 12-17 10:02 | +10 stop | DOGE | DOWN | 0.57 | 0.74 | 1.38 |
| 12-17 10:02 | +20 | DOGE | DOWN | 0.57 | open |  |
| 12-17 10:02 | +15 | DOGE | DOWN | 0.57 | 0.74 | 1.38 |
| 12-17 10:02 | +10 | DOGE | DOWN | 0.57 | 0.74 | 1.38 |
| 12-17 10:02 | +5 | DOGE | DOWN | 0.57 | 0.64 | 0.35 |
| 12-17 10:02 | +5 | ZEC | DOWN | 0.66 | open |  |
| 12-17 10:02 | +10 stop | XRP | UP | 0.57 | open |  |
| 12-17 10:02 | +10 stop | NEAR | UP | 0.58 | 0.43 | -1.86 |
| 12-17 10:02 | +20 | NEAR | UP | 0.58 | open |  |
| 12-17 10:02 | +15 | NEAR | UP | 0.58 | open |  |
| 12-17 10:02 | +10 | NEAR | UP | 0.58 | open |  |
| 12-17 10:02 | +5 | NEAR | UP | 0.58 | open |  |
| 12-17 10:02 | +10 stop | BTC | UP | 0.59 | 0.79 | 1.71 |
| 12-17 10:02 | +10 stop | SOL | UP | 0.59 | 0.75 | 1.29 |
| 12-17 10:02 | +20 | SOL | UP | 0.59 | 0.82 | 2.02 |
| 12-17 10:02 | +15 | SOL | UP | 0.59 | 0.75 | 1.29 |
| 12-17 10:02 | +10 | SOL | UP | 0.59 | 0.75 | 1.29 |
| 12-17 10:02 | +5 | SOL | UP | 0.59 | 0.65 | 0.27 |
| 12-17 10:01 | +10 stop | ZEC | DOWN | 0.50 | 0.64 | 1.05 |
| 12-17 10:01 | +20 | ZEC | DOWN | 0.50 | open |  |
| 12-17 10:01 | +15 | ZEC | DOWN | 0.50 | open |  |
| 12-17 10:01 | +10 | ZEC | DOWN | 0.50 | 0.64 | 1.05 |
| 12-17 10:01 | +5 | ZEC | DOWN | 0.50 | 0.59 | 0.55 |
| 12-17 10:01 | +10 stop | HYPE | UP | 0.66 | 0.47 | -2.24 |
| 12-17 10:01 | +20 | HYPE | UP | 0.68 | open |  |
