# Range-Scalp Bot

*Updated Wed Dec 09 10:26 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 83307 | 72640 | 10667 (197) | 1 | $-22746.25 | -4.3% |
| **+10¢** | 61881 | 49393 | 12488 (245) | 2 | $-21601.84 | -5.6% |
| **+15¢** | 51823 | 38380 | 13443 (311) | 2 | $-19535.82 | -6.0% |
| **+20¢** | 46136 | 31995 | 14141 (386) | 2 | $-17695.89 | -6.1% |
| **+10¢ (15¢ stop)** | 101178 | 100911 | 267 (161) | 0 | $-37449.81 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-09 10:19 | +10 stop | ZEC | UP | 0.62 | 0.43 | -2.25 |
| 12-09 10:19 | +10 stop | BTC | UP | 0.70 | 0.85 | 1.26 |
| 12-09 10:19 | +15 | BTC | UP | 0.70 | 0.85 | 1.26 |
| 12-09 10:19 | +10 | BTC | UP | 0.70 | 0.85 | 1.26 |
| 12-09 10:19 | +5 | BTC | UP | 0.70 | 0.75 | 0.21 |
| 12-09 10:18 | +5 | NEAR | UP | 0.63 | 0.69 | 0.26 |
| 12-09 10:18 | +10 stop | HYPE | UP | 0.60 | 0.73 | 0.99 |
| 12-09 10:17 | +5 | HYPE | UP | 0.67 | 0.73 | 0.30 |
| 12-09 10:17 | +10 stop | NEAR | UP | 0.63 | 0.79 | 1.28 |
| 12-09 10:17 | +20 | NEAR | UP | 0.63 | 0.98 | 3.24 |
| 12-09 10:17 | +15 | NEAR | UP | 0.63 | 0.79 | 1.28 |
| 12-09 10:17 | +10 | NEAR | UP | 0.63 | 0.79 | 1.28 |
| 12-09 10:17 | +5 | NEAR | UP | 0.63 | 0.70 | 0.35 |
| 12-09 10:17 | +5 | BTC | UP | 0.66 | 0.73 | 0.40 |
| 12-09 10:16 | +10 stop | XRP | UP | 0.70 | 0.80 | 0.73 |
| 12-09 10:16 | +20 | XRP | UP | 0.70 | 0.94 | 2.25 |
| 12-09 10:16 | +15 | XRP | UP | 0.70 | 0.86 | 1.36 |
| 12-09 10:16 | +10 | XRP | UP | 0.70 | 0.80 | 0.73 |
| 12-09 10:16 | +5 | XRP | UP | 0.70 | 0.75 | 0.21 |
| 12-09 10:16 | +10 stop | HYPE | DOWN | 0.52 | 0.34 | -2.14 |
| 12-09 10:16 | +20 | HYPE | DOWN | 0.52 | open |  |
| 12-09 10:16 | +15 | HYPE | DOWN | 0.52 | open |  |
| 12-09 10:16 | +10 | HYPE | DOWN | 0.52 | open |  |
| 12-09 10:16 | +5 | HYPE | DOWN | 0.52 | 0.57 | 0.14 |
| 12-09 10:16 | +10 stop | SOL | UP | 0.57 | 0.73 | 1.28 |
| 12-09 10:16 | +20 | SOL | UP | 0.57 | 0.77 | 1.70 |
| 12-09 10:16 | +15 | SOL | UP | 0.57 | 0.73 | 1.29 |
| 12-09 10:16 | +10 | SOL | UP | 0.57 | 0.73 | 1.31 |
| 12-09 10:16 | +5 | SOL | UP | 0.57 | 0.65 | 0.50 |
| 12-09 10:16 | +10 stop | ZEC | DOWN | 0.63 | 0.42 | -2.45 |
| 12-09 10:16 | +20 | ZEC | DOWN | 0.63 | open |  |
| 12-09 10:16 | +15 | ZEC | DOWN | 0.63 | open |  |
| 12-09 10:16 | +10 | ZEC | DOWN | 0.63 | open |  |
| 12-09 10:16 | +5 | ZEC | DOWN | 0.63 | open |  |
| 12-09 10:16 | +10 stop | BNB | UP | 0.63 | 0.76 | 0.96 |
| 12-09 10:16 | +20 | BNB | UP | 0.63 | 0.84 | 1.79 |
| 12-09 10:16 | +15 | BNB | UP | 0.63 | 0.79 | 1.27 |
| 12-09 10:16 | +10 | BNB | UP | 0.63 | 0.76 | 0.96 |
| 12-09 10:16 | +5 | BNB | UP | 0.63 | 0.71 | 0.44 |
| 12-09 10:16 | +10 stop | ETH | UP | 0.60 | 0.71 | 0.78 |
