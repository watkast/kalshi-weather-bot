# Range-Scalp Bot

*Updated Wed Dec 23 04:10 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 96898 | 84530 | 12368 (251) | 5 | $-26054.50 | -4.3% |
| **+10¢** | 71736 | 57267 | 14469 (307) | 6 | $-24652.76 | -5.5% |
| **+15¢** | 60051 | 44483 | 15568 (391) | 6 | $-22113.70 | -5.9% |
| **+20¢** | 53392 | 37015 | 16377 (482) | 6 | $-19972.75 | -6.0% |
| **+10¢ (15¢ stop)** | 116928 | 116586 | 342 (203) | 1 | $-42149.16 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 04:09 | +10 stop | ETH | UP | 0.69 | 0.85 | 1.36 |
| 12-23 04:09 | +15 | ETH | UP | 0.69 | 0.85 | 1.36 |
| 12-23 04:09 | +10 | ETH | UP | 0.69 | 0.85 | 1.36 |
| 12-23 04:09 | +5 | ETH | UP | 0.69 | 0.77 | 0.52 |
| 12-23 04:09 | +10 stop | HYPE | UP | 0.65 | open |  |
| 12-23 04:09 | +10 stop | BTC | UP | 0.64 | 0.76 | 0.90 |
| 12-23 04:09 | +20 | BTC | UP | 0.64 | open |  |
| 12-23 04:09 | +5 | BTC | UP | 0.64 | 0.76 | 0.90 |
| 12-23 04:07 | +10 stop | NEAR | UP | 0.62 | 0.76 | 1.10 |
| 12-23 04:07 | +15 | BTC | UP | 0.71 | open |  |
| 12-23 04:06 | +10 stop | ETH | UP | 0.54 | 0.75 | 1.78 |
| 12-23 04:06 | +10 | BTC | UP | 0.70 | 0.81 | 0.84 |
| 12-23 04:06 | +10 stop | DOGE | UP | 0.56 | 0.67 | 0.76 |
| 12-23 04:06 | +5 | BTC | UP | 0.66 | 0.71 | 0.19 |
| 12-23 04:06 | +10 stop | BTC | UP | 0.63 | 0.77 | 1.10 |
| 12-23 04:06 | +10 | XRP | UP | 0.68 | 0.79 | 0.82 |
| 12-23 04:06 | +10 stop | HYPE | DOWN | 0.55 | 0.22 | -3.61 |
| 12-23 04:05 | +20 | ZEC | UP | 0.63 | 0.84 | 1.83 |
| 12-23 04:05 | +15 | ZEC | UP | 0.63 | 0.79 | 1.31 |
| 12-23 04:05 | +5 | XRP | UP | 0.68 | 0.73 | 0.20 |
| 12-23 04:05 | +10 stop | ZEC | UP | 0.62 | 0.72 | 0.68 |
| 12-23 04:05 | +10 stop | BNB | UP | 0.68 | 0.84 | 1.34 |
| 12-23 04:05 | +5 | BNB | UP | 0.70 | 0.77 | 0.42 |
| 12-23 04:05 | +10 stop | XRP | UP | 0.64 | 0.79 | 1.21 |
| 12-23 04:05 | +10 stop | SOL | UP | 0.62 | 0.73 | 0.79 |
| 12-23 04:05 | +10 stop | DOGE | DOWN | 0.62 | 0.44 | -2.15 |
| 12-23 04:05 | +10 | DOGE | DOWN | 0.62 | open |  |
| 12-23 04:05 | +5 | DOGE | DOWN | 0.62 | open |  |
| 12-23 04:04 | +10 stop | ETH | DOWN | 0.55 | 0.40 | -1.85 |
| 12-23 04:04 | +5 | NEAR | DOWN | 0.58 | open |  |
| 12-23 04:04 | +10 stop | HYPE | DOWN | 0.67 | 0.52 | -1.84 |
| 12-23 04:04 | +10 | HYPE | DOWN | 0.67 | open |  |
| 12-23 04:04 | +5 | HYPE | DOWN | 0.67 | open |  |
| 12-23 04:04 | +10 stop | BTC | DOWN | 0.64 | 0.47 | -2.05 |
| 12-23 04:04 | +5 | BNB | DOWN | 0.49 | 0.57 | 0.44 |
| 12-23 04:03 | +10 stop | ZEC | DOWN | 0.65 | 0.41 | -2.73 |
| 12-23 04:03 | +10 | ZEC | DOWN | 0.65 | open |  |
| 12-23 04:03 | +5 | ZEC | DOWN | 0.65 | open |  |
| 12-23 04:03 | +10 stop | XRP | DOWN | 0.59 | 0.44 | -1.85 |
| 12-23 04:03 | +10 stop | ZEC | UP | 0.44 | 0.55 | 0.74 |
