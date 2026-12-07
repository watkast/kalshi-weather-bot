# Range-Scalp Bot

*Updated Mon Dec 07 21:00 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 82082 | 71571 | 10511 (195) | 1 | $-22403.64 | -4.3% |
| **+10¢** | 61007 | 48711 | 12296 (243) | 3 | $-21178.49 | -5.5% |
| **+15¢** | 51089 | 37860 | 13229 (307) | 4 | $-19078.37 | -6.0% |
| **+20¢** | 45465 | 31546 | 13919 (382) | 4 | $-17300.84 | -6.1% |
| **+10¢ (15¢ stop)** | 99694 | 99432 | 262 (156) | 0 | $-36828.45 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-07 20:58 | +5 | BTC | DOWN | 0.52 | 0.66 | 1.06 |
| 12-07 20:58 | +10 stop | BTC | DOWN | 0.68 | 0.39 | -3.23 |
| 12-07 20:58 | +20 | BTC | DOWN | 0.67 | open |  |
| 12-07 20:58 | +15 | BTC | DOWN | 0.67 | open |  |
| 12-07 20:58 | +10 | BTC | DOWN | 0.71 | open |  |
| 12-07 20:58 | +10 stop | SOL | UP | 0.54 | 0.87 | 3.04 |
| 12-07 20:58 | +20 | SOL | UP | 0.58 | 0.87 | 2.64 |
| 12-07 20:58 | +15 | SOL | UP | 0.58 | 0.87 | 2.64 |
| 12-07 20:58 | +10 | SOL | UP | 0.51 | 0.63 | 0.85 |
| 12-07 20:58 | +5 | SOL | UP | 0.64 | 0.87 | 2.05 |
| 12-07 20:57 | +10 stop | DOGE | DOWN | 0.56 | 0.23 | -3.58 |
| 12-07 20:57 | +20 | DOGE | DOWN | 0.55 | open |  |
| 12-07 20:57 | +15 | DOGE | DOWN | 0.55 | open |  |
| 12-07 20:57 | +10 | DOGE | DOWN | 0.56 | open |  |
| 12-07 20:57 | +5 | DOGE | DOWN | 0.54 | 0.65 | 0.71 |
| 12-07 20:56 | +10 stop | HYPE | UP | 0.59 | 0.76 | 1.40 |
| 12-07 20:54 | +10 stop | XRP | DOWN | 0.70 | 0.49 | -2.43 |
| 12-07 20:53 | +10 stop | SOL | DOWN | 0.59 | 0.70 | 0.78 |
| 12-07 20:53 | +10 stop | NEAR | UP | 0.49 | 0.21 | -3.09 |
| 12-07 20:52 | +10 stop | ZEC | UP | 0.68 | 0.49 | -2.24 |
| 12-07 20:52 | +10 stop | DOGE | UP | 0.64 | 0.41 | -2.64 |
| 12-07 20:52 | +10 stop | HYPE | DOWN | 0.61 | 0.44 | -2.05 |
| 12-07 20:52 | +20 | HYPE | DOWN | 0.61 | open |  |
| 12-07 20:52 | +15 | HYPE | DOWN | 0.61 | open |  |
| 12-07 20:52 | +10 | HYPE | DOWN | 0.61 | open |  |
| 12-07 20:52 | +5 | HYPE | DOWN | 0.61 | open |  |
| 12-07 20:52 | +10 stop | NEAR | DOWN | 0.56 | 0.41 | -1.85 |
| 12-07 20:52 | +20 | NEAR | DOWN | 0.56 | 0.77 | 1.79 |
| 12-07 20:52 | +15 | NEAR | DOWN | 0.56 | 0.77 | 1.79 |
| 12-07 20:52 | +10 | NEAR | DOWN | 0.54 | 0.77 | 1.99 |
| 12-07 20:52 | +5 | NEAR | DOWN | 0.54 | 0.60 | 0.25 |
| 12-07 20:51 | +10 stop | BTC | DOWN | 0.66 | 0.76 | 0.71 |
| 12-07 20:51 | +20 | BTC | DOWN | 0.66 | 0.90 | 2.18 |
| 12-07 20:51 | +15 | BTC | DOWN | 0.66 | 0.81 | 1.23 |
| 12-07 20:51 | +10 | BTC | DOWN | 0.66 | 0.76 | 0.71 |
| 12-07 20:51 | +5 | BTC | DOWN | 0.66 | 0.72 | 0.29 |
| 12-07 20:51 | +10 stop | SOL | DOWN | 0.67 | 0.52 | -1.84 |
| 12-07 20:51 | +15 | SOL | DOWN | 0.68 | 0.84 | 1.34 |
| 12-07 20:51 | +10 | SOL | DOWN | 0.68 | 0.84 | 1.34 |
| 12-07 20:51 | +5 | SOL | DOWN | 0.69 | 0.77 | 0.52 |
