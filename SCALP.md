# Range-Scalp Bot

*Updated Thu Dec 31 03:51 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 107721 | 93978 | 13743 (283) | 3 | $-28930.65 | -4.3% |
| **+10¢** | 79638 | 63530 | 16108 (352) | 4 | $-27568.10 | -5.5% |
| **+15¢** | 66612 | 49296 | 17316 (443) | 4 | $-24703.23 | -5.9% |
| **+20¢** | 59275 | 41061 | 18214 (545) | 4 | $-22233.46 | -6.0% |
| **+10¢ (15¢ stop)** | 129533 | 129145 | 388 (233) | 0 | $-45782.68 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 03:50 | +10 stop | NEAR | UP | 0.61 | 0.41 | -2.34 |
| 12-31 03:50 | +15 | NEAR | UP | 0.61 | open |  |
| 12-31 03:50 | +10 | NEAR | UP | 0.61 | open |  |
| 12-31 03:50 | +5 | NEAR | UP | 0.60 | open |  |
| 12-31 03:49 | +5 | ETH | UP | 0.59 | 0.71 | 0.88 |
| 12-31 03:49 | +10 stop | SOL | UP | 0.61 | 0.76 | 1.20 |
| 12-31 03:48 | +5 | BNB | DOWN | 0.44 | 0.65 | 1.76 |
| 12-31 03:48 | +10 stop | BTC | DOWN | 0.61 | 0.32 | -3.23 |
| 12-31 03:48 | +20 | BTC | DOWN | 0.61 | open |  |
| 12-31 03:48 | +15 | BTC | DOWN | 0.61 | open |  |
| 12-31 03:48 | +10 | BTC | DOWN | 0.61 | open |  |
| 12-31 03:48 | +5 | BTC | DOWN | 0.61 | open |  |
| 12-31 03:48 | +10 stop | SOL | DOWN | 0.53 | 0.36 | -2.05 |
| 12-31 03:48 | +20 | SOL | DOWN | 0.54 | open |  |
| 12-31 03:48 | +15 | SOL | DOWN | 0.53 | open |  |
| 12-31 03:48 | +10 | SOL | DOWN | 0.53 | open |  |
| 12-31 03:48 | +5 | SOL | DOWN | 0.54 | open |  |
| 12-31 03:48 | +5 | ETH | UP | 0.59 | 0.64 | 0.16 |
| 12-31 03:46 | +10 stop | BNB | DOWN | 0.62 | 0.43 | -2.25 |
| 12-31 03:46 | +20 | BNB | DOWN | 0.58 | open |  |
| 12-31 03:46 | +15 | BNB | DOWN | 0.58 | open |  |
| 12-31 03:46 | +10 | BNB | DOWN | 0.58 | open |  |
| 12-31 03:46 | +5 | BNB | DOWN | 0.58 | 0.63 | 0.19 |
| 12-31 03:46 | +10 stop | DOGE | UP | 0.60 | 0.71 | 0.78 |
| 12-31 03:46 | +20 | DOGE | UP | 0.61 | 0.87 | 2.35 |
| 12-31 03:46 | +15 | DOGE | UP | 0.61 | 0.78 | 1.40 |
| 12-31 03:46 | +10 | DOGE | UP | 0.61 | 0.71 | 0.68 |
| 12-31 03:46 | +5 | DOGE | UP | 0.61 | 0.71 | 0.68 |
| 12-31 03:46 | +10 stop | ETH | UP | 0.63 | 0.84 | 1.83 |
| 12-31 03:46 | +20 | ETH | UP | 0.63 | 0.84 | 1.83 |
| 12-31 03:46 | +15 | ETH | UP | 0.63 | 0.84 | 1.83 |
| 12-31 03:46 | +10 | ETH | UP | 0.64 | 0.84 | 1.73 |
| 12-31 03:46 | +5 | ETH | UP | 0.63 | 0.69 | 0.28 |
| 12-31 03:46 | +10 stop | NEAR | UP | 0.60 | 0.75 | 1.19 |
| 12-31 03:46 | +20 | NEAR | UP | 0.60 | open |  |
| 12-31 03:46 | +15 | NEAR | UP | 0.60 | 0.75 | 1.19 |
| 12-31 03:46 | +10 | NEAR | UP | 0.60 | 0.75 | 1.19 |
| 12-31 03:46 | +5 | NEAR | UP | 0.60 | 0.75 | 1.19 |
| 12-31 03:46 | +10 stop | XRP | UP | 0.59 | 0.70 | 0.78 |
| 12-31 03:46 | +20 | XRP | UP | 0.59 | 0.86 | 2.44 |
