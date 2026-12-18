# Range-Scalp Bot

*Updated Fri Dec 18 04:09 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 89327 | 77903 | 11424 (230) | 7 | $-24112.72 | -4.3% |
| **+10¢** | 66278 | 52919 | 13359 (286) | 9 | $-22685.18 | -5.4% |
| **+15¢** | 55487 | 41113 | 14374 (363) | 9 | $-20381.00 | -5.9% |
| **+20¢** | 49381 | 34271 | 15110 (445) | 9 | $-18289.50 | -5.9% |
| **+10¢ (15¢ stop)** | 108114 | 107809 | 305 (185) | 2 | $-39297.97 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-18 04:08 | +5 | NEAR | UP | 0.50 | 0.64 | 1.05 |
| 12-18 04:08 | +10 stop | ETH | UP | 0.57 | open |  |
| 12-18 04:07 | +20 | ZEC | DOWN | 0.63 | open |  |
| 12-18 04:07 | +10 stop | ETH | UP | 0.63 | 0.74 | 0.79 |
| 12-18 04:06 | +10 stop | SOL | UP | 0.67 | 0.78 | 0.81 |
| 12-18 04:06 | +10 stop | XRP | DOWN | 0.57 | 0.41 | -1.95 |
| 12-18 04:05 | +10 stop | ZEC | DOWN | 0.71 | 0.54 | -2.03 |
| 12-18 04:05 | +15 | ZEC | DOWN | 0.71 | open |  |
| 12-18 04:05 | +10 | ZEC | DOWN | 0.71 | open |  |
| 12-18 04:05 | +5 | ZEC | DOWN | 0.71 | open |  |
| 12-18 04:05 | +10 stop | ETH | UP | 0.52 | 0.65 | 0.96 |
| 12-18 04:05 | +10 stop | HYPE | UP | 0.66 | 0.44 | -2.54 |
| 12-18 04:05 | +20 | HYPE | UP | 0.66 | open |  |
| 12-18 04:05 | +15 | HYPE | UP | 0.66 | open |  |
| 12-18 04:05 | +10 | HYPE | UP | 0.66 | open |  |
| 12-18 04:05 | +5 | HYPE | UP | 0.66 | 0.72 | 0.29 |
| 12-18 04:05 | +10 stop | XRP | UP | 0.63 | 0.43 | -2.35 |
| 12-18 04:04 | +5 | ZEC | DOWN | 0.63 | 0.68 | 0.17 |
| 12-18 04:03 | +10 stop | BTC | UP | 0.61 | 0.72 | 0.78 |
| 12-18 04:03 | +10 stop | BNB | UP | 0.56 | 0.71 | 1.17 |
| 12-18 04:03 | +10 stop | DOGE | UP | 0.58 | 0.69 | 0.77 |
| 12-18 04:03 | +10 stop | XRP | UP | 0.62 | 0.46 | -1.95 |
| 12-18 04:03 | +20 | XRP | UP | 0.62 | open |  |
| 12-18 04:03 | +15 | XRP | UP | 0.62 | open |  |
| 12-18 04:03 | +10 | XRP | UP | 0.62 | open |  |
| 12-18 04:03 | +5 | XRP | UP | 0.62 | open |  |
| 12-18 04:02 | +10 stop | NEAR | UP | 0.64 | open |  |
| 12-18 04:02 | +20 | NEAR | UP | 0.64 | open |  |
| 12-18 04:02 | +15 | NEAR | UP | 0.64 | open |  |
| 12-18 04:02 | +10 | NEAR | UP | 0.64 | open |  |
| 12-18 04:02 | +5 | NEAR | UP | 0.64 | 0.72 | 0.49 |
| 12-18 04:02 | +10 stop | ZEC | DOWN | 0.58 | 0.68 | 0.67 |
| 12-18 04:02 | +10 | ZEC | DOWN | 0.58 | 0.68 | 0.67 |
| 12-18 04:02 | +5 | ZEC | DOWN | 0.57 | 0.63 | 0.25 |
| 12-18 04:02 | +10 stop | ZEC | DOWN | 0.53 | 0.63 | 0.65 |
| 12-18 04:02 | +20 | ZEC | DOWN | 0.53 | 0.73 | 1.68 |
| 12-18 04:02 | +15 | ZEC | DOWN | 0.53 | 0.68 | 1.16 |
| 12-18 04:02 | +10 | ZEC | DOWN | 0.53 | 0.63 | 0.65 |
| 12-18 04:02 | +5 | ZEC | DOWN | 0.53 | 0.63 | 0.65 |
| 12-18 04:02 | +10 stop | DOGE | DOWN | 0.57 | 0.41 | -1.95 |
