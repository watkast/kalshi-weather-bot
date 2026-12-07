# Range-Scalp Bot

*Updated Mon Dec 07 05:54 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 81481 | 71061 | 10420 (192) | 3 | $-22135.21 | -4.3% |
| **+10¢** | 60564 | 48369 | 12195 (240) | 5 | $-20951.87 | -5.5% |
| **+15¢** | 50738 | 37611 | 13127 (302) | 5 | $-18888.52 | -5.9% |
| **+20¢** | 45159 | 31347 | 13812 (376) | 5 | $-17107.79 | -6.0% |
| **+10¢ (15¢ stop)** | 98957 | 98702 | 255 (151) | 3 | $-36471.80 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-07 05:53 | +10 stop | ETH | DOWN | 0.59 | open |  |
| 12-07 05:52 | +5 | ETH | DOWN | 0.68 | open |  |
| 12-07 05:52 | +10 stop | XRP | DOWN | 0.67 | open |  |
| 12-07 05:52 | +10 | XRP | DOWN | 0.67 | open |  |
| 12-07 05:52 | +5 | XRP | DOWN | 0.69 | open |  |
| 12-07 05:52 | +5 | BNB | DOWN | 0.61 | 0.68 | 0.37 |
| 12-07 05:52 | +5 | XRP | DOWN | 0.62 | 0.67 | 0.17 |
| 12-07 05:51 | +10 stop | BNB | DOWN | 0.57 | 0.68 | 0.76 |
| 12-07 05:51 | +5 | ETH | DOWN | 0.59 | 0.64 | 0.16 |
| 12-07 05:51 | +5 | BNB | DOWN | 0.54 | 0.60 | 0.25 |
| 12-07 05:51 | +10 stop | BTC | UP | 0.67 | open |  |
| 12-07 05:51 | +20 | BTC | UP | 0.67 | open |  |
| 12-07 05:51 | +15 | BTC | UP | 0.67 | open |  |
| 12-07 05:51 | +5 | BTC | UP | 0.67 | 0.72 | 0.19 |
| 12-07 05:51 | +10 stop | XRP | DOWN | 0.56 | 0.67 | 0.76 |
| 12-07 05:51 | +10 | XRP | DOWN | 0.56 | 0.67 | 0.76 |
| 12-07 05:51 | +5 | XRP | DOWN | 0.56 | 0.62 | 0.25 |
| 12-07 05:50 | +5 | BNB | UP | 0.53 | 0.61 | 0.45 |
| 12-07 05:50 | +5 | XRP | UP | 0.47 | 0.64 | 1.32 |
| 12-07 05:49 | +5 | BNB | UP | 0.53 | 0.63 | 0.61 |
| 12-07 05:49 | +10 stop | DOGE | UP | 0.49 | 0.28 | -2.43 |
| 12-07 05:49 | +10 stop | XRP | UP | 0.54 | 0.64 | 0.65 |
| 12-07 05:49 | +20 | XRP | UP | 0.54 | open |  |
| 12-07 05:49 | +15 | XRP | UP | 0.54 | open |  |
| 12-07 05:49 | +10 | XRP | UP | 0.54 | 0.64 | 0.65 |
| 12-07 05:49 | +5 | XRP | UP | 0.54 | 0.59 | 0.15 |
| 12-07 05:49 | +10 stop | SOL | DOWN | 0.70 | 0.83 | 1.05 |
| 12-07 05:49 | +20 | SOL | DOWN | 0.70 | 0.90 | 1.79 |
| 12-07 05:49 | +15 | SOL | DOWN | 0.70 | 0.88 | 1.57 |
| 12-07 05:49 | +10 | SOL | DOWN | 0.70 | 0.83 | 1.05 |
| 12-07 05:49 | +5 | SOL | DOWN | 0.70 | 0.79 | 0.63 |
| 12-07 05:49 | +10 | BTC | UP | 0.71 | open |  |
| 12-07 05:48 | +10 stop | BNB | UP | 0.61 | 0.40 | -2.44 |
| 12-07 05:48 | +20 | BNB | UP | 0.61 | open |  |
| 12-07 05:48 | +15 | BNB | UP | 0.60 | open |  |
| 12-07 05:48 | +10 | BNB | UP | 0.60 | open |  |
| 12-07 05:48 | +5 | BNB | UP | 0.59 | 0.65 | 0.24 |
| 12-07 05:48 | +5 | BTC | UP | 0.66 | 0.72 | 0.29 |
| 12-07 05:47 | +10 stop | DOGE | DOWN | 0.55 | 0.38 | -2.04 |
| 12-07 05:47 | +5 | ETH | DOWN | 0.57 | 0.62 | 0.15 |
