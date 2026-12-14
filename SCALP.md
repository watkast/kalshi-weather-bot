# Range-Scalp Bot

*Updated Mon Dec 14 14:55 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 86461 | 75409 | 11052 (216) | 4 | $-23380.25 | -4.3% |
| **+10¢** | 64195 | 51267 | 12928 (270) | 4 | $-22016.57 | -5.5% |
| **+15¢** | 53727 | 39804 | 13923 (339) | 6 | $-19947.79 | -5.9% |
| **+20¢** | 47806 | 33156 | 14650 (417) | 6 | $-18074.78 | -6.0% |
| **+10¢ (15¢ stop)** | 104834 | 104546 | 288 (175) | 1 | $-38350.36 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-14 14:54 | +10 stop | ETH | DOWN | 0.70 | open |  |
| 12-14 14:54 | +20 | ETH | DOWN | 0.70 | open |  |
| 12-14 14:54 | +15 | ETH | DOWN | 0.69 | open |  |
| 12-14 14:54 | +10 | ETH | DOWN | 0.69 | open |  |
| 12-14 14:53 | +10 stop | XRP | UP | 0.60 | 0.74 | 1.09 |
| 12-14 14:53 | +10 stop | HYPE | DOWN | 0.62 | 0.74 | 0.89 |
| 12-14 14:53 | +10 stop | DOGE | UP | 0.65 | 0.75 | 0.70 |
| 12-14 14:53 | +15 | DOGE | UP | 0.65 | open |  |
| 12-14 14:53 | +10 | DOGE | UP | 0.65 | 0.75 | 0.70 |
| 12-14 14:53 | +5 | DOGE | UP | 0.65 | 0.72 | 0.39 |
| 12-14 14:53 | +10 stop | ZEC | UP | 0.68 | 0.80 | 0.93 |
| 12-14 14:53 | +20 | ZEC | UP | 0.68 | open |  |
| 12-14 14:53 | +15 | ZEC | UP | 0.68 | open |  |
| 12-14 14:53 | +10 | ZEC | UP | 0.68 | 0.80 | 0.93 |
| 12-14 14:53 | +5 | ZEC | UP | 0.68 | 0.80 | 0.93 |
| 12-14 14:52 | +10 stop | ETH | DOWN | 0.59 | 0.74 | 1.19 |
| 12-14 14:52 | +10 stop | BNB | DOWN | 0.55 | 0.74 | 1.63 |
| 12-14 14:52 | +10 stop | BTC | DOWN | 0.53 | 0.71 | 1.47 |
| 12-14 14:50 | +10 stop | HYPE | DOWN | 0.51 | 0.64 | 0.95 |
| 12-14 14:50 | +5 | ETH | UP | 0.71 | open |  |
| 12-14 14:49 | +5 | HYPE | DOWN | 0.62 | 0.74 | 0.90 |
| 12-14 14:49 | +10 stop | BNB | UP | 0.65 | 0.44 | -2.44 |
| 12-14 14:49 | +5 | BNB | UP | 0.70 | open |  |
| 12-14 14:49 | +5 | BTC | UP | 0.66 | open |  |
| 12-14 14:48 | +10 stop | DOGE | UP | 0.69 | 0.83 | 1.15 |
| 12-14 14:48 | +20 | DOGE | UP | 0.69 | open |  |
| 12-14 14:48 | +15 | DOGE | UP | 0.69 | 0.84 | 1.25 |
| 12-14 14:48 | +5 | DOGE | UP | 0.69 | 0.75 | 0.31 |
| 12-14 14:48 | +10 | DOGE | UP | 0.71 | 0.83 | 0.95 |
| 12-14 14:48 | +10 stop | HYPE | DOWN | 0.49 | 0.59 | 0.65 |
| 12-14 14:48 | +5 | HYPE | DOWN | 0.49 | 0.54 | 0.14 |
| 12-14 14:48 | +10 stop | ETH | UP | 0.66 | 0.43 | -2.64 |
| 12-14 14:48 | +5 | ETH | UP | 0.65 | 0.71 | 0.29 |
| 12-14 14:48 | +5 | BNB | UP | 0.59 | 0.65 | 0.27 |
| 12-14 14:48 | +10 stop | HYPE | UP | 0.40 | 0.55 | 1.15 |
| 12-14 14:48 | +10 stop | BNB | UP | 0.59 | 0.69 | 0.68 |
| 12-14 14:48 | +5 | HYPE | UP | 0.40 | 0.55 | 1.15 |
| 12-14 14:47 | +10 stop | BTC | UP | 0.57 | 0.41 | -1.95 |
| 12-14 14:47 | +10 stop | BNB | DOWN | 0.36 | 0.59 | 1.96 |
| 12-14 14:47 | +5 | HYPE | DOWN | 0.45 | 0.65 | 1.66 |
