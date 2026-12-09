# Range-Scalp Bot

*Updated Wed Dec 09 06:41 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 83067 | 72442 | 10625 (197) | 2 | $-22589.44 | -4.3% |
| **+10¢** | 61706 | 49259 | 12447 (245) | 2 | $-21483.36 | -5.5% |
| **+15¢** | 51668 | 38271 | 13397 (311) | 2 | $-19412.63 | -6.0% |
| **+20¢** | 46000 | 31906 | 14094 (386) | 2 | $-17576.23 | -6.1% |
| **+10¢ (15¢ stop)** | 100870 | 100603 | 267 (161) | 0 | $-37351.06 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-09 06:39 | +10 stop | HYPE | DOWN | 0.65 | 0.50 | -1.84 |
| 12-09 06:34 | +5 | ZEC | DOWN | 0.69 | 0.80 | 0.83 |
| 12-09 06:34 | +10 stop | ETH | DOWN | 0.71 | 0.84 | 1.05 |
| 12-09 06:34 | +20 | ETH | DOWN | 0.71 | 0.98 | 2.50 |
| 12-09 06:34 | +15 | ETH | DOWN | 0.71 | 0.90 | 1.71 |
| 12-09 06:34 | +10 | ETH | DOWN | 0.70 | 0.80 | 0.73 |
| 12-09 06:34 | +5 | ETH | DOWN | 0.70 | 0.77 | 0.42 |
| 12-09 06:34 | +5 | BNB | DOWN | 0.71 | 0.79 | 0.53 |
| 12-09 06:33 | +10 stop | XRP | DOWN | 0.64 | 0.76 | 0.90 |
| 12-09 06:33 | +5 | NEAR | DOWN | 0.63 | 0.74 | 0.80 |
| 12-09 06:32 | +5 | HYPE | UP | 0.57 | open |  |
| 12-09 06:32 | +10 stop | XRP | UP | 0.60 | 0.43 | -2.05 |
| 12-09 06:32 | +20 | XRP | UP | 0.60 | open |  |
| 12-09 06:32 | +15 | XRP | UP | 0.60 | open |  |
| 12-09 06:32 | +10 | XRP | UP | 0.60 | open |  |
| 12-09 06:32 | +5 | XRP | UP | 0.60 | open |  |
| 12-09 06:32 | +10 stop | NEAR | DOWN | 0.61 | 0.74 | 0.99 |
| 12-09 06:32 | +20 | NEAR | DOWN | 0.61 | 0.85 | 2.14 |
| 12-09 06:32 | +15 | NEAR | DOWN | 0.61 | 0.77 | 1.30 |
| 12-09 06:32 | +10 | NEAR | DOWN | 0.61 | 0.74 | 0.99 |
| 12-09 06:32 | +5 | NEAR | DOWN | 0.61 | 0.66 | 0.17 |
| 12-09 06:32 | +10 stop | SOL | DOWN | 0.56 | 0.69 | 0.97 |
| 12-09 06:32 | +20 | SOL | DOWN | 0.57 | 0.78 | 1.79 |
| 12-09 06:32 | +15 | SOL | DOWN | 0.57 | 0.78 | 1.79 |
| 12-09 06:32 | +10 | SOL | DOWN | 0.58 | 0.69 | 0.77 |
| 12-09 06:32 | +5 | SOL | DOWN | 0.58 | 0.69 | 0.77 |
| 12-09 06:31 | +10 stop | ZEC | DOWN | 0.65 | 0.80 | 1.22 |
| 12-09 06:31 | +20 | ZEC | DOWN | 0.65 | 0.88 | 2.06 |
| 12-09 06:31 | +15 | ZEC | DOWN | 0.65 | 0.80 | 1.22 |
| 12-09 06:31 | +10 | ZEC | DOWN | 0.65 | 0.80 | 1.22 |
| 12-09 06:31 | +5 | ZEC | DOWN | 0.65 | 0.71 | 0.29 |
| 12-09 06:31 | +10 stop | DOGE | DOWN | 0.64 | 0.75 | 0.79 |
| 12-09 06:31 | +20 | DOGE | DOWN | 0.64 | 0.91 | 2.44 |
| 12-09 06:31 | +15 | DOGE | DOWN | 0.64 | 0.79 | 1.21 |
| 12-09 06:31 | +10 | DOGE | DOWN | 0.65 | 0.75 | 0.70 |
| 12-09 06:31 | +5 | DOGE | DOWN | 0.65 | 0.75 | 0.70 |
| 12-09 06:31 | +10 stop | BNB | DOWN | 0.65 | 0.79 | 1.12 |
| 12-09 06:31 | +20 | BNB | DOWN | 0.65 | 0.93 | 2.62 |
| 12-09 06:31 | +15 | BNB | DOWN | 0.65 | 0.80 | 1.22 |
| 12-09 06:31 | +10 | BNB | DOWN | 0.65 | 0.79 | 1.12 |
