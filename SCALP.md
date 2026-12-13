# Range-Scalp Bot

*Updated Sun Dec 13 12:09 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 85772 | 74793 | 10979 (215) | 3 | $-23289.06 | -4.3% |
| **+10¢** | 63689 | 50845 | 12844 (268) | 2 | $-21992.03 | -5.5% |
| **+15¢** | 53303 | 39473 | 13830 (337) | 3 | $-19926.95 | -6.0% |
| **+20¢** | 47432 | 32885 | 14547 (413) | 3 | $-18049.67 | -6.1% |
| **+10¢ (15¢ stop)** | 104070 | 103784 | 286 (174) | 2 | $-38275.88 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-13 12:09 | +10 stop | NEAR | DOWN | 0.55 | open |  |
| 12-13 12:08 | +10 stop | HYPE | UP | 0.56 | open |  |
| 12-13 12:07 | +10 stop | HYPE | DOWN | 0.64 | 0.49 | -1.85 |
| 12-13 12:07 | +10 stop | NEAR | UP | 0.71 | 0.41 | -3.32 |
| 12-13 12:06 | +10 stop | NEAR | DOWN | 0.62 | 0.41 | -2.43 |
| 12-13 12:05 | +10 stop | ZEC | DOWN | 0.69 | 0.81 | 0.94 |
| 12-13 12:04 | +10 stop | DOGE | DOWN | 0.68 | 0.85 | 1.45 |
| 12-13 12:04 | +10 | DOGE | DOWN | 0.68 | 0.85 | 1.45 |
| 12-13 12:04 | +5 | DOGE | DOWN | 0.71 | 0.77 | 0.32 |
| 12-13 12:03 | +10 stop | BTC | DOWN | 0.63 | 0.74 | 0.79 |
| 12-13 12:03 | +10 | BTC | DOWN | 0.63 | 0.74 | 0.79 |
| 12-13 12:02 | +10 stop | HYPE | UP | 0.62 | 0.42 | -2.35 |
| 12-13 12:02 | +20 | HYPE | UP | 0.63 | open |  |
| 12-13 12:02 | +15 | HYPE | UP | 0.63 | open |  |
| 12-13 12:02 | +10 | HYPE | UP | 0.63 | open |  |
| 12-13 12:02 | +5 | HYPE | UP | 0.62 | open |  |
| 12-13 12:02 | +5 | BTC | DOWN | 0.64 | 0.74 | 0.69 |
| 12-13 12:02 | +10 stop | ZEC | DOWN | 0.71 | 0.49 | -2.53 |
| 12-13 12:02 | +20 | ZEC | DOWN | 0.71 | open |  |
| 12-13 12:02 | +15 | ZEC | DOWN | 0.71 | open |  |
| 12-13 12:02 | +10 | ZEC | DOWN | 0.71 | 0.81 | 0.74 |
| 12-13 12:02 | +5 | ZEC | DOWN | 0.71 | 0.76 | 0.22 |
| 12-13 12:02 | +5 | XRP | UP | 0.54 | open |  |
| 12-13 12:01 | +10 stop | BTC | DOWN | 0.55 | 0.67 | 0.86 |
| 12-13 12:01 | +20 | BTC | DOWN | 0.55 | 0.75 | 1.68 |
| 12-13 12:01 | +15 | BTC | DOWN | 0.55 | 0.74 | 1.58 |
| 12-13 12:01 | +10 | BTC | DOWN | 0.55 | 0.67 | 0.86 |
| 12-13 12:01 | +5 | BTC | DOWN | 0.55 | 0.62 | 0.35 |
| 12-13 12:01 | +10 stop | NEAR | DOWN | 0.69 | 0.54 | -1.88 |
| 12-13 12:01 | +20 | NEAR | DOWN | 0.69 | open |  |
| 12-13 12:01 | +15 | NEAR | DOWN | 0.69 | open |  |
| 12-13 12:01 | +10 | NEAR | DOWN | 0.69 | open |  |
| 12-13 12:01 | +5 | NEAR | DOWN | 0.69 | open |  |
| 12-13 12:01 | +10 stop | BNB | DOWN | 0.67 | 0.80 | 1.00 |
| 12-13 12:01 | +20 | BNB | DOWN | 0.67 | 0.88 | 1.84 |
| 12-13 12:01 | +15 | BNB | DOWN | 0.67 | 0.83 | 1.32 |
| 12-13 12:01 | +10 | BNB | DOWN | 0.67 | 0.80 | 1.00 |
| 12-13 12:01 | +5 | BNB | DOWN | 0.67 | 0.72 | 0.19 |
| 12-13 12:01 | +10 stop | SOL | DOWN | 0.65 | 0.78 | 1.04 |
| 12-13 12:01 | +20 | SOL | DOWN | 0.64 | 0.84 | 1.73 |
