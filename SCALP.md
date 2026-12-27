# Range-Scalp Bot

*Updated Sun Dec 27 08:12 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 102872 | 89789 | 13083 (269) | 1 | $-27325.56 | -4.2% |
| **+10¢** | 76040 | 60698 | 15342 (328) | 4 | $-26114.05 | -5.5% |
| **+15¢** | 63601 | 47119 | 16482 (411) | 4 | $-23306.69 | -5.8% |
| **+20¢** | 56578 | 39230 | 17348 (511) | 4 | $-20993.51 | -5.9% |
| **+10¢ (15¢ stop)** | 123780 | 123414 | 366 (219) | 0 | $-44009.17 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 08:11 | +5 | BTC | DOWN | 0.67 | open |  |
| 12-27 08:11 | +10 stop | XRP | DOWN | 0.66 | 0.79 | 1.02 |
| 12-27 08:11 | +10 stop | ETH | DOWN | 0.55 | 0.28 | -3.03 |
| 12-27 08:11 | +10 stop | BTC | DOWN | 0.59 | 0.69 | 0.68 |
| 12-27 08:11 | +5 | BTC | DOWN | 0.59 | 0.67 | 0.47 |
| 12-27 08:10 | +10 stop | HYPE | UP | 0.59 | 0.79 | 1.72 |
| 12-27 08:10 | +5 | HYPE | UP | 0.59 | 0.66 | 0.37 |
| 12-27 08:09 | +10 stop | ETH | UP | 0.67 | 0.45 | -2.54 |
| 12-27 08:09 | +5 | ETH | UP | 0.68 | 0.87 | 1.66 |
| 12-27 08:08 | +10 stop | BTC | UP | 0.58 | 0.72 | 1.07 |
| 12-27 08:08 | +5 | BTC | UP | 0.58 | 0.63 | 0.15 |
| 12-27 08:08 | +10 | ETH | DOWN | 0.54 | open |  |
| 12-27 08:08 | +5 | ETH | DOWN | 0.51 | 0.58 | 0.34 |
| 12-27 08:08 | +5 | HYPE | DOWN | 0.49 | 0.62 | 0.95 |
| 12-27 08:08 | +10 stop | DOGE | DOWN | 0.66 | 0.45 | -2.44 |
| 12-27 08:08 | +10 | DOGE | DOWN | 0.66 | 0.82 | 1.33 |
| 12-27 08:08 | +5 | DOGE | DOWN | 0.66 | 0.71 | 0.19 |
| 12-27 08:08 | +10 stop | XRP | UP | 0.55 | 0.68 | 0.96 |
| 12-27 08:07 | +10 stop | HYPE | DOWN | 0.59 | 0.43 | -1.95 |
| 12-27 08:07 | +15 | HYPE | DOWN | 0.59 | open |  |
| 12-27 08:07 | +10 | HYPE | DOWN | 0.59 | open |  |
| 12-27 08:07 | +5 | HYPE | DOWN | 0.59 | 0.66 | 0.37 |
| 12-27 08:06 | +5 | DOGE | DOWN | 0.69 | 0.75 | 0.31 |
| 12-27 08:06 | +5 | ETH | DOWN | 0.68 | 0.73 | 0.20 |
| 12-27 08:05 | +10 stop | SOL | DOWN | 0.66 | 0.50 | -1.94 |
| 12-27 08:04 | +10 stop | BTC | DOWN | 0.65 | 0.46 | -2.24 |
| 12-27 08:04 | +10 | BTC | DOWN | 0.67 | open |  |
| 12-27 08:04 | +5 | BTC | DOWN | 0.67 | 0.72 | 0.19 |
| 12-27 08:04 | +5 | DOGE | DOWN | 0.66 | 0.71 | 0.19 |
| 12-27 08:04 | +5 | HYPE | DOWN | 0.50 | 0.59 | 0.55 |
| 12-27 08:03 | +5 | ETH | DOWN | 0.66 | 0.72 | 0.29 |
| 12-27 08:03 | +10 stop | SOL | DOWN | 0.66 | 0.51 | -1.84 |
| 12-27 08:03 | +10 | SOL | DOWN | 0.66 | 0.86 | 1.75 |
| 12-27 08:03 | +5 | SOL | DOWN | 0.66 | 0.71 | 0.19 |
| 12-27 08:03 | +10 stop | XRP | DOWN | 0.64 | 0.44 | -2.35 |
| 12-27 08:03 | +5 | XRP | DOWN | 0.64 | 0.73 | 0.59 |
| 12-27 08:02 | +10 stop | XRP | DOWN | 0.51 | 0.61 | 0.65 |
| 12-27 08:02 | +10 stop | BNB | DOWN | 0.63 | 0.79 | 1.31 |
| 12-27 08:02 | +10 | BNB | DOWN | 0.62 | 0.79 | 1.41 |
| 12-27 08:02 | +5 | BNB | DOWN | 0.63 | 0.79 | 1.31 |
