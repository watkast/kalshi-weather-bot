# Range-Scalp Bot

*Updated Fri Jan 01 01:22 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 108963 | 95057 | 13906 (290) | 2 | $-29247.74 | -4.3% |
| **+10¢** | 80539 | 64236 | 16303 (362) | 2 | $-27902.87 | -5.5% |
| **+15¢** | 67334 | 49805 | 17529 (457) | 2 | $-25078.20 | -5.9% |
| **+20¢** | 59906 | 41479 | 18427 (560) | 3 | $-22506.43 | -6.0% |
| **+10¢ (15¢ stop)** | 130972 | 130576 | 396 (239) | 1 | $-46296.32 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-01 01:21 | +10 stop | BTC | DOWN | 0.71 | open |  |
| 01-01 01:20 | +10 stop | HYPE | DOWN | 0.68 | 0.82 | 1.13 |
| 01-01 01:20 | +20 | HYPE | DOWN | 0.68 | open |  |
| 01-01 01:20 | +15 | HYPE | DOWN | 0.68 | 0.83 | 1.24 |
| 01-01 01:20 | +10 | HYPE | DOWN | 0.68 | 0.82 | 1.14 |
| 01-01 01:20 | +5 | HYPE | DOWN | 0.68 | 0.82 | 1.14 |
| 01-01 01:18 | +10 stop | BTC | DOWN | 0.64 | 0.74 | 0.69 |
| 01-01 01:16 | +10 stop | DOGE | DOWN | 0.68 | 0.79 | 0.82 |
| 01-01 01:16 | +20 | DOGE | DOWN | 0.68 | 0.94 | 2.35 |
| 01-01 01:16 | +15 | DOGE | DOWN | 0.68 | 0.94 | 2.35 |
| 01-01 01:16 | +10 | DOGE | DOWN | 0.68 | 0.79 | 0.82 |
| 01-01 01:16 | +5 | DOGE | DOWN | 0.68 | 0.79 | 0.82 |
| 01-01 01:16 | +10 stop | SOL | DOWN | 0.62 | 0.83 | 1.83 |
| 01-01 01:16 | +20 | SOL | DOWN | 0.62 | 0.83 | 1.83 |
| 01-01 01:16 | +15 | SOL | DOWN | 0.62 | 0.83 | 1.83 |
| 01-01 01:16 | +10 | SOL | DOWN | 0.62 | 0.83 | 1.83 |
| 01-01 01:16 | +5 | SOL | DOWN | 0.62 | 0.83 | 1.83 |
| 01-01 01:16 | +10 stop | XRP | DOWN | 0.66 | 0.77 | 0.81 |
| 01-01 01:16 | +20 | XRP | DOWN | 0.66 | 0.87 | 1.86 |
| 01-01 01:16 | +15 | XRP | DOWN | 0.66 | 0.87 | 1.86 |
| 01-01 01:16 | +10 | XRP | DOWN | 0.66 | 0.77 | 0.81 |
| 01-01 01:16 | +5 | XRP | DOWN | 0.66 | 0.77 | 0.81 |
| 01-01 01:16 | +10 stop | NEAR | DOWN | 0.71 | 0.81 | 0.74 |
| 01-01 01:16 | +20 | NEAR | DOWN | 0.71 | 0.91 | 1.82 |
| 01-01 01:16 | +15 | NEAR | DOWN | 0.71 | 0.87 | 1.37 |
| 01-01 01:16 | +10 | NEAR | DOWN | 0.71 | 0.81 | 0.74 |
| 01-01 01:16 | +5 | NEAR | DOWN | 0.71 | 0.81 | 0.74 |
| 01-01 01:15 | +10 stop | BNB | UP | 0.63 | 0.29 | -3.72 |
| 01-01 01:15 | +20 | BNB | UP | 0.63 | open |  |
| 01-01 01:15 | +15 | BNB | UP | 0.64 | open |  |
| 01-01 01:15 | +10 | BNB | UP | 0.64 | open |  |
| 01-01 01:15 | +5 | BNB | UP | 0.64 | open |  |
| 01-01 01:15 | +10 stop | BTC | UP | 0.58 | 0.38 | -2.35 |
| 01-01 01:15 | +20 | BTC | UP | 0.58 | open |  |
| 01-01 01:15 | +15 | BTC | UP | 0.58 | open |  |
| 01-01 01:15 | +10 | BTC | UP | 0.58 | open |  |
| 01-01 01:15 | +5 | BTC | UP | 0.58 | open |  |
| 01-01 01:14 | +10 stop | ETH | DOWN | 0.33 | 0.61 | 2.47 |
| 01-01 01:14 | +20 | ETH | DOWN | 0.34 | 0.61 | 2.37 |
| 01-01 01:14 | +15 | ETH | DOWN | 0.36 | 0.61 | 2.16 |
