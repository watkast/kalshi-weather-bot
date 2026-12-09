# Range-Scalp Bot

*Updated Wed Dec 09 05:39 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 82981 | 72363 | 10618 (197) | 5 | $-22593.12 | -4.3% |
| **+10¢** | 61648 | 49212 | 12436 (245) | 5 | $-21467.97 | -5.5% |
| **+15¢** | 51619 | 38232 | 13387 (311) | 6 | $-19416.41 | -6.0% |
| **+20¢** | 45954 | 31872 | 14082 (386) | 6 | $-17584.57 | -6.1% |
| **+10¢ (15¢ stop)** | 100768 | 100501 | 267 (161) | 4 | $-37308.78 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-09 05:39 | +5 | SOL | UP | 0.70 | open |  |
| 12-09 05:39 | +10 stop | DOGE | UP | 0.67 | 0.79 | 0.92 |
| 12-09 05:39 | +20 | DOGE | UP | 0.67 | open |  |
| 12-09 05:39 | +15 | DOGE | UP | 0.67 | open |  |
| 12-09 05:39 | +10 | DOGE | UP | 0.68 | 0.79 | 0.82 |
| 12-09 05:39 | +5 | DOGE | UP | 0.68 | 0.79 | 0.82 |
| 12-09 05:39 | +5 | ETH | UP | 0.67 | open |  |
| 12-09 05:38 | +10 stop | XRP | DOWN | 0.71 | 0.56 | -1.83 |
| 12-09 05:38 | +10 stop | SOL | UP | 0.60 | open |  |
| 12-09 05:38 | +15 | SOL | UP | 0.60 | open |  |
| 12-09 05:38 | +10 | SOL | UP | 0.60 | open |  |
| 12-09 05:38 | +5 | SOL | UP | 0.60 | 0.65 | 0.17 |
| 12-09 05:38 | +10 stop | ETH | UP | 0.60 | open |  |
| 12-09 05:38 | +10 | ETH | UP | 0.59 | open |  |
| 12-09 05:38 | +5 | ETH | UP | 0.59 | 0.65 | 0.27 |
| 12-09 05:38 | +10 stop | ZEC | UP | 0.66 | 0.82 | 1.33 |
| 12-09 05:38 | +20 | ZEC | UP | 0.66 | 0.92 | 2.34 |
| 12-09 05:38 | +15 | ZEC | UP | 0.66 | 0.82 | 1.33 |
| 12-09 05:38 | +10 | ZEC | UP | 0.66 | 0.82 | 1.33 |
| 12-09 05:38 | +5 | ZEC | UP | 0.66 | 0.73 | 0.40 |
| 12-09 05:37 | +10 stop | BNB | UP | 0.71 | open |  |
| 12-09 05:37 | +15 | BNB | UP | 0.71 | open |  |
| 12-09 05:37 | +10 | BNB | UP | 0.71 | open |  |
| 12-09 05:37 | +5 | BNB | UP | 0.71 | open |  |
| 12-09 05:37 | +5 | BTC | UP | 0.60 | open |  |
| 12-09 05:36 | +5 | ETH | UP | 0.67 | 0.81 | 1.13 |
| 12-09 05:34 | +5 | XRP | UP | 0.69 | open |  |
| 12-09 05:34 | +5 | BNB | UP | 0.69 | 0.77 | 0.52 |
| 12-09 05:33 | +10 stop | BNB | UP | 0.61 | 0.73 | 0.89 |
| 12-09 05:33 | +5 | ZEC | UP | 0.71 | 0.76 | 0.22 |
| 12-09 05:32 | +5 | DOGE | UP | 0.69 | 0.74 | 0.21 |
| 12-09 05:32 | +5 | HYPE | UP | 0.58 | 0.70 | 0.87 |
| 12-09 05:32 | +10 stop | ZEC | UP | 0.58 | 0.70 | 0.87 |
| 12-09 05:32 | +20 | ZEC | UP | 0.58 | 0.83 | 2.22 |
| 12-09 05:32 | +15 | ZEC | UP | 0.58 | 0.74 | 1.28 |
| 12-09 05:32 | +10 | ZEC | UP | 0.58 | 0.70 | 0.87 |
| 12-09 05:32 | +5 | ZEC | UP | 0.59 | 0.64 | 0.16 |
| 12-09 05:31 | +10 stop | DOGE | UP | 0.62 | 0.74 | 0.89 |
| 12-09 05:31 | +20 | DOGE | UP | 0.62 | 0.82 | 1.72 |
| 12-09 05:31 | +15 | DOGE | UP | 0.62 | 0.80 | 1.51 |
