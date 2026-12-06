# Range-Scalp Bot

*Updated Sun Dec 06 00:37 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 79905 | 69680 | 10225 (183) | 6 | $-21804.26 | -4.3% |
| **+10¢** | 59419 | 47450 | 11969 (229) | 8 | $-20650.66 | -5.5% |
| **+15¢** | 49786 | 36906 | 12880 (290) | 8 | $-18560.10 | -5.9% |
| **+20¢** | 44322 | 30772 | 13550 (364) | 8 | $-16786.28 | -6.0% |
| **+10¢ (15¢ stop)** | 97149 | 96907 | 242 (145) | 5 | $-35979.32 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-06 00:37 | +5 | ETH | UP | 0.64 | open |  |
| 12-06 00:37 | +10 | ZEC | DOWN | 0.67 | open |  |
| 12-06 00:37 | +5 | ZEC | DOWN | 0.67 | open |  |
| 12-06 00:37 | +10 stop | BTC | DOWN | 0.57 | open |  |
| 12-06 00:36 | +10 stop | ZEC | DOWN | 0.67 | open |  |
| 12-06 00:36 | +10 stop | NEAR | UP | 0.65 | open |  |
| 12-06 00:36 | +15 | NEAR | UP | 0.65 | open |  |
| 12-06 00:36 | +10 | NEAR | UP | 0.65 | open |  |
| 12-06 00:36 | +5 | NEAR | UP | 0.65 | open |  |
| 12-06 00:36 | +10 stop | ETH | UP | 0.56 | open |  |
| 12-06 00:36 | +10 | ETH | UP | 0.56 | open |  |
| 12-06 00:36 | +5 | ETH | UP | 0.56 | 0.63 | 0.35 |
| 12-06 00:36 | +10 stop | BNB | UP | 0.56 | open |  |
| 12-06 00:36 | +5 | BNB | UP | 0.56 | open |  |
| 12-06 00:36 | +10 stop | ZEC | UP | 0.48 | 0.64 | 1.25 |
| 12-06 00:36 | +10 stop | XRP | UP | 0.44 | 0.57 | 0.94 |
| 12-06 00:36 | +5 | XRP | UP | 0.44 | 0.57 | 0.94 |
| 12-06 00:36 | +10 stop | DOGE | UP | 0.42 | 0.58 | 1.24 |
| 12-06 00:36 | +10 stop | BTC | UP | 0.50 | 0.35 | -1.84 |
| 12-06 00:35 | +10 stop | BNB | UP | 0.61 | 0.71 | 0.68 |
| 12-06 00:35 | +10 stop | ETH | UP | 0.65 | 0.78 | 1.01 |
| 12-06 00:35 | +10 stop | ZEC | DOWN | 0.58 | 0.39 | -2.25 |
| 12-06 00:34 | +10 stop | BNB | DOWN | 0.46 | 0.56 | 0.64 |
| 12-06 00:34 | +10 stop | XRP | DOWN | 0.51 | 0.32 | -2.24 |
| 12-06 00:34 | +10 stop | BTC | DOWN | 0.69 | 0.53 | -1.93 |
| 12-06 00:34 | +20 | BTC | DOWN | 0.69 | open |  |
| 12-06 00:34 | +15 | BTC | DOWN | 0.69 | open |  |
| 12-06 00:34 | +10 | BTC | DOWN | 0.68 | open |  |
| 12-06 00:34 | +5 | BTC | DOWN | 0.68 | open |  |
| 12-06 00:34 | +5 | NEAR | UP | 0.63 | 0.68 | 0.17 |
| 12-06 00:34 | +10 stop | DOGE | DOWN | 0.67 | 0.44 | -2.64 |
| 12-06 00:33 | +10 stop | HYPE | UP | 0.60 | 0.81 | 1.82 |
| 12-06 00:33 | +5 | HYPE | UP | 0.64 | 0.81 | 1.42 |
| 12-06 00:33 | +10 stop | ZEC | UP | 0.58 | 0.43 | -1.86 |
| 12-06 00:32 | +10 stop | BNB | UP | 0.64 | 0.43 | -2.45 |
| 12-06 00:32 | +10 stop | DOGE | UP | 0.58 | 0.42 | -1.96 |
| 12-06 00:32 | +10 stop | HYPE | DOWN | 0.54 | 0.34 | -2.34 |
| 12-06 00:32 | +20 | HYPE | DOWN | 0.54 | open |  |
| 12-06 00:32 | +15 | HYPE | DOWN | 0.54 | open |  |
| 12-06 00:32 | +10 | HYPE | DOWN | 0.54 | open |  |
