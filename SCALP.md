# Range-Scalp Bot

*Updated Tue Dec 22 00:11 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 95333 | 83167 | 12166 (250) | 0 | $-25527.32 | -4.3% |
| **+10¢** | 70613 | 56383 | 14230 (306) | 1 | $-24121.22 | -5.4% |
| **+15¢** | 59093 | 43786 | 15307 (390) | 2 | $-21591.42 | -5.8% |
| **+20¢** | 52551 | 36454 | 16097 (480) | 2 | $-19425.69 | -5.9% |
| **+10¢ (15¢ stop)** | 115106 | 114775 | 331 (199) | 1 | $-41569.28 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 00:09 | +10 stop | BTC | DOWN | 0.66 | 0.80 | 1.12 |
| 12-22 00:08 | +10 stop | DOGE | DOWN | 0.69 | 0.80 | 0.83 |
| 12-22 00:08 | +10 | DOGE | DOWN | 0.68 | 0.80 | 0.92 |
| 12-22 00:08 | +10 stop | XRP | DOWN | 0.68 | open |  |
| 12-22 00:08 | +5 | XRP | DOWN | 0.68 | 0.75 | 0.40 |
| 12-22 00:08 | +5 | DOGE | DOWN | 0.71 | 0.80 | 0.64 |
| 12-22 00:06 | +10 stop | BTC | DOWN | 0.60 | 0.72 | 0.88 |
| 12-22 00:06 | +10 stop | XRP | UP | 0.63 | 0.46 | -2.05 |
| 12-22 00:05 | +10 stop | ZEC | UP | 0.60 | 0.74 | 1.04 |
| 12-22 00:05 | +5 | DOGE | DOWN | 0.54 | 0.64 | 0.65 |
| 12-22 00:04 | +10 stop | ZEC | DOWN | 0.57 | 0.41 | -1.95 |
| 12-22 00:04 | +10 stop | BTC | DOWN | 0.70 | 0.55 | -1.83 |
| 12-22 00:04 | +10 | BTC | DOWN | 0.70 | 0.80 | 0.73 |
| 12-22 00:04 | +10 stop | XRP | DOWN | 0.64 | 0.48 | -1.95 |
| 12-22 00:03 | +10 stop | NEAR | DOWN | 0.68 | 0.78 | 0.71 |
| 12-22 00:03 | +15 | NEAR | DOWN | 0.68 | 0.89 | 1.87 |
| 12-22 00:03 | +10 | NEAR | DOWN | 0.68 | 0.78 | 0.71 |
| 12-22 00:03 | +10 stop | DOGE | DOWN | 0.55 | 0.68 | 0.96 |
| 12-22 00:03 | +20 | DOGE | DOWN | 0.55 | 0.80 | 2.20 |
| 12-22 00:03 | +15 | DOGE | DOWN | 0.55 | 0.70 | 1.17 |
| 12-22 00:03 | +10 | DOGE | DOWN | 0.55 | 0.68 | 0.96 |
| 12-22 00:03 | +5 | DOGE | DOWN | 0.55 | 0.64 | 0.55 |
| 12-22 00:03 | +5 | NEAR | DOWN | 0.67 | 0.73 | 0.30 |
| 12-22 00:03 | +5 | ETH | DOWN | 0.67 | 0.72 | 0.19 |
| 12-22 00:02 | +5 | BTC | DOWN | 0.69 | 0.80 | 0.83 |
| 12-22 00:02 | +10 stop | ZEC | UP | 0.57 | 0.42 | -1.86 |
| 12-22 00:02 | +20 | ZEC | UP | 0.57 | 0.79 | 1.90 |
| 12-22 00:02 | +15 | ZEC | UP | 0.57 | 0.74 | 1.38 |
| 12-22 00:02 | +10 | ZEC | UP | 0.57 | 0.74 | 1.38 |
| 12-22 00:02 | +5 | ZEC | UP | 0.57 | 0.65 | 0.46 |
| 12-22 00:01 | +10 stop | NEAR | DOWN | 0.54 | 0.68 | 1.06 |
| 12-22 00:01 | +20 | NEAR | DOWN | 0.54 | 0.77 | 1.99 |
| 12-22 00:01 | +15 | NEAR | DOWN | 0.53 | 0.68 | 1.16 |
| 12-22 00:01 | +10 | NEAR | DOWN | 0.53 | 0.68 | 1.16 |
| 12-22 00:01 | +5 | NEAR | DOWN | 0.53 | 0.58 | 0.14 |
| 12-22 00:01 | +10 stop | SOL | UP | 0.61 | 0.72 | 0.78 |
| 12-22 00:01 | +20 | SOL | UP | 0.61 | 0.81 | 1.72 |
| 12-22 00:01 | +15 | SOL | UP | 0.61 | 0.76 | 1.20 |
| 12-22 00:01 | +10 | SOL | UP | 0.61 | 0.72 | 0.78 |
| 12-22 00:01 | +5 | SOL | UP | 0.61 | 0.67 | 0.27 |
