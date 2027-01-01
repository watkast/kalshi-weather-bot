# Range-Scalp Bot

*Updated Fri Jan 01 04:57 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 109217 | 95272 | 13945 (291) | 3 | $-29367.88 | -4.3% |
| **+10¢** | 80732 | 64389 | 16343 (362) | 4 | $-27992.55 | -5.5% |
| **+15¢** | 67489 | 49914 | 17575 (457) | 4 | $-25197.73 | -6.0% |
| **+20¢** | 60050 | 41577 | 18473 (560) | 4 | $-22594.87 | -6.0% |
| **+10¢ (15¢ stop)** | 131296 | 130900 | 396 (239) | 0 | $-46398.81 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-01 04:54 | +10 stop | BTC | UP | 0.68 | 0.80 | 0.92 |
| 01-01 04:54 | +10 stop | SOL | UP | 0.66 | 0.84 | 1.54 |
| 01-01 04:54 | +10 stop | NEAR | UP | 0.64 | 0.76 | 0.90 |
| 01-01 04:54 | +20 | NEAR | UP | 0.64 | 0.84 | 1.73 |
| 01-01 04:54 | +15 | NEAR | UP | 0.64 | 0.84 | 1.73 |
| 01-01 04:54 | +10 | NEAR | UP | 0.64 | 0.76 | 0.90 |
| 01-01 04:54 | +5 | NEAR | UP | 0.64 | 0.76 | 0.90 |
| 01-01 04:53 | +10 stop | BNB | UP | 0.49 | 0.32 | -2.04 |
| 01-01 04:53 | +10 stop | BTC | UP | 0.58 | 0.71 | 0.97 |
| 01-01 04:52 | +10 stop | SOL | UP | 0.70 | 0.81 | 0.84 |
| 01-01 04:51 | +5 | HYPE | DOWN | 0.71 | 0.78 | 0.43 |
| 01-01 04:51 | +10 | BNB | UP | 0.71 | open |  |
| 01-01 04:51 | +5 | BNB | UP | 0.71 | open |  |
| 01-01 04:50 | +10 stop | BTC | UP | 0.69 | 0.52 | -2.03 |
| 01-01 04:50 | +10 | BTC | UP | 0.69 | 0.80 | 0.83 |
| 01-01 04:50 | +5 | BTC | UP | 0.70 | 0.80 | 0.73 |
| 01-01 04:50 | +10 stop | HYPE | DOWN | 0.68 | 0.78 | 0.71 |
| 01-01 04:50 | +5 | NEAR | UP | 0.68 | 0.77 | 0.62 |
| 01-01 04:50 | +10 stop | SOL | UP | 0.67 | 0.83 | 1.34 |
| 01-01 04:50 | +10 stop | BNB | UP | 0.69 | 0.52 | -2.03 |
| 01-01 04:50 | +5 | ETH | UP | 0.69 | 0.75 | 0.31 |
| 01-01 04:49 | +10 stop | ETH | UP | 0.61 | 0.75 | 1.09 |
| 01-01 04:49 | +10 stop | HYPE | DOWN | 0.64 | 0.46 | -2.15 |
| 01-01 04:49 | +20 | HYPE | DOWN | 0.64 | 0.91 | 2.48 |
| 01-01 04:49 | +15 | HYPE | DOWN | 0.64 | 0.80 | 1.31 |
| 01-01 04:49 | +10 | HYPE | DOWN | 0.64 | 0.78 | 1.10 |
| 01-01 04:49 | +5 | HYPE | DOWN | 0.64 | 0.69 | 0.18 |
| 01-01 04:49 | +10 stop | NEAR | UP | 0.67 | 0.77 | 0.71 |
| 01-01 04:49 | +10 stop | SOL | DOWN | 0.69 | 0.52 | -2.03 |
| 01-01 04:49 | +20 | SOL | DOWN | 0.69 | open |  |
| 01-01 04:49 | +15 | SOL | DOWN | 0.69 | open |  |
| 01-01 04:49 | +10 | SOL | DOWN | 0.69 | open |  |
| 01-01 04:49 | +5 | SOL | DOWN | 0.69 | open |  |
| 01-01 04:49 | +10 stop | BNB | DOWN | 0.56 | 0.35 | -2.44 |
| 01-01 04:49 | +10 stop | NEAR | DOWN | 0.39 | 0.56 | 1.37 |
| 01-01 04:47 | +10 stop | ETH | DOWN | 0.61 | 0.45 | -1.95 |
| 01-01 04:47 | +10 stop | DOGE | DOWN | 0.67 | 0.49 | -2.14 |
| 01-01 04:47 | +20 | DOGE | DOWN | 0.67 | open |  |
| 01-01 04:47 | +15 | DOGE | DOWN | 0.67 | open |  |
| 01-01 04:47 | +10 | DOGE | DOWN | 0.66 | open |  |
