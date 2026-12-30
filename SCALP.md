# Range-Scalp Bot

*Updated Wed Dec 30 20:41 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 107267 | 93594 | 13673 (282) | 1 | $-28731.07 | -4.3% |
| **+10¢** | 79286 | 63255 | 16031 (351) | 2 | $-27384.97 | -5.5% |
| **+15¢** | 66308 | 49075 | 17233 (441) | 2 | $-24553.34 | -5.9% |
| **+20¢** | 59011 | 40891 | 18120 (543) | 3 | $-22030.23 | -6.0% |
| **+10¢ (15¢ stop)** | 129006 | 128618 | 388 (233) | 0 | $-45641.85 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-30 20:40 | +10 stop | XRP | DOWN | 0.57 | 0.68 | 0.76 |
| 12-30 20:40 | +5 | XRP | DOWN | 0.57 | 0.68 | 0.76 |
| 12-30 20:38 | +10 stop | XRP | UP | 0.68 | 0.49 | -2.24 |
| 12-30 20:38 | +10 stop | DOGE | DOWN | 0.70 | 0.85 | 1.26 |
| 12-30 20:38 | +20 | DOGE | DOWN | 0.70 | open |  |
| 12-30 20:38 | +15 | DOGE | DOWN | 0.70 | 0.85 | 1.26 |
| 12-30 20:38 | +10 | DOGE | DOWN | 0.70 | 0.85 | 1.26 |
| 12-30 20:38 | +5 | DOGE | DOWN | 0.70 | 0.77 | 0.42 |
| 12-30 20:37 | +10 stop | XRP | DOWN | 0.56 | 0.37 | -2.25 |
| 12-30 20:35 | +5 | DOGE | DOWN | 0.68 | 0.83 | 1.24 |
| 12-30 20:35 | +10 stop | HYPE | DOWN | 0.66 | 0.82 | 1.33 |
| 12-30 20:35 | +10 stop | NEAR | UP | 0.69 | 0.85 | 1.36 |
| 12-30 20:35 | +10 stop | BNB | DOWN | 0.65 | 0.75 | 0.70 |
| 12-30 20:34 | +10 stop | BTC | DOWN | 0.71 | 0.89 | 1.58 |
| 12-30 20:34 | +10 | BTC | DOWN | 0.71 | 0.89 | 1.58 |
| 12-30 20:34 | +5 | BTC | DOWN | 0.71 | 0.76 | 0.22 |
| 12-30 20:34 | +10 stop | HYPE | DOWN | 0.54 | 0.68 | 1.06 |
| 12-30 20:34 | +10 stop | SOL | DOWN | 0.54 | 0.65 | 0.76 |
| 12-30 20:34 | +5 | NEAR | UP | 0.69 | 0.85 | 1.36 |
| 12-30 20:33 | +10 stop | BNB | DOWN | 0.71 | 0.56 | -1.83 |
| 12-30 20:33 | +10 stop | NEAR | UP | 0.60 | 0.71 | 0.78 |
| 12-30 20:33 | +15 | NEAR | UP | 0.61 | 0.85 | 2.14 |
| 12-30 20:33 | +10 | NEAR | UP | 0.62 | 0.85 | 2.05 |
| 12-30 20:33 | +5 | NEAR | UP | 0.59 | 0.65 | 0.27 |
| 12-30 20:32 | +10 stop | ETH | UP | 0.56 | 0.39 | -2.05 |
| 12-30 20:32 | +10 stop | SOL | UP | 0.53 | 0.36 | -2.05 |
| 12-30 20:32 | +10 stop | ZEC | UP | 0.49 | 0.61 | 0.85 |
| 12-30 20:32 | +10 stop | HYPE | UP | 0.52 | 0.35 | -2.04 |
| 12-30 20:32 | +20 | HYPE | UP | 0.52 | open |  |
| 12-30 20:32 | +15 | HYPE | UP | 0.53 | open |  |
| 12-30 20:32 | +10 | HYPE | UP | 0.57 | open |  |
| 12-30 20:32 | +5 | HYPE | UP | 0.57 | open |  |
| 12-30 20:32 | +10 stop | XRP | UP | 0.60 | 0.34 | -2.93 |
| 12-30 20:32 | +20 | XRP | UP | 0.60 | open |  |
| 12-30 20:32 | +15 | XRP | UP | 0.63 | open |  |
| 12-30 20:32 | +10 | XRP | UP | 0.63 | open |  |
| 12-30 20:32 | +5 | XRP | UP | 0.63 | 0.68 | 0.17 |
| 12-30 20:31 | +10 stop | DOGE | DOWN | 0.60 | 0.83 | 2.03 |
| 12-30 20:31 | +20 | DOGE | DOWN | 0.60 | 0.83 | 2.03 |
| 12-30 20:31 | +15 | DOGE | DOWN | 0.60 | 0.83 | 2.03 |
