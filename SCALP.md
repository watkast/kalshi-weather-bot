# Range-Scalp Bot

*Updated Mon Dec 07 21:10 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 82091 | 71579 | 10512 (195) | 4 | $-22405.39 | -4.3% |
| **+10¢** | 61015 | 48716 | 12299 (243) | 5 | $-21193.01 | -5.5% |
| **+15¢** | 51096 | 37863 | 13233 (307) | 6 | $-19099.49 | -6.0% |
| **+20¢** | 45470 | 31547 | 13923 (382) | 8 | $-17324.78 | -6.1% |
| **+10¢ (15¢ stop)** | 99718 | 99456 | 262 (156) | 2 | $-36844.72 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-07 21:10 | +10 stop | BTC | UP | 0.71 | open |  |
| 12-07 21:09 | +10 stop | BTC | UP | 0.56 | 0.68 | 0.86 |
| 12-07 21:09 | +10 stop | SOL | UP | 0.60 | 0.70 | 0.68 |
| 12-07 21:09 | +10 stop | BNB | DOWN | 0.62 | 0.47 | -1.85 |
| 12-07 21:09 | +10 stop | HYPE | DOWN | 0.67 | open |  |
| 12-07 21:08 | +10 stop | SOL | DOWN | 0.62 | 0.45 | -2.05 |
| 12-07 21:08 | +10 stop | BTC | DOWN | 0.61 | 0.44 | -2.05 |
| 12-07 21:07 | +10 stop | DOGE | UP | 0.59 | 0.76 | 1.40 |
| 12-07 21:07 | +10 stop | XRP | UP | 0.58 | 0.78 | 1.69 |
| 12-07 21:07 | +10 | XRP | UP | 0.59 | 0.78 | 1.61 |
| 12-07 21:07 | +5 | XRP | UP | 0.59 | 0.64 | 0.17 |
| 12-07 21:07 | +10 stop | ZEC | UP | 0.68 | 0.52 | -1.94 |
| 12-07 21:07 | +20 | ZEC | UP | 0.68 | open |  |
| 12-07 21:07 | +15 | ZEC | UP | 0.68 | 0.83 | 1.24 |
| 12-07 21:07 | +10 | ZEC | UP | 0.68 | 0.80 | 0.92 |
| 12-07 21:07 | +5 | ZEC | UP | 0.68 | 0.80 | 0.92 |
| 12-07 21:07 | +10 stop | HYPE | DOWN | 0.61 | 0.72 | 0.78 |
| 12-07 21:06 | +10 stop | BNB | DOWN | 0.57 | 0.69 | 0.87 |
| 12-07 21:05 | +10 stop | NEAR | DOWN | 0.56 | 0.78 | 1.89 |
| 12-07 21:05 | +10 stop | DOGE | UP | 0.59 | 0.69 | 0.68 |
| 12-07 21:05 | +10 stop | XRP | UP | 0.64 | 0.75 | 0.79 |
| 12-07 21:04 | +10 stop | HYPE | DOWN | 0.61 | 0.44 | -2.05 |
| 12-07 21:04 | +5 | NEAR | DOWN | 0.60 | 0.78 | 1.50 |
| 12-07 21:03 | +10 stop | HYPE | DOWN | 0.58 | 0.72 | 1.09 |
| 12-07 21:02 | +10 stop | BNB | DOWN | 0.63 | 0.45 | -2.15 |
| 12-07 21:02 | +5 | SOL | UP | 0.63 | 0.70 | 0.38 |
| 12-07 21:02 | +10 stop | BTC | DOWN | 0.59 | 0.39 | -2.34 |
| 12-07 21:02 | +20 | BTC | DOWN | 0.58 | open |  |
| 12-07 21:02 | +15 | BTC | DOWN | 0.58 | open |  |
| 12-07 21:02 | +10 | BTC | DOWN | 0.58 | open |  |
| 12-07 21:02 | +5 | BTC | DOWN | 0.58 | open |  |
| 12-07 21:02 | +10 stop | DOGE | DOWN | 0.62 | 0.46 | -1.95 |
| 12-07 21:02 | +20 | DOGE | DOWN | 0.62 | open |  |
| 12-07 21:02 | +15 | DOGE | DOWN | 0.62 | open |  |
| 12-07 21:02 | +10 | DOGE | DOWN | 0.62 | open |  |
| 12-07 21:02 | +5 | DOGE | DOWN | 0.62 | open |  |
| 12-07 21:02 | +10 stop | ETH | DOWN | 0.63 | 0.73 | 0.70 |
| 12-07 21:02 | +20 | ETH | DOWN | 0.64 | 0.84 | 1.73 |
| 12-07 21:02 | +15 | ETH | DOWN | 0.64 | 0.84 | 1.73 |
| 12-07 21:02 | +10 | ETH | DOWN | 0.64 | 0.75 | 0.79 |
