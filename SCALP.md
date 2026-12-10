# Range-Scalp Bot

*Updated Thu Dec 10 16:11 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 84162 | 73400 | 10762 (207) | 1 | $-22820.44 | -4.3% |
| **+10¢** | 62487 | 49886 | 12601 (259) | 1 | $-21622.10 | -5.5% |
| **+15¢** | 52315 | 38745 | 13570 (324) | 2 | $-19610.12 | -6.0% |
| **+20¢** | 46567 | 32296 | 14271 (400) | 2 | $-17707.29 | -6.1% |
| **+10¢ (15¢ stop)** | 102135 | 101859 | 276 (167) | 1 | $-37727.76 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-10 16:10 | +10 stop | NEAR | UP | 0.70 | 0.82 | 0.98 |
| 12-10 16:10 | +10 | NEAR | UP | 0.66 | 0.78 | 0.91 |
| 12-10 16:10 | +5 | NEAR | UP | 0.66 | 0.71 | 0.19 |
| 12-10 16:07 | +10 stop | ZEC | DOWN | 0.64 | open |  |
| 12-10 16:07 | +10 stop | NEAR | UP | 0.54 | 0.72 | 1.48 |
| 12-10 16:06 | +10 | BTC | UP | 0.69 | 0.79 | 0.73 |
| 12-10 16:06 | +5 | BTC | UP | 0.69 | 0.75 | 0.31 |
| 12-10 16:06 | +5 | ZEC | DOWN | 0.59 | open |  |
| 12-10 16:06 | +10 stop | NEAR | DOWN | 0.54 | 0.38 | -1.95 |
| 12-10 16:05 | +10 | XRP | DOWN | 0.65 | 0.81 | 1.33 |
| 12-10 16:05 | +5 | XRP | DOWN | 0.65 | 0.81 | 1.33 |
| 12-10 16:05 | +5 | SOL | UP | 0.63 | 0.68 | 0.17 |
| 12-10 16:05 | +5 | DOGE | UP | 0.63 | 0.70 | 0.38 |
| 12-10 16:05 | +10 stop | ETH | UP | 0.67 | 0.81 | 1.14 |
| 12-10 16:05 | +10 | ETH | UP | 0.66 | 0.76 | 0.71 |
| 12-10 16:05 | +5 | ETH | UP | 0.67 | 0.76 | 0.61 |
| 12-10 16:05 | +5 | BTC | UP | 0.55 | 0.66 | 0.76 |
| 12-10 16:04 | +10 stop | HYPE | UP | 0.59 | 0.69 | 0.68 |
| 12-10 16:04 | +10 | HYPE | UP | 0.59 | 0.69 | 0.68 |
| 12-10 16:04 | +5 | HYPE | UP | 0.59 | 0.66 | 0.37 |
| 12-10 16:04 | +10 stop | BNB | UP | 0.60 | 0.70 | 0.68 |
| 12-10 16:04 | +10 stop | DOGE | UP | 0.56 | 0.70 | 1.07 |
| 12-10 16:04 | +10 | BTC | UP | 0.55 | 0.66 | 0.76 |
| 12-10 16:04 | +5 | BTC | UP | 0.55 | 0.64 | 0.55 |
| 12-10 16:04 | +10 stop | BTC | UP | 0.66 | 0.79 | 1.02 |
| 12-10 16:03 | +10 stop | ZEC | DOWN | 0.59 | 0.44 | -1.85 |
| 12-10 16:03 | +20 | ZEC | DOWN | 0.59 | open |  |
| 12-10 16:03 | +15 | ZEC | DOWN | 0.59 | open |  |
| 12-10 16:03 | +10 | ZEC | DOWN | 0.60 | open |  |
| 12-10 16:03 | +5 | ZEC | DOWN | 0.60 | 0.66 | 0.27 |
| 12-10 16:03 | +5 | HYPE | UP | 0.62 | 0.72 | 0.68 |
| 12-10 16:03 | +10 stop | BNB | UP | 0.58 | 0.69 | 0.77 |
| 12-10 16:03 | +10 stop | BTC | DOWN | 0.44 | 0.56 | 0.84 |
| 12-10 16:03 | +10 stop | NEAR | DOWN | 0.53 | 0.64 | 0.79 |
| 12-10 16:02 | +10 stop | DOGE | DOWN | 0.55 | 0.37 | -2.15 |
| 12-10 16:02 | +10 stop | XRP | DOWN | 0.64 | 0.46 | -2.15 |
| 12-10 16:02 | +20 | XRP | DOWN | 0.64 | 0.84 | 1.73 |
| 12-10 16:02 | +15 | XRP | DOWN | 0.64 | 0.81 | 1.42 |
| 12-10 16:02 | +10 | XRP | DOWN | 0.63 | 0.73 | 0.69 |
| 12-10 16:02 | +5 | XRP | DOWN | 0.63 | 0.70 | 0.38 |
