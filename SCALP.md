# Range-Scalp Bot

*Updated Thu Dec 10 16:00 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 84142 | 73381 | 10761 (207) | 1 | $-22823.50 | -4.3% |
| **+10¢** | 62470 | 49872 | 12598 (259) | 3 | $-21615.62 | -5.5% |
| **+15¢** | 52305 | 38738 | 13567 (324) | 3 | $-19602.48 | -6.0% |
| **+20¢** | 46557 | 32289 | 14268 (400) | 3 | $-17702.04 | -6.1% |
| **+10¢ (15¢ stop)** | 102114 | 101838 | 276 (167) | 0 | $-37723.55 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-10 15:56 | +10 stop | XRP | DOWN | 0.62 | 0.84 | 1.93 |
| 12-10 15:56 | +20 | XRP | DOWN | 0.63 | 0.84 | 1.83 |
| 12-10 15:56 | +15 | XRP | DOWN | 0.63 | 0.84 | 1.83 |
| 12-10 15:56 | +10 | XRP | DOWN | 0.63 | 0.84 | 1.83 |
| 12-10 15:56 | +5 | XRP | DOWN | 0.63 | 0.84 | 1.83 |
| 12-10 15:54 | +10 stop | ETH | DOWN | 0.64 | 0.75 | 0.79 |
| 12-10 15:53 | +10 stop | HYPE | DOWN | 0.65 | 0.75 | 0.70 |
| 12-10 15:53 | +10 stop | XRP | DOWN | 0.54 | 0.74 | 1.68 |
| 12-10 15:53 | +15 | XRP | DOWN | 0.56 | 0.74 | 1.48 |
| 12-10 15:53 | +10 | XRP | DOWN | 0.56 | 0.74 | 1.48 |
| 12-10 15:53 | +5 | XRP | DOWN | 0.56 | 0.62 | 0.25 |
| 12-10 15:53 | +10 stop | BNB | DOWN | 0.66 | 0.78 | 0.91 |
| 12-10 15:53 | +15 | BNB | DOWN | 0.65 | 0.83 | 1.54 |
| 12-10 15:53 | +5 | BNB | DOWN | 0.65 | 0.78 | 1.01 |
| 12-10 15:53 | +10 stop | DOGE | DOWN | 0.68 | 0.82 | 1.13 |
| 12-10 15:53 | +20 | DOGE | DOWN | 0.68 | 0.95 | 2.47 |
| 12-10 15:53 | +15 | DOGE | DOWN | 0.69 | 0.95 | 2.38 |
| 12-10 15:53 | +10 | DOGE | DOWN | 0.69 | 0.82 | 1.04 |
| 12-10 15:53 | +5 | DOGE | DOWN | 0.69 | 0.76 | 0.42 |
| 12-10 15:52 | +10 stop | HYPE | DOWN | 0.71 | 0.56 | -1.83 |
| 12-10 15:51 | +10 stop | HYPE | DOWN | 0.55 | 0.66 | 0.76 |
| 12-10 15:51 | +5 | ETH | DOWN | 0.58 | 0.68 | 0.67 |
| 12-10 15:50 | +10 stop | XRP | DOWN | 0.65 | 0.75 | 0.70 |
| 12-10 15:50 | +10 | XRP | DOWN | 0.65 | 0.75 | 0.70 |
| 12-10 15:50 | +5 | XRP | DOWN | 0.65 | 0.73 | 0.50 |
| 12-10 15:50 | +10 | BNB | DOWN | 0.68 | 0.78 | 0.71 |
| 12-10 15:49 | +10 stop | DOGE | DOWN | 0.69 | 0.82 | 1.04 |
| 12-10 15:49 | +10 | DOGE | DOWN | 0.69 | 0.82 | 1.04 |
| 12-10 15:49 | +5 | DOGE | DOWN | 0.69 | 0.78 | 0.62 |
| 12-10 15:49 | +10 stop | BNB | DOWN | 0.67 | 0.52 | -1.84 |
| 12-10 15:49 | +5 | ETH | DOWN | 0.55 | 0.60 | 0.15 |
| 12-10 15:48 | +5 | DOGE | DOWN | 0.61 | 0.67 | 0.27 |
| 12-10 15:48 | +10 stop | HYPE | DOWN | 0.61 | 0.74 | 0.99 |
| 12-10 15:48 | +5 | BNB | DOWN | 0.66 | 0.73 | 0.40 |
| 12-10 15:48 | +10 stop | ETH | DOWN | 0.56 | 0.40 | -1.95 |
| 12-10 15:48 | +5 | ETH | DOWN | 0.55 | 0.64 | 0.60 |
| 12-10 15:47 | +10 stop | NEAR | DOWN | 0.70 | 0.83 | 1.05 |
| 12-10 15:47 | +20 | NEAR | DOWN | 0.70 | 0.90 | 1.78 |
| 12-10 15:47 | +15 | NEAR | DOWN | 0.70 | 0.88 | 1.57 |
| 12-10 15:47 | +10 | NEAR | DOWN | 0.70 | 0.83 | 1.05 |
