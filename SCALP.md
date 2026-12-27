# Range-Scalp Bot

*Updated Sun Dec 27 02:26 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 102403 | 89364 | 13039 (268) | 5 | $-27308.86 | -4.2% |
| **+10¢** | 75713 | 60433 | 15280 (327) | 8 | $-26036.62 | -5.5% |
| **+15¢** | 63329 | 46912 | 16417 (410) | 8 | $-23257.30 | -5.9% |
| **+20¢** | 56340 | 39058 | 17282 (509) | 8 | $-20975.19 | -5.9% |
| **+10¢ (15¢ stop)** | 123271 | 122905 | 366 (219) | 0 | $-43850.04 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 02:26 | +10 stop | XRP | DOWN | 0.50 | 0.64 | 1.05 |
| 12-27 02:25 | +10 stop | DOGE | UP | 0.46 | 0.66 | 1.66 |
| 12-27 02:25 | +20 | DOGE | UP | 0.46 | 0.66 | 1.66 |
| 12-27 02:25 | +15 | DOGE | UP | 0.46 | 0.66 | 1.66 |
| 12-27 02:25 | +10 | DOGE | UP | 0.47 | 0.66 | 1.56 |
| 12-27 02:24 | +10 stop | ETH | DOWN | 0.71 | 0.81 | 0.74 |
| 12-27 02:24 | +5 | BTC | DOWN | 0.56 | 0.61 | 0.15 |
| 12-27 02:24 | +10 stop | SOL | DOWN | 0.56 | 0.77 | 1.79 |
| 12-27 02:24 | +5 | SOL | DOWN | 0.63 | 0.77 | 1.10 |
| 12-27 02:24 | +10 stop | XRP | UP | 0.61 | 0.39 | -2.54 |
| 12-27 02:24 | +15 | XRP | UP | 0.61 | open |  |
| 12-27 02:24 | +10 | XRP | UP | 0.61 | open |  |
| 12-27 02:24 | +10 stop | ZEC | UP | 0.50 | 0.76 | 2.29 |
| 12-27 02:23 | +10 stop | HYPE | UP | 0.65 | 0.38 | -3.03 |
| 12-27 02:23 | +10 stop | SOL | UP | 0.58 | 0.36 | -2.55 |
| 12-27 02:23 | +5 | SOL | UP | 0.57 | 0.64 | 0.35 |
| 12-27 02:23 | +10 stop | NEAR | DOWN | 0.54 | 0.79 | 2.20 |
| 12-27 02:23 | +10 stop | SOL | DOWN | 0.47 | 0.59 | 0.85 |
| 12-27 02:23 | +5 | SOL | DOWN | 0.47 | 0.59 | 0.85 |
| 12-27 02:23 | +10 stop | HYPE | DOWN | 0.59 | 0.42 | -2.05 |
| 12-27 02:22 | +10 | DOGE | UP | 0.60 | 0.74 | 1.09 |
| 12-27 02:22 | +10 stop | DOGE | UP | 0.57 | 0.68 | 0.76 |
| 12-27 02:22 | +10 stop | XRP | DOWN | 0.59 | 0.43 | -1.95 |
| 12-27 02:22 | +5 | XRP | DOWN | 0.59 | 0.64 | 0.16 |
| 12-27 02:22 | +10 stop | BTC | DOWN | 0.62 | 0.76 | 1.10 |
| 12-27 02:22 | +5 | BTC | DOWN | 0.61 | 0.67 | 0.27 |
| 12-27 02:22 | +10 stop | ETH | DOWN | 0.66 | 0.48 | -2.14 |
| 12-27 02:22 | +10 stop | ZEC | DOWN | 0.54 | 0.36 | -2.15 |
| 12-27 02:20 | +10 stop | DOGE | DOWN | 0.70 | 0.51 | -2.23 |
| 12-27 02:20 | +5 | DOGE | DOWN | 0.70 | open |  |
| 12-27 02:18 | +10 stop | SOL | DOWN | 0.56 | 0.76 | 1.69 |
| 12-27 02:18 | +5 | SOL | DOWN | 0.52 | 0.57 | 0.14 |
| 12-27 02:17 | +10 stop | ETH | DOWN | 0.66 | 0.82 | 1.33 |
| 12-27 02:17 | +10 stop | NEAR | DOWN | 0.62 | 0.72 | 0.68 |
| 12-27 02:17 | +5 | BTC | DOWN | 0.65 | 0.70 | 0.19 |
| 12-27 02:17 | +10 stop | BNB | DOWN | 0.68 | 0.83 | 1.24 |
| 12-27 02:17 | +10 stop | HYPE | DOWN | 0.65 | 0.81 | 1.33 |
| 12-27 02:17 | +10 stop | DOGE | UP | 0.51 | 0.27 | -2.72 |
| 12-27 02:17 | +20 | DOGE | UP | 0.52 | 0.74 | 1.88 |
| 12-27 02:17 | +15 | DOGE | UP | 0.53 | 0.68 | 1.16 |
