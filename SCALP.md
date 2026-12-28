# Range-Scalp Bot

*Updated Mon Dec 28 23:59 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 105109 | 91711 | 13398 (273) | 3 | $-28180.72 | -4.3% |
| **+10¢** | 77688 | 61986 | 15702 (335) | 4 | $-26916.18 | -5.5% |
| **+15¢** | 64974 | 48099 | 16875 (419) | 4 | $-24105.64 | -5.9% |
| **+20¢** | 57832 | 40079 | 17753 (520) | 4 | $-21681.28 | -6.0% |
| **+10¢ (15¢ stop)** | 126449 | 126080 | 369 (221) | 0 | $-44711.63 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-28 23:59 | +10 stop | BNB | UP | 0.35 | 0.67 | 2.88 |
| 12-28 23:58 | +10 stop | DOGE | UP | 0.50 | 0.35 | -1.84 |
| 12-28 23:58 | +10 | DOGE | UP | 0.50 | 0.85 | 3.23 |
| 12-28 23:58 | +10 stop | BNB | DOWN | 0.62 | 0.36 | -2.94 |
| 12-28 23:58 | +5 | BNB | DOWN | 0.63 | open |  |
| 12-28 23:58 | +10 stop | ETH | UP | 0.61 | 0.73 | 0.89 |
| 12-28 23:57 | +5 | DOGE | UP | 0.65 | 0.85 | 1.75 |
| 12-28 23:56 | +10 stop | DOGE | UP | 0.52 | 0.65 | 0.96 |
| 12-28 23:56 | +20 | DOGE | UP | 0.52 | 0.85 | 3.03 |
| 12-28 23:56 | +15 | DOGE | UP | 0.52 | 0.85 | 3.03 |
| 12-28 23:56 | +10 | DOGE | UP | 0.52 | 0.65 | 0.99 |
| 12-28 23:56 | +5 | DOGE | UP | 0.51 | 0.56 | 0.14 |
| 12-28 23:56 | +10 stop | BNB | DOWN | 0.64 | 0.74 | 0.69 |
| 12-28 23:56 | +5 | BNB | DOWN | 0.62 | 0.74 | 0.89 |
| 12-28 23:56 | +10 stop | SOL | UP | 0.55 | 0.67 | 0.86 |
| 12-28 23:56 | +20 | SOL | UP | 0.55 | 0.82 | 2.41 |
| 12-28 23:56 | +15 | SOL | UP | 0.56 | 0.82 | 2.31 |
| 12-28 23:56 | +10 | SOL | UP | 0.56 | 0.67 | 0.76 |
| 12-28 23:56 | +5 | SOL | UP | 0.56 | 0.67 | 0.76 |
| 12-28 23:53 | +10 stop | BTC | UP | 0.68 | 0.20 | -5.08 |
| 12-28 23:53 | +15 | BTC | UP | 0.68 | open |  |
| 12-28 23:53 | +10 | BTC | UP | 0.68 | open |  |
| 12-28 23:53 | +5 | BTC | UP | 0.67 | open |  |
| 12-28 23:53 | +10 stop | ETH | UP | 0.69 | 0.23 | -4.88 |
| 12-28 23:53 | +10 stop | HYPE | UP | 0.61 | 0.42 | -2.25 |
| 12-28 23:53 | +20 | HYPE | UP | 0.61 | open |  |
| 12-28 23:53 | +15 | HYPE | UP | 0.61 | open |  |
| 12-28 23:53 | +10 | HYPE | UP | 0.61 | open |  |
| 12-28 23:53 | +5 | HYPE | UP | 0.61 | open |  |
| 12-28 23:52 | +10 stop | BNB | UP | 0.69 | 0.32 | -4.01 |
| 12-28 23:52 | +20 | BNB | UP | 0.69 | open |  |
| 12-28 23:52 | +15 | BNB | UP | 0.69 | open |  |
| 12-28 23:52 | +10 | BNB | UP | 0.69 | open |  |
| 12-28 23:52 | +5 | BNB | UP | 0.69 | 0.74 | 0.21 |
| 12-28 23:51 | +10 stop | ETH | UP | 0.70 | 0.55 | -1.83 |
| 12-28 23:51 | +15 | ETH | UP | 0.70 | 0.87 | 1.47 |
| 12-28 23:51 | +10 | ETH | UP | 0.70 | 0.87 | 1.47 |
| 12-28 23:51 | +5 | ETH | UP | 0.70 | 0.78 | 0.52 |
| 12-28 23:51 | +5 | ZEC | DOWN | 0.65 | 0.75 | 0.70 |
| 12-28 23:50 | +5 | ZEC | UP | 0.49 | 0.54 | 0.14 |
