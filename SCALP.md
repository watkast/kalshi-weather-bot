# Range-Scalp Bot

*Updated Fri Dec 04 02:59 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 78457 | 68438 | 10019 (176) | 0 | $-21256.74 | -4.3% |
| **+10¢** | 58352 | 46633 | 11719 (223) | 2 | $-20019.82 | -5.5% |
| **+15¢** | 48874 | 36256 | 12618 (284) | 3 | $-18002.28 | -5.9% |
| **+20¢** | 43494 | 30211 | 13283 (355) | 2 | $-16345.99 | -6.0% |
| **+10¢ (15¢ stop)** | 95475 | 95242 | 233 (138) | 0 | $-35505.10 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-04 02:57 | +10 stop | DOGE | UP | 0.71 | 0.81 | 0.74 |
| 12-04 02:57 | +5 | DOGE | UP | 0.71 | 0.81 | 0.74 |
| 12-04 02:56 | +10 stop | ETH | UP | 0.57 | 0.80 | 2.00 |
| 12-04 02:55 | +10 stop | ETH | UP | 0.71 | 0.53 | -2.13 |
| 12-04 02:55 | +5 | ETH | UP | 0.69 | 0.80 | 0.83 |
| 12-04 02:55 | +10 stop | BTC | DOWN | 0.45 | 0.28 | -2.03 |
| 12-04 02:55 | +10 | BTC | DOWN | 0.44 | 0.54 | 0.64 |
| 12-04 02:55 | +5 | BTC | DOWN | 0.42 | 0.54 | 0.84 |
| 12-04 02:55 | +10 stop | ETH | DOWN | 0.54 | 0.36 | -2.15 |
| 12-04 02:55 | +5 | ETH | DOWN | 0.54 | 0.61 | 0.35 |
| 12-04 02:54 | +10 stop | NEAR | DOWN | 0.58 | 0.26 | -3.52 |
| 12-04 02:54 | +5 | NEAR | DOWN | 0.58 | 0.65 | 0.36 |
| 12-04 02:54 | +10 | DOGE | DOWN | 0.55 | open |  |
| 12-04 02:54 | +5 | DOGE | DOWN | 0.55 | 0.63 | 0.45 |
| 12-04 02:54 | +10 stop | HYPE | DOWN | 0.54 | 0.66 | 0.86 |
| 12-04 02:54 | +10 stop | XRP | DOWN | 0.63 | 0.35 | -3.13 |
| 12-04 02:53 | +10 stop | DOGE | DOWN | 0.65 | 0.42 | -2.64 |
| 12-04 02:53 | +15 | DOGE | DOWN | 0.65 | open |  |
| 12-04 02:53 | +10 | DOGE | DOWN | 0.64 | 0.74 | 0.69 |
| 12-04 02:53 | +5 | DOGE | DOWN | 0.64 | 0.74 | 0.69 |
| 12-04 02:53 | +10 stop | SOL | UP | 0.66 | 0.76 | 0.72 |
| 12-04 02:53 | +20 | SOL | UP | 0.66 | 0.90 | 2.18 |
| 12-04 02:53 | +15 | SOL | UP | 0.65 | 0.90 | 2.27 |
| 12-04 02:53 | +10 | SOL | UP | 0.65 | 0.76 | 0.81 |
| 12-04 02:53 | +5 | SOL | UP | 0.65 | 0.73 | 0.50 |
| 12-04 02:53 | +10 stop | BTC | DOWN | 0.69 | 0.79 | 0.73 |
| 12-04 02:53 | +20 | BTC | DOWN | 0.69 | open |  |
| 12-04 02:53 | +15 | BTC | DOWN | 0.69 | open |  |
| 12-04 02:53 | +10 | BTC | DOWN | 0.67 | 0.79 | 0.92 |
| 12-04 02:53 | +5 | BTC | DOWN | 0.68 | 0.74 | 0.30 |
| 12-04 02:53 | +10 stop | NEAR | UP | 0.52 | 0.36 | -1.95 |
| 12-04 02:53 | +10 | NEAR | UP | 0.52 | 0.73 | 1.78 |
| 12-04 02:53 | +5 | NEAR | UP | 0.51 | 0.60 | 0.55 |
| 12-04 02:53 | +10 stop | XRP | UP | 0.46 | 0.59 | 0.95 |
| 12-04 02:53 | +5 | ETH | UP | 0.34 | 0.55 | 1.76 |
| 12-04 02:52 | +10 stop | XRP | UP | 0.69 | 0.48 | -2.43 |
| 12-04 02:52 | +20 | XRP | UP | 0.69 | 0.91 | 1.94 |
| 12-04 02:52 | +15 | XRP | UP | 0.69 | 0.86 | 1.41 |
| 12-04 02:52 | +10 | XRP | UP | 0.69 | 0.84 | 1.25 |
| 12-04 02:52 | +5 | XRP | UP | 0.69 | 0.78 | 0.62 |
