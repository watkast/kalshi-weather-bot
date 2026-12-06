# Range-Scalp Bot

*Updated Sun Dec 06 01:59 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 79994 | 69766 | 10228 (183) | 1 | $-21754.55 | -4.3% |
| **+10¢** | 59485 | 47512 | 11973 (229) | 2 | $-20589.97 | -5.5% |
| **+15¢** | 49842 | 36958 | 12884 (290) | 2 | $-18496.68 | -5.9% |
| **+20¢** | 44370 | 30816 | 13554 (364) | 3 | $-16718.12 | -6.0% |
| **+10¢ (15¢ stop)** | 97259 | 97017 | 242 (145) | 0 | $-36030.77 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-06 01:57 | +10 stop | BTC | UP | 0.69 | 0.84 | 1.25 |
| 12-06 01:57 | +20 | BTC | UP | 0.69 | 0.98 | 2.78 |
| 12-06 01:57 | +15 | BTC | UP | 0.69 | 0.84 | 1.25 |
| 12-06 01:57 | +10 | BTC | UP | 0.68 | 0.84 | 1.34 |
| 12-06 01:57 | +5 | BTC | UP | 0.68 | 0.84 | 1.34 |
| 12-06 01:57 | +10 stop | XRP | DOWN | 0.41 | 0.59 | 1.46 |
| 12-06 01:57 | +20 | XRP | DOWN | 0.41 | open |  |
| 12-06 01:57 | +15 | XRP | DOWN | 0.40 | 0.59 | 1.56 |
| 12-06 01:57 | +10 | XRP | DOWN | 0.40 | 0.59 | 1.56 |
| 12-06 01:57 | +5 | XRP | DOWN | 0.40 | 0.59 | 1.56 |
| 12-06 01:56 | +10 stop | HYPE | UP | 0.67 | 0.79 | 0.92 |
| 12-06 01:56 | +10 | HYPE | UP | 0.67 | 0.79 | 0.92 |
| 12-06 01:56 | +5 | HYPE | UP | 0.67 | 0.79 | 0.92 |
| 12-06 01:55 | +10 stop | SOL | UP | 0.66 | 0.76 | 0.71 |
| 12-06 01:55 | +10 stop | BNB | DOWN | 0.64 | 0.24 | -4.30 |
| 12-06 01:55 | +5 | BNB | DOWN | 0.61 | 0.67 | 0.28 |
| 12-06 01:55 | +10 stop | NEAR | UP | 0.70 | 0.80 | 0.73 |
| 12-06 01:55 | +10 stop | NEAR | UP | 0.57 | 0.68 | 0.76 |
| 12-06 01:55 | +10 stop | HYPE | UP | 0.47 | 0.62 | 1.12 |
| 12-06 01:55 | +10 | HYPE | UP | 0.48 | 0.62 | 1.02 |
| 12-06 01:55 | +5 | HYPE | UP | 0.48 | 0.62 | 1.02 |
| 12-06 01:54 | +10 stop | ETH | DOWN | 0.64 | 0.79 | 1.21 |
| 12-06 01:54 | +10 stop | SOL | UP | 0.71 | 0.50 | -2.43 |
| 12-06 01:54 | +10 stop | ZEC | DOWN | 0.53 | 0.72 | 1.57 |
| 12-06 01:54 | +20 | ZEC | DOWN | 0.51 | 0.72 | 1.77 |
| 12-06 01:54 | +15 | ZEC | DOWN | 0.50 | 0.72 | 1.87 |
| 12-06 01:54 | +10 | ZEC | DOWN | 0.50 | 0.61 | 0.75 |
| 12-06 01:54 | +5 | ZEC | DOWN | 0.50 | 0.58 | 0.44 |
| 12-06 01:54 | +5 | BNB | DOWN | 0.45 | 0.54 | 0.59 |
| 12-06 01:53 | +10 stop | NEAR | UP | 0.58 | 0.68 | 0.66 |
| 12-06 01:52 | +10 stop | BNB | DOWN | 0.69 | 0.54 | -1.83 |
| 12-06 01:52 | +20 | BNB | DOWN | 0.69 | open |  |
| 12-06 01:52 | +5 | BNB | DOWN | 0.69 | 0.74 | 0.21 |
| 12-06 01:51 | +10 stop | SOL | DOWN | 0.67 | 0.42 | -2.80 |
| 12-06 01:51 | +10 | SOL | DOWN | 0.67 | open |  |
| 12-06 01:51 | +5 | SOL | DOWN | 0.67 | open |  |
| 12-06 01:51 | +5 | ZEC | DOWN | 0.59 | 0.73 | 1.09 |
| 12-06 01:51 | +10 stop | ZEC | DOWN | 0.63 | 0.73 | 0.69 |
| 12-06 01:50 | +10 stop | ZEC | UP | 0.53 | 0.63 | 0.65 |
| 12-06 01:50 | +10 stop | BTC | DOWN | 0.69 | 0.80 | 0.83 |
