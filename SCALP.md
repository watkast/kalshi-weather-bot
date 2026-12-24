# Range-Scalp Bot

*Updated Thu Dec 24 02:42 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 98173 | 85650 | 12523 (251) | 2 | $-26388.94 | -4.3% |
| **+10¢** | 72657 | 57994 | 14663 (307) | 2 | $-25060.80 | -5.5% |
| **+15¢** | 60828 | 45056 | 15772 (391) | 2 | $-22446.39 | -5.9% |
| **+20¢** | 54090 | 37501 | 16589 (485) | 2 | $-20225.96 | -6.0% |
| **+10¢ (15¢ stop)** | 118400 | 118057 | 343 (203) | 0 | $-42599.97 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-24 02:41 | +5 | XRP | UP | 0.70 | open |  |
| 12-24 02:41 | +5 | SOL | DOWN | 0.60 | 0.74 | 1.09 |
| 12-24 02:41 | +10 stop | SOL | DOWN | 0.56 | 0.74 | 1.48 |
| 12-24 02:41 | +15 | SOL | DOWN | 0.56 | 0.74 | 1.48 |
| 12-24 02:41 | +10 | SOL | DOWN | 0.56 | 0.74 | 1.48 |
| 12-24 02:41 | +5 | SOL | DOWN | 0.56 | 0.63 | 0.35 |
| 12-24 02:40 | +10 stop | XRP | DOWN | 0.50 | 0.34 | -1.94 |
| 12-24 02:40 | +10 | XRP | DOWN | 0.50 | open |  |
| 12-24 02:40 | +5 | XRP | DOWN | 0.50 | 0.55 | 0.14 |
| 12-24 02:40 | +5 | SOL | UP | 0.38 | 0.62 | 2.06 |
| 12-24 02:39 | +10 stop | XRP | UP | 0.66 | 0.33 | -3.62 |
| 12-24 02:39 | +10 stop | SOL | UP | 0.63 | 0.28 | -3.82 |
| 12-24 02:39 | +5 | SOL | UP | 0.57 | 0.63 | 0.25 |
| 12-24 02:38 | +10 stop | XRP | DOWN | 0.55 | 0.40 | -1.85 |
| 12-24 02:38 | +10 | XRP | DOWN | 0.55 | 0.66 | 0.76 |
| 12-24 02:38 | +5 | XRP | DOWN | 0.55 | 0.66 | 0.76 |
| 12-24 02:38 | +10 stop | DOGE | UP | 0.71 | 0.81 | 0.74 |
| 12-24 02:38 | +10 stop | XRP | UP | 0.52 | 0.69 | 1.37 |
| 12-24 02:38 | +10 | XRP | UP | 0.54 | 0.69 | 1.17 |
| 12-24 02:38 | +5 | XRP | UP | 0.54 | 0.69 | 1.17 |
| 12-24 02:37 | +5 | ETH | DOWN | 0.68 | 0.89 | 1.87 |
| 12-24 02:36 | +10 stop | ETH | DOWN | 0.60 | 0.70 | 0.68 |
| 12-24 02:35 | +10 stop | BNB | DOWN | 0.64 | 0.74 | 0.69 |
| 12-24 02:33 | +5 | XRP | UP | 0.62 | 0.73 | 0.79 |
| 12-24 02:33 | +10 stop | ETH | UP | 0.69 | 0.45 | -2.73 |
| 12-24 02:33 | +10 stop | BNB | UP | 0.61 | 0.43 | -2.15 |
| 12-24 02:32 | +10 stop | BTC | UP | 0.60 | 0.38 | -2.54 |
| 12-24 02:32 | +10 stop | SOL | UP | 0.66 | 0.39 | -3.03 |
| 12-24 02:32 | +10 stop | XRP | UP | 0.62 | 0.73 | 0.79 |
| 12-24 02:32 | +20 | XRP | UP | 0.62 | open |  |
| 12-24 02:32 | +15 | XRP | UP | 0.61 | open |  |
| 12-24 02:32 | +10 | XRP | UP | 0.61 | 0.73 | 0.89 |
| 12-24 02:32 | +5 | XRP | UP | 0.61 | 0.66 | 0.17 |
| 12-24 02:31 | +10 stop | DOGE | DOWN | 0.58 | 0.31 | -3.03 |
| 12-24 02:31 | +20 | DOGE | DOWN | 0.58 | open |  |
| 12-24 02:31 | +15 | DOGE | DOWN | 0.58 | open |  |
| 12-24 02:31 | +10 | DOGE | DOWN | 0.58 | open |  |
| 12-24 02:31 | +5 | DOGE | DOWN | 0.58 | open |  |
| 12-24 02:31 | +10 stop | NEAR | DOWN | 0.57 | 0.72 | 1.17 |
| 12-24 02:31 | +20 | NEAR | DOWN | 0.57 | 0.78 | 1.79 |
