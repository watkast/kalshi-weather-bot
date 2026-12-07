# Range-Scalp Bot

*Updated Mon Dec 07 17:24 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 81810 | 71340 | 10470 (194) | 3 | $-22264.54 | -4.3% |
| **+10¢** | 60799 | 48546 | 12253 (242) | 4 | $-21094.33 | -5.5% |
| **+15¢** | 50930 | 37748 | 13182 (306) | 4 | $-18968.54 | -5.9% |
| **+20¢** | 45325 | 31455 | 13870 (381) | 5 | $-17189.46 | -6.0% |
| **+10¢ (15¢ stop)** | 99388 | 99126 | 262 (156) | 0 | $-36697.07 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-07 17:21 | +10 stop | NEAR | DOWN | 0.62 | 0.72 | 0.68 |
| 12-07 17:21 | +10 stop | DOGE | DOWN | 0.69 | 0.84 | 1.25 |
| 12-07 17:21 | +10 stop | BNB | DOWN | 0.69 | 0.79 | 0.73 |
| 12-07 17:20 | +10 stop | BTC | DOWN | 0.68 | 0.82 | 1.13 |
| 12-07 17:19 | +10 stop | SOL | DOWN | 0.59 | 0.69 | 0.68 |
| 12-07 17:19 | +10 stop | ETH | UP | 0.54 | 0.39 | -1.85 |
| 12-07 17:19 | +10 stop | BNB | UP | 0.63 | 0.47 | -1.95 |
| 12-07 17:19 | +5 | BNB | UP | 0.63 | open |  |
| 12-07 17:19 | +10 stop | NEAR | UP | 0.54 | 0.30 | -2.73 |
| 12-07 17:19 | +10 stop | BTC | UP | 0.65 | 0.45 | -2.34 |
| 12-07 17:19 | +20 | BTC | UP | 0.65 | open |  |
| 12-07 17:19 | +15 | BTC | UP | 0.65 | open |  |
| 12-07 17:19 | +10 | BTC | UP | 0.66 | open |  |
| 12-07 17:19 | +5 | BTC | UP | 0.66 | open |  |
| 12-07 17:19 | +10 stop | DOGE | UP | 0.54 | 0.39 | -1.85 |
| 12-07 17:19 | +10 stop | HYPE | DOWN | 0.56 | 0.68 | 0.86 |
| 12-07 17:19 | +15 | HYPE | DOWN | 0.56 | 0.74 | 1.48 |
| 12-07 17:19 | +10 | HYPE | DOWN | 0.56 | 0.68 | 0.86 |
| 12-07 17:19 | +5 | HYPE | DOWN | 0.56 | 0.63 | 0.35 |
| 12-07 17:18 | +10 stop | ZEC | DOWN | 0.62 | 0.77 | 1.20 |
| 12-07 17:18 | +15 | ZEC | DOWN | 0.62 | 0.77 | 1.20 |
| 12-07 17:18 | +10 | ZEC | DOWN | 0.62 | 0.77 | 1.20 |
| 12-07 17:18 | +5 | ZEC | DOWN | 0.60 | 0.69 | 0.58 |
| 12-07 17:18 | +10 stop | XRP | DOWN | 0.63 | 0.73 | 0.69 |
| 12-07 17:17 | +10 stop | BNB | DOWN | 0.64 | 0.39 | -2.84 |
| 12-07 17:17 | +10 stop | DOGE | DOWN | 0.57 | 0.40 | -2.05 |
| 12-07 17:17 | +5 | XRP | DOWN | 0.63 | 0.70 | 0.38 |
| 12-07 17:17 | +10 stop | SOL | DOWN | 0.67 | 0.52 | -1.84 |
| 12-07 17:17 | +20 | SOL | DOWN | 0.67 | 0.87 | 1.76 |
| 12-07 17:17 | +15 | SOL | DOWN | 0.67 | 0.82 | 1.23 |
| 12-07 17:17 | +10 | SOL | DOWN | 0.68 | 0.79 | 0.86 |
| 12-07 17:17 | +5 | SOL | DOWN | 0.68 | 0.79 | 0.86 |
| 12-07 17:17 | +10 stop | NEAR | DOWN | 0.66 | 0.44 | -2.54 |
| 12-07 17:17 | +20 | NEAR | DOWN | 0.66 | open |  |
| 12-07 17:17 | +15 | NEAR | DOWN | 0.66 | 0.81 | 1.23 |
| 12-07 17:17 | +10 | NEAR | DOWN | 0.66 | 0.76 | 0.71 |
| 12-07 17:17 | +5 | NEAR | DOWN | 0.66 | 0.72 | 0.29 |
| 12-07 17:17 | +10 stop | ETH | DOWN | 0.61 | 0.43 | -2.15 |
| 12-07 17:17 | +20 | ETH | DOWN | 0.61 | 0.84 | 2.03 |
| 12-07 17:17 | +15 | ETH | DOWN | 0.61 | 0.77 | 1.30 |
