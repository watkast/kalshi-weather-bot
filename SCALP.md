# Range-Scalp Bot

*Updated Mon Dec 07 05:44 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 81459 | 71043 | 10416 (192) | 4 | $-22115.71 | -4.3% |
| **+10¢** | 60553 | 48363 | 12190 (240) | 5 | $-20925.90 | -5.5% |
| **+15¢** | 50729 | 37607 | 13122 (302) | 5 | $-18864.11 | -5.9% |
| **+20¢** | 45150 | 31343 | 13807 (376) | 5 | $-17085.22 | -6.0% |
| **+10¢ (15¢ stop)** | 98945 | 98690 | 255 (151) | 0 | $-36466.60 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-07 05:40 | +10 stop | ETH | DOWN | 0.67 | 0.79 | 0.92 |
| 12-07 05:38 | +10 stop | ETH | DOWN | 0.63 | 0.73 | 0.69 |
| 12-07 05:37 | +10 stop | ETH | UP | 0.63 | 0.40 | -2.64 |
| 12-07 05:36 | +10 stop | XRP | DOWN | 0.61 | 0.71 | 0.68 |
| 12-07 05:36 | +10 stop | BTC | DOWN | 0.71 | 0.84 | 1.05 |
| 12-07 05:35 | +5 | XRP | UP | 0.58 | open |  |
| 12-07 05:35 | +10 stop | ETH | UP | 0.68 | 0.52 | -1.94 |
| 12-07 05:35 | +10 | ETH | UP | 0.68 | open |  |
| 12-07 05:35 | +5 | ETH | UP | 0.68 | open |  |
| 12-07 05:35 | +5 | BNB | DOWN | 0.63 | 0.79 | 1.31 |
| 12-07 05:35 | +10 stop | NEAR | DOWN | 0.53 | 0.69 | 1.27 |
| 12-07 05:34 | +5 | BNB | DOWN | 0.64 | 0.71 | 0.38 |
| 12-07 05:34 | +10 stop | BTC | DOWN | 0.56 | 0.67 | 0.76 |
| 12-07 05:33 | +5 | DOGE | DOWN | 0.65 | 0.78 | 1.01 |
| 12-07 05:33 | +10 stop | SOL | DOWN | 0.71 | 0.41 | -3.32 |
| 12-07 05:33 | +10 | SOL | DOWN | 0.71 | 0.86 | 1.26 |
| 12-07 05:33 | +10 stop | BNB | DOWN | 0.69 | 0.79 | 0.73 |
| 12-07 05:33 | +10 stop | DOGE | UP | 0.49 | 0.34 | -1.84 |
| 12-07 05:33 | +10 | DOGE | UP | 0.49 | open |  |
| 12-07 05:33 | +5 | DOGE | UP | 0.49 | 0.56 | 0.34 |
| 12-07 05:33 | +5 | SOL | DOWN | 0.58 | 0.65 | 0.36 |
| 12-07 05:33 | +5 | XRP | UP | 0.58 | 0.63 | 0.15 |
| 12-07 05:32 | +10 | XRP | UP | 0.60 | open |  |
| 12-07 05:32 | +10 stop | BNB | UP | 0.44 | 0.55 | 0.74 |
| 12-07 05:32 | +10 stop | ZEC | DOWN | 0.70 | 0.81 | 0.84 |
| 12-07 05:32 | +10 | ZEC | DOWN | 0.70 | 0.81 | 0.84 |
| 12-07 05:32 | +5 | ZEC | DOWN | 0.70 | 0.81 | 0.84 |
| 12-07 05:32 | +5 | XRP | UP | 0.57 | 0.67 | 0.66 |
| 12-07 05:32 | +10 stop | DOGE | UP | 0.57 | 0.67 | 0.66 |
| 12-07 05:32 | +20 | DOGE | UP | 0.57 | open |  |
| 12-07 05:32 | +15 | DOGE | UP | 0.57 | open |  |
| 12-07 05:32 | +10 | DOGE | UP | 0.57 | 0.67 | 0.66 |
| 12-07 05:32 | +5 | DOGE | UP | 0.57 | 0.67 | 0.66 |
| 12-07 05:32 | +5 | HYPE | DOWN | 0.60 | 0.66 | 0.27 |
| 12-07 05:32 | +10 stop | SOL | DOWN | 0.50 | 0.60 | 0.65 |
| 12-07 05:32 | +20 | SOL | DOWN | 0.50 | 0.70 | 1.67 |
| 12-07 05:32 | +15 | SOL | DOWN | 0.50 | 0.65 | 1.16 |
| 12-07 05:32 | +10 | SOL | DOWN | 0.50 | 0.60 | 0.65 |
| 12-07 05:32 | +5 | SOL | DOWN | 0.50 | 0.58 | 0.44 |
| 12-07 05:31 | +10 stop | ZEC | DOWN | 0.57 | 0.68 | 0.76 |
