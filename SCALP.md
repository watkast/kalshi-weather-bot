# Range-Scalp Bot

*Updated Sun Dec 13 23:14 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 85804 | 74821 | 10983 (215) | 5 | $-23297.27 | -4.3% |
| **+10¢** | 63719 | 50870 | 12849 (268) | 5 | $-21998.42 | -5.5% |
| **+15¢** | 53329 | 39493 | 13836 (338) | 6 | $-19925.33 | -6.0% |
| **+20¢** | 47456 | 32901 | 14555 (414) | 7 | $-18060.23 | -6.1% |
| **+10¢ (15¢ stop)** | 104121 | 103834 | 287 (174) | 0 | $-38286.89 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-13 23:12 | +10 stop | DOGE | UP | 0.49 | 0.59 | 0.65 |
| 12-13 23:11 | +10 stop | HYPE | DOWN | 0.55 | 0.76 | 1.79 |
| 12-13 23:10 | +10 stop | ZEC | DOWN | 0.70 | 0.85 | 1.26 |
| 12-13 23:10 | +5 | ZEC | DOWN | 0.70 | 0.75 | 0.21 |
| 12-13 23:10 | +10 stop | BTC | UP | 0.69 | 0.50 | -2.23 |
| 12-13 23:09 | +10 stop | HYPE | UP | 0.58 | 0.70 | 0.87 |
| 12-13 23:08 | +10 stop | SOL | DOWN | 0.60 | 0.76 | 1.33 |
| 12-13 23:08 | +10 stop | ZEC | DOWN | 0.55 | 0.66 | 0.76 |
| 12-13 23:08 | +10 stop | SOL | DOWN | 0.49 | 0.63 | 1.05 |
| 12-13 23:07 | +10 stop | ZEC | DOWN | 0.66 | 0.46 | -2.31 |
| 12-13 23:07 | +10 stop | DOGE | UP | 0.66 | 0.81 | 1.23 |
| 12-13 23:06 | +10 stop | ZEC | UP | 0.62 | 0.37 | -2.84 |
| 12-13 23:05 | +10 stop | ZEC | UP | 0.59 | 0.71 | 0.88 |
| 12-13 23:04 | +10 stop | BTC | UP | 0.71 | 0.56 | -1.83 |
| 12-13 23:04 | +10 stop | SOL | UP | 0.69 | 0.52 | -2.03 |
| 12-13 23:04 | +20 | SOL | UP | 0.69 | open |  |
| 12-13 23:04 | +15 | SOL | UP | 0.68 | open |  |
| 12-13 23:04 | +10 | SOL | UP | 0.69 | open |  |
| 12-13 23:04 | +5 | SOL | UP | 0.70 | open |  |
| 12-13 23:01 | +10 stop | BNB | DOWN | 0.52 | 0.62 | 0.65 |
| 12-13 23:01 | +20 | BNB | DOWN | 0.52 | open |  |
| 12-13 23:01 | +15 | BNB | DOWN | 0.52 | open |  |
| 12-13 23:01 | +10 | BNB | DOWN | 0.52 | 0.62 | 0.65 |
| 12-13 23:01 | +5 | BNB | DOWN | 0.52 | 0.62 | 0.65 |
| 12-13 23:01 | +10 stop | NEAR | DOWN | 0.61 | 0.46 | -1.85 |
| 12-13 23:01 | +20 | NEAR | DOWN | 0.61 | open |  |
| 12-13 23:01 | +15 | NEAR | DOWN | 0.61 | open |  |
| 12-13 23:01 | +10 | NEAR | DOWN | 0.61 | open |  |
| 12-13 23:01 | +5 | NEAR | DOWN | 0.60 | open |  |
| 12-13 23:01 | +10 stop | BTC | DOWN | 0.68 | 0.40 | -3.13 |
| 12-13 23:01 | +20 | BTC | DOWN | 0.68 | open |  |
| 12-13 23:01 | +15 | BTC | DOWN | 0.68 | 0.84 | 1.34 |
| 12-13 23:01 | +10 | BTC | DOWN | 0.68 | 0.81 | 1.03 |
| 12-13 23:01 | +5 | BTC | DOWN | 0.68 | 0.81 | 1.03 |
| 12-13 23:01 | +10 stop | HYPE | DOWN | 0.63 | 0.47 | -1.95 |
| 12-13 23:01 | +20 | HYPE | DOWN | 0.63 | 0.84 | 1.83 |
| 12-13 23:01 | +15 | HYPE | DOWN | 0.63 | 0.84 | 1.83 |
| 12-13 23:01 | +10 | HYPE | DOWN | 0.65 | 0.76 | 0.82 |
| 12-13 23:01 | +5 | HYPE | DOWN | 0.63 | 0.76 | 1.00 |
| 12-13 23:01 | +10 stop | DOGE | DOWN | 0.63 | 0.27 | -3.91 |
