# Range-Scalp Bot

*Updated Thu Dec 24 05:05 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 98384 | 85845 | 12539 (252) | 4 | $-26360.29 | -4.3% |
| **+10¢** | 72806 | 58120 | 14686 (308) | 6 | $-25045.58 | -5.5% |
| **+15¢** | 60957 | 45165 | 15792 (392) | 9 | $-22384.94 | -5.9% |
| **+20¢** | 54200 | 37589 | 16611 (486) | 9 | $-20162.82 | -5.9% |
| **+10¢ (15¢ stop)** | 118642 | 118299 | 343 (203) | 2 | $-42638.13 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-24 05:04 | +5 | NEAR | DOWN | 0.67 | 0.73 | 0.30 |
| 12-24 05:04 | +10 stop | XRP | UP | 0.54 | 0.38 | -1.95 |
| 12-24 05:04 | +10 stop | BNB | DOWN | 0.60 | 0.76 | 1.30 |
| 12-24 05:04 | +10 stop | DOGE | UP | 0.64 | 0.45 | -2.25 |
| 12-24 05:04 | +10 stop | NEAR | DOWN | 0.70 | open |  |
| 12-24 05:04 | +10 stop | ZEC | DOWN | 0.70 | open |  |
| 12-24 05:03 | +10 stop | HYPE | DOWN | 0.63 | 0.76 | 1.00 |
| 12-24 05:03 | +20 | HYPE | DOWN | 0.63 | open |  |
| 12-24 05:03 | +15 | HYPE | DOWN | 0.63 | open |  |
| 12-24 05:03 | +10 | HYPE | DOWN | 0.63 | 0.76 | 1.00 |
| 12-24 05:03 | +5 | HYPE | DOWN | 0.63 | 0.72 | 0.58 |
| 12-24 05:03 | +10 stop | ETH | UP | 0.68 | 0.53 | -1.84 |
| 12-24 05:03 | +10 stop | NEAR | UP | 0.60 | 0.37 | -2.64 |
| 12-24 05:02 | +10 stop | BTC | UP | 0.66 | 0.50 | -1.94 |
| 12-24 05:02 | +5 | XRP | UP | 0.70 | open |  |
| 12-24 05:01 | +10 stop | ZEC | DOWN | 0.66 | 0.48 | -2.14 |
| 12-24 05:01 | +20 | ZEC | DOWN | 0.66 | open |  |
| 12-24 05:01 | +15 | ZEC | DOWN | 0.66 | open |  |
| 12-24 05:01 | +10 | ZEC | DOWN | 0.66 | open |  |
| 12-24 05:01 | +5 | ZEC | DOWN | 0.66 | 0.71 | 0.19 |
| 12-24 05:01 | +10 stop | XRP | DOWN | 0.54 | 0.29 | -2.83 |
| 12-24 05:01 | +20 | XRP | DOWN | 0.54 | open |  |
| 12-24 05:01 | +15 | XRP | DOWN | 0.54 | open |  |
| 12-24 05:01 | +10 | XRP | DOWN | 0.55 | open |  |
| 12-24 05:01 | +5 | XRP | DOWN | 0.55 | 0.61 | 0.25 |
| 12-24 05:01 | +10 stop | BNB | DOWN | 0.64 | 0.42 | -2.55 |
| 12-24 05:01 | +20 | BNB | DOWN | 0.64 | open |  |
| 12-24 05:01 | +15 | BNB | DOWN | 0.64 | open |  |
| 12-24 05:01 | +10 | BNB | DOWN | 0.64 | 0.76 | 0.90 |
| 12-24 05:01 | +5 | BNB | DOWN | 0.64 | 0.69 | 0.18 |
| 12-24 05:01 | +10 stop | DOGE | DOWN | 0.59 | 0.44 | -1.85 |
| 12-24 05:01 | +20 | DOGE | DOWN | 0.59 | open |  |
| 12-24 05:01 | +15 | DOGE | DOWN | 0.59 | open |  |
| 12-24 05:01 | +10 | DOGE | DOWN | 0.59 | open |  |
| 12-24 05:01 | +5 | DOGE | DOWN | 0.60 | open |  |
| 12-24 05:01 | +10 stop | BTC | DOWN | 0.59 | 0.43 | -1.95 |
| 12-24 05:01 | +20 | BTC | DOWN | 0.59 | open |  |
| 12-24 05:01 | +15 | BTC | DOWN | 0.59 | open |  |
| 12-24 05:01 | +10 | BTC | DOWN | 0.59 | open |  |
| 12-24 05:01 | +5 | BTC | DOWN | 0.59 | open |  |
