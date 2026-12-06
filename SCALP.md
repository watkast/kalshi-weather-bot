# Range-Scalp Bot

*Updated Sun Dec 06 01:28 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 79948 | 69722 | 10226 (183) | 0 | $-21776.26 | -4.3% |
| **+10¢** | 59453 | 47482 | 11971 (229) | 0 | $-20615.58 | -5.5% |
| **+15¢** | 49817 | 36935 | 12882 (290) | 0 | $-18521.93 | -5.9% |
| **+20¢** | 44349 | 30797 | 13552 (364) | 0 | $-16744.57 | -6.0% |
| **+10¢ (15¢ stop)** | 97206 | 96964 | 242 (145) | 0 | $-36028.91 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-06 01:15 | +10 stop | NEAR | UP | 0.62 | 0.75 | 0.99 |
| 12-06 01:15 | +20 | NEAR | UP | 0.62 | 0.84 | 1.93 |
| 12-06 01:15 | +15 | NEAR | UP | 0.62 | 0.81 | 1.62 |
| 12-06 01:15 | +10 | NEAR | UP | 0.62 | 0.75 | 0.99 |
| 12-06 01:15 | +5 | NEAR | UP | 0.62 | 0.67 | 0.17 |
| 12-06 01:15 | +10 stop | HYPE | UP | 0.62 | 0.74 | 0.89 |
| 12-06 01:15 | +20 | HYPE | UP | 0.59 | 0.80 | 1.81 |
| 12-06 01:15 | +15 | HYPE | UP | 0.60 | 0.78 | 1.50 |
| 12-06 01:15 | +10 | HYPE | UP | 0.60 | 0.74 | 1.09 |
| 12-06 01:15 | +5 | HYPE | UP | 0.58 | 0.67 | 0.56 |
| 12-06 01:12 | +10 stop | NEAR | DOWN | 0.45 | 0.61 | 1.25 |
| 12-06 01:10 | +10 stop | HYPE | DOWN | 0.58 | 0.35 | -2.64 |
| 12-06 01:10 | +10 stop | DOGE | DOWN | 0.65 | 0.16 | -5.16 |
| 12-06 01:10 | +10 stop | ZEC | UP | 0.59 | 0.72 | 0.98 |
| 12-06 01:09 | +10 stop | SOL | DOWN | 0.55 | 0.33 | -2.54 |
| 12-06 01:09 | +10 stop | ETH | DOWN | 0.68 | 0.52 | -1.94 |
| 12-06 01:09 | +10 stop | BNB | DOWN | 0.70 | 0.80 | 0.73 |
| 12-06 01:09 | +10 stop | XRP | DOWN | 0.69 | 0.12 | -5.93 |
| 12-06 01:08 | +5 | ZEC | UP | 0.62 | 0.72 | 0.68 |
| 12-06 01:08 | +10 stop | HYPE | UP | 0.53 | 0.38 | -1.85 |
| 12-06 01:08 | +5 | HYPE | UP | 0.53 | 0.64 | 0.75 |
| 12-06 01:07 | +10 stop | NEAR | UP | 0.46 | 0.59 | 0.99 |
| 12-06 01:07 | +10 stop | BNB | UP | 0.60 | 0.44 | -1.95 |
| 12-06 01:06 | +10 stop | BNB | UP | 0.54 | 0.65 | 0.76 |
| 12-06 01:06 | +10 stop | NEAR | DOWN | 0.65 | 0.38 | -3.03 |
| 12-06 01:05 | +10 stop | BTC | DOWN | 0.63 | 0.73 | 0.69 |
| 12-06 01:05 | +10 stop | ETH | UP | 0.62 | 0.46 | -1.95 |
| 12-06 01:04 | +5 | HYPE | UP | 0.50 | 0.59 | 0.55 |
| 12-06 01:04 | +10 stop | XRP | UP | 0.51 | 0.34 | -2.04 |
| 12-06 01:04 | +10 stop | SOL | UP | 0.56 | 0.41 | -1.85 |
| 12-06 01:04 | +10 stop | ZEC | UP | 0.68 | 0.50 | -2.13 |
| 12-06 01:04 | +20 | ZEC | UP | 0.68 | 0.92 | 2.21 |
| 12-06 01:04 | +15 | ZEC | UP | 0.68 | 0.92 | 2.21 |
| 12-06 01:04 | +10 | ZEC | UP | 0.68 | 0.92 | 2.21 |
| 12-06 01:04 | +5 | ZEC | UP | 0.67 | 0.73 | 0.32 |
| 12-06 01:04 | +5 | BNB | UP | 0.62 | 0.67 | 0.17 |
| 12-06 01:04 | +10 stop | DOGE | DOWN | 0.57 | 0.67 | 0.66 |
| 12-06 01:03 | +10 stop | HYPE | UP | 0.62 | 0.46 | -1.95 |
| 12-06 01:03 | +10 | HYPE | UP | 0.60 | 0.88 | 2.55 |
| 12-06 01:03 | +5 | HYPE | UP | 0.60 | 0.66 | 0.27 |
