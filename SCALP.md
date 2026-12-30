# Range-Scalp Bot

*Updated Wed Dec 30 03:10 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 106406 | 92843 | 13563 (281) | 1 | $-28468.56 | -4.3% |
| **+10¢** | 78659 | 62756 | 15903 (350) | 1 | $-27152.65 | -5.5% |
| **+15¢** | 65782 | 48687 | 17095 (438) | 2 | $-24354.35 | -5.9% |
| **+20¢** | 58544 | 40563 | 17981 (539) | 2 | $-21908.92 | -6.0% |
| **+10¢ (15¢ stop)** | 128003 | 127622 | 381 (229) | 0 | $-45281.71 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-30 03:08 | +10 stop | HYPE | DOWN | 0.64 | 0.85 | 1.84 |
| 12-30 03:08 | +20 | HYPE | DOWN | 0.64 | 0.85 | 1.84 |
| 12-30 03:08 | +10 | HYPE | DOWN | 0.64 | 0.85 | 1.84 |
| 12-30 03:08 | +5 | HYPE | DOWN | 0.64 | 0.71 | 0.38 |
| 12-30 03:07 | +10 stop | BNB | DOWN | 0.51 | 0.61 | 0.65 |
| 12-30 03:07 | +10 stop | NEAR | DOWN | 0.68 | 0.79 | 0.82 |
| 12-30 03:07 | +15 | NEAR | DOWN | 0.68 | 0.87 | 1.66 |
| 12-30 03:07 | +5 | SOL | UP | 0.67 | 0.79 | 0.92 |
| 12-30 03:06 | +5 | BTC | UP | 0.60 | 0.70 | 0.68 |
| 12-30 03:06 | +10 stop | ZEC | UP | 0.56 | 0.67 | 0.76 |
| 12-30 03:06 | +10 | ZEC | UP | 0.55 | 0.67 | 0.87 |
| 12-30 03:06 | +10 stop | ETH | UP | 0.64 | 0.78 | 1.10 |
| 12-30 03:06 | +20 | ETH | UP | 0.64 | 0.85 | 1.84 |
| 12-30 03:06 | +15 | ETH | UP | 0.64 | 0.81 | 1.42 |
| 12-30 03:06 | +10 | ETH | UP | 0.64 | 0.78 | 1.10 |
| 12-30 03:06 | +5 | ETH | UP | 0.64 | 0.71 | 0.38 |
| 12-30 03:05 | +10 stop | DOGE | UP | 0.60 | 0.79 | 1.61 |
| 12-30 03:05 | +5 | ZEC | UP | 0.62 | 0.67 | 0.17 |
| 12-30 03:05 | +15 | HYPE | DOWN | 0.69 | 0.85 | 1.36 |
| 12-30 03:05 | +5 | HYPE | DOWN | 0.69 | 0.77 | 0.52 |
| 12-30 03:05 | +10 stop | NEAR | UP | 0.68 | 0.48 | -2.34 |
| 12-30 03:05 | +10 | NEAR | UP | 0.68 | open |  |
| 12-30 03:05 | +5 | NEAR | UP | 0.68 | open |  |
| 12-30 03:05 | +10 stop | BNB | DOWN | 0.49 | 0.64 | 1.15 |
| 12-30 03:03 | +5 | ETH | UP | 0.57 | 0.70 | 0.97 |
| 12-30 03:03 | +10 stop | ZEC | UP | 0.50 | 0.61 | 0.75 |
| 12-30 03:03 | +15 | ZEC | UP | 0.50 | 0.67 | 1.36 |
| 12-30 03:03 | +10 | ZEC | UP | 0.50 | 0.61 | 0.75 |
| 12-30 03:03 | +5 | ZEC | UP | 0.50 | 0.55 | 0.14 |
| 12-30 03:03 | +5 | NEAR | DOWN | 0.56 | 0.64 | 0.45 |
| 12-30 03:03 | +10 stop | ZEC | DOWN | 0.43 | 0.61 | 1.45 |
| 12-30 03:03 | +20 | ZEC | DOWN | 0.43 | open |  |
| 12-30 03:03 | +15 | ZEC | DOWN | 0.43 | 0.61 | 1.45 |
| 12-30 03:03 | +10 | ZEC | DOWN | 0.44 | 0.61 | 1.35 |
| 12-30 03:03 | +5 | ZEC | DOWN | 0.44 | 0.61 | 1.35 |
| 12-30 03:02 | +10 stop | HYPE | DOWN | 0.65 | 0.77 | 0.91 |
| 12-30 03:02 | +10 | HYPE | DOWN | 0.65 | 0.77 | 0.91 |
| 12-30 03:02 | +5 | HYPE | DOWN | 0.64 | 0.69 | 0.18 |
| 12-30 03:02 | +10 stop | DOGE | UP | 0.70 | 0.50 | -2.33 |
| 12-30 03:02 | +15 | DOGE | UP | 0.71 | open |  |
