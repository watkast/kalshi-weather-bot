# Range-Scalp Bot

*Updated Sun Dec 06 03:10 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 80082 | 69844 | 10238 (183) | 7 | $-21768.33 | -4.3% |
| **+10¢** | 59549 | 47566 | 11983 (229) | 8 | $-20593.22 | -5.5% |
| **+15¢** | 49893 | 36999 | 12894 (290) | 9 | $-18497.97 | -5.9% |
| **+20¢** | 44412 | 30844 | 13568 (364) | 9 | $-16748.00 | -6.0% |
| **+10¢ (15¢ stop)** | 97368 | 97126 | 242 (145) | 0 | $-36099.28 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-06 03:09 | +10 stop | SOL | DOWN | 0.36 | 0.55 | 1.55 |
| 12-06 03:08 | +10 stop | XRP | DOWN | 0.66 | 0.19 | -4.97 |
| 12-06 03:08 | +20 | XRP | DOWN | 0.66 | open |  |
| 12-06 03:08 | +15 | XRP | DOWN | 0.67 | open |  |
| 12-06 03:08 | +10 | XRP | DOWN | 0.67 | open |  |
| 12-06 03:08 | +5 | XRP | DOWN | 0.67 | open |  |
| 12-06 03:07 | +10 stop | SOL | UP | 0.60 | 0.42 | -2.15 |
| 12-06 03:07 | +10 | SOL | UP | 0.60 | 0.73 | 0.99 |
| 12-06 03:07 | +5 | SOL | UP | 0.60 | 0.73 | 0.99 |
| 12-06 03:07 | +10 stop | NEAR | UP | 0.62 | 0.72 | 0.68 |
| 12-06 03:07 | +10 stop | SOL | DOWN | 0.38 | 0.63 | 2.16 |
| 12-06 03:07 | +10 | SOL | DOWN | 0.37 | 0.63 | 2.26 |
| 12-06 03:07 | +5 | SOL | DOWN | 0.37 | 0.63 | 2.26 |
| 12-06 03:06 | +10 stop | HYPE | UP | 0.60 | 0.77 | 1.40 |
| 12-06 03:06 | +5 | HYPE | UP | 0.60 | 0.77 | 1.40 |
| 12-06 03:06 | +10 stop | BTC | DOWN | 0.64 | 0.46 | -2.15 |
| 12-06 03:06 | +10 stop | ZEC | UP | 0.68 | 0.84 | 1.34 |
| 12-06 03:06 | +5 | HYPE | DOWN | 0.46 | 0.55 | 0.54 |
| 12-06 03:05 | +10 stop | BNB | UP | 0.71 | 0.86 | 1.26 |
| 12-06 03:05 | +5 | HYPE | DOWN | 0.57 | 0.63 | 0.25 |
| 12-06 03:05 | +10 stop | NEAR | DOWN | 0.65 | 0.39 | -2.93 |
| 12-06 03:05 | +20 | NEAR | DOWN | 0.65 | open |  |
| 12-06 03:05 | +15 | NEAR | DOWN | 0.65 | open |  |
| 12-06 03:05 | +10 | NEAR | DOWN | 0.65 | open |  |
| 12-06 03:05 | +5 | NEAR | DOWN | 0.65 | open |  |
| 12-06 03:04 | +10 stop | ZEC | UP | 0.50 | 0.64 | 1.05 |
| 12-06 03:04 | +10 stop | ETH | UP | 0.61 | 0.78 | 1.40 |
| 12-06 03:04 | +5 | HYPE | DOWN | 0.59 | 0.66 | 0.37 |
| 12-06 03:03 | +5 | HYPE | DOWN | 0.59 | 0.68 | 0.57 |
| 12-06 03:02 | +5 | BNB | DOWN | 0.68 | open |  |
| 12-06 03:02 | +10 stop | ZEC | DOWN | 0.67 | 0.45 | -2.54 |
| 12-06 03:02 | +20 | ZEC | DOWN | 0.67 | open |  |
| 12-06 03:02 | +15 | ZEC | DOWN | 0.67 | open |  |
| 12-06 03:02 | +10 | ZEC | DOWN | 0.67 | open |  |
| 12-06 03:02 | +5 | ZEC | DOWN | 0.67 | open |  |
| 12-06 03:01 | +10 stop | ETH | DOWN | 0.64 | 0.44 | -2.35 |
| 12-06 03:01 | +20 | ETH | DOWN | 0.65 | open |  |
| 12-06 03:01 | +15 | ETH | DOWN | 0.65 | open |  |
| 12-06 03:01 | +10 | ETH | DOWN | 0.65 | open |  |
| 12-06 03:01 | +5 | ETH | DOWN | 0.65 | open |  |
