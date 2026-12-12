# Range-Scalp Bot

*Updated Sat Dec 12 16:11 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 85056 | 74185 | 10871 (212) | 6 | $-23014.41 | -4.3% |
| **+10¢** | 63157 | 50434 | 12723 (265) | 6 | $-21726.34 | -5.5% |
| **+15¢** | 52861 | 39162 | 13699 (331) | 7 | $-19662.86 | -5.9% |
| **+20¢** | 47042 | 32635 | 14407 (408) | 7 | $-17754.17 | -6.0% |
| **+10¢ (15¢ stop)** | 103149 | 102866 | 283 (172) | 1 | $-37877.31 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-12 16:11 | +10 stop | XRP | UP | 0.52 | open |  |
| 12-12 16:08 | +10 stop | ZEC | UP | 0.62 | 0.44 | -2.15 |
| 12-12 16:07 | +15 | ZEC | DOWN | 0.63 | open |  |
| 12-12 16:06 | +10 | ZEC | DOWN | 0.60 | open |  |
| 12-12 16:05 | +10 stop | ZEC | DOWN | 0.59 | 0.39 | -2.34 |
| 12-12 16:05 | +10 stop | XRP | UP | 0.67 | 0.81 | 1.13 |
| 12-12 16:05 | +10 stop | HYPE | UP | 0.66 | 0.76 | 0.71 |
| 12-12 16:05 | +20 | HYPE | UP | 0.66 | open |  |
| 12-12 16:05 | +15 | HYPE | UP | 0.66 | open |  |
| 12-12 16:05 | +10 | HYPE | UP | 0.66 | 0.76 | 0.71 |
| 12-12 16:05 | +5 | HYPE | UP | 0.66 | 0.72 | 0.29 |
| 12-12 16:04 | +10 stop | NEAR | UP | 0.70 | 0.80 | 0.73 |
| 12-12 16:04 | +10 | NEAR | UP | 0.69 | 0.80 | 0.83 |
| 12-12 16:04 | +5 | NEAR | UP | 0.63 | 0.68 | 0.17 |
| 12-12 16:03 | +10 stop | XRP | UP | 0.54 | 0.64 | 0.65 |
| 12-12 16:03 | +10 stop | NEAR | UP | 0.51 | 0.65 | 1.06 |
| 12-12 16:03 | +20 | NEAR | UP | 0.51 | 0.73 | 1.88 |
| 12-12 16:03 | +15 | NEAR | UP | 0.51 | 0.68 | 1.36 |
| 12-12 16:03 | +10 | NEAR | UP | 0.51 | 0.65 | 1.06 |
| 12-12 16:03 | +5 | NEAR | UP | 0.51 | 0.59 | 0.45 |
| 12-12 16:03 | +10 stop | BNB | UP | 0.65 | 0.80 | 1.24 |
| 12-12 16:03 | +10 stop | ETH | UP | 0.64 | 0.80 | 1.31 |
| 12-12 16:03 | +10 stop | BTC | UP | 0.68 | 0.84 | 1.34 |
| 12-12 16:02 | +10 stop | ZEC | UP | 0.66 | 0.43 | -2.64 |
| 12-12 16:02 | +5 | ZEC | UP | 0.66 | open |  |
| 12-12 16:01 | +10 stop | ZEC | DOWN | 0.50 | 0.35 | -1.84 |
| 12-12 16:01 | +20 | ZEC | DOWN | 0.50 | open |  |
| 12-12 16:01 | +15 | ZEC | DOWN | 0.48 | 0.64 | 1.25 |
| 12-12 16:01 | +10 | ZEC | DOWN | 0.48 | 0.58 | 0.64 |
| 12-12 16:01 | +5 | ZEC | DOWN | 0.48 | 0.55 | 0.34 |
| 12-12 16:01 | +10 stop | XRP | DOWN | 0.65 | 0.46 | -2.24 |
| 12-12 16:01 | +20 | XRP | DOWN | 0.65 | open |  |
| 12-12 16:01 | +15 | XRP | DOWN | 0.65 | open |  |
| 12-12 16:01 | +10 | XRP | DOWN | 0.65 | open |  |
| 12-12 16:01 | +5 | XRP | DOWN | 0.65 | open |  |
| 12-12 16:01 | +10 stop | ETH | DOWN | 0.60 | 0.41 | -2.24 |
| 12-12 16:01 | +20 | ETH | DOWN | 0.60 | open |  |
| 12-12 16:01 | +15 | ETH | DOWN | 0.60 | open |  |
| 12-12 16:01 | +10 | ETH | DOWN | 0.60 | open |  |
| 12-12 16:01 | +5 | ETH | DOWN | 0.60 | open |  |
