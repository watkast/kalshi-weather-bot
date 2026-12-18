# Range-Scalp Bot

*Updated Fri Dec 18 01:14 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 89153 | 77758 | 11395 (230) | 7 | $-24018.02 | -4.3% |
| **+10¢** | 66143 | 52816 | 13327 (286) | 7 | $-22598.93 | -5.4% |
| **+15¢** | 55370 | 41030 | 14340 (363) | 7 | $-20299.14 | -5.8% |
| **+20¢** | 49271 | 34196 | 15075 (445) | 8 | $-18230.79 | -5.9% |
| **+10¢ (15¢ stop)** | 107905 | 107600 | 305 (185) | 0 | $-39245.47 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-18 01:13 | +10 stop | BTC | DOWN | 0.32 | 0.59 | 2.37 |
| 12-18 01:13 | +10 stop | HYPE | UP | 0.65 | 0.30 | -3.81 |
| 12-18 01:13 | +15 | HYPE | UP | 0.63 | 0.92 | 2.72 |
| 12-18 01:13 | +10 | HYPE | UP | 0.63 | 0.92 | 2.72 |
| 12-18 01:13 | +5 | HYPE | UP | 0.66 | 0.92 | 2.43 |
| 12-18 01:13 | +10 stop | HYPE | DOWN | 0.35 | 0.60 | 2.17 |
| 12-18 01:13 | +15 | HYPE | DOWN | 0.35 | 0.60 | 2.17 |
| 12-18 01:13 | +10 | HYPE | DOWN | 0.35 | 0.60 | 2.17 |
| 12-18 01:13 | +5 | HYPE | DOWN | 0.34 | 0.60 | 2.27 |
| 12-18 01:11 | +10 stop | HYPE | DOWN | 0.55 | 0.69 | 1.07 |
| 12-18 01:11 | +20 | HYPE | DOWN | 0.55 | open |  |
| 12-18 01:11 | +15 | HYPE | DOWN | 0.55 | 0.70 | 1.17 |
| 12-18 01:11 | +10 | HYPE | DOWN | 0.55 | 0.69 | 1.07 |
| 12-18 01:11 | +5 | HYPE | DOWN | 0.55 | 0.61 | 0.25 |
| 12-18 01:10 | +10 stop | BTC | DOWN | 0.66 | 0.77 | 0.81 |
| 12-18 01:10 | +10 stop | XRP | DOWN | 0.71 | 0.86 | 1.26 |
| 12-18 01:10 | +10 stop | BNB | DOWN | 0.68 | 0.84 | 1.34 |
| 12-18 01:10 | +15 | BTC | UP | 0.61 | 0.98 | 3.52 |
| 12-18 01:10 | +10 | BTC | UP | 0.61 | 0.98 | 3.52 |
| 12-18 01:08 | +10 stop | BTC | UP | 0.68 | 0.50 | -2.14 |
| 12-18 01:08 | +5 | BTC | UP | 0.71 | 0.98 | 2.54 |
| 12-18 01:08 | +5 | ETH | UP | 0.63 | open |  |
| 12-18 01:08 | +10 stop | BNB | UP | 0.68 | 0.50 | -2.14 |
| 12-18 01:08 | +10 | BNB | UP | 0.68 | open |  |
| 12-18 01:08 | +5 | BNB | UP | 0.68 | open |  |
| 12-18 01:08 | +5 | XRP | UP | 0.65 | open |  |
| 12-18 01:08 | +10 | DOGE | UP | 0.62 | open |  |
| 12-18 01:07 | +10 | HYPE | DOWN | 0.68 | 0.78 | 0.71 |
| 12-18 01:07 | +5 | HYPE | DOWN | 0.67 | 0.78 | 0.81 |
| 12-18 01:07 | +10 stop | BTC | DOWN | 0.51 | 0.33 | -2.14 |
| 12-18 01:07 | +10 stop | DOGE | UP | 0.66 | 0.31 | -3.81 |
| 12-18 01:07 | +5 | DOGE | UP | 0.66 | open |  |
| 12-18 01:07 | +10 stop | SOL | DOWN | 0.66 | 0.82 | 1.34 |
| 12-18 01:07 | +10 stop | BNB | UP | 0.58 | 0.68 | 0.66 |
| 12-18 01:07 | +20 | BNB | UP | 0.59 | open |  |
| 12-18 01:07 | +15 | BNB | UP | 0.59 | open |  |
| 12-18 01:07 | +10 | BNB | UP | 0.59 | 0.71 | 0.88 |
| 12-18 01:07 | +5 | BNB | UP | 0.59 | 0.68 | 0.57 |
| 12-18 01:06 | +10 stop | NEAR | DOWN | 0.66 | 0.83 | 1.45 |
| 12-18 01:06 | +10 stop | ZEC | DOWN | 0.65 | 0.81 | 1.33 |
