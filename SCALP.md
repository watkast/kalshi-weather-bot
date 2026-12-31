# Range-Scalp Bot

*Updated Thu Dec 31 05:34 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 107845 | 94092 | 13753 (283) | 4 | $-28931.23 | -4.3% |
| **+10¢** | 79727 | 63604 | 16123 (352) | 8 | $-27585.71 | -5.5% |
| **+15¢** | 66677 | 49346 | 17331 (443) | 8 | $-24718.47 | -5.9% |
| **+20¢** | 59333 | 41104 | 18229 (545) | 8 | $-22237.70 | -6.0% |
| **+10¢ (15¢ stop)** | 129656 | 129268 | 388 (233) | 5 | $-45803.96 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 05:33 | +10 stop | SOL | UP | 0.51 | open |  |
| 12-31 05:33 | +10 stop | XRP | UP | 0.55 | open |  |
| 12-31 05:33 | +5 | SOL | UP | 0.52 | 0.60 | 0.45 |
| 12-31 05:33 | +10 stop | DOGE | UP | 0.63 | open |  |
| 12-31 05:33 | +5 | SOL | DOWN | 0.45 | 0.54 | 0.54 |
| 12-31 05:33 | +10 stop | NEAR | DOWN | 0.67 | 0.79 | 0.92 |
| 12-31 05:33 | +10 | NEAR | DOWN | 0.68 | 0.79 | 0.82 |
| 12-31 05:32 | +10 stop | BTC | DOWN | 0.60 | open |  |
| 12-31 05:32 | +10 | BTC | DOWN | 0.62 | open |  |
| 12-31 05:32 | +5 | BTC | DOWN | 0.61 | 0.67 | 0.27 |
| 12-31 05:32 | +5 | NEAR | DOWN | 0.67 | 0.79 | 0.92 |
| 12-31 05:32 | +10 stop | DOGE | DOWN | 0.57 | 0.39 | -2.15 |
| 12-31 05:32 | +10 stop | SOL | DOWN | 0.61 | 0.44 | -2.05 |
| 12-31 05:32 | +10 stop | XRP | DOWN | 0.61 | 0.38 | -2.64 |
| 12-31 05:31 | +10 stop | BNB | DOWN | 0.66 | 0.49 | -2.03 |
| 12-31 05:31 | +20 | BNB | DOWN | 0.66 | open |  |
| 12-31 05:31 | +15 | BNB | DOWN | 0.66 | open |  |
| 12-31 05:31 | +10 | BNB | DOWN | 0.66 | open |  |
| 12-31 05:31 | +5 | BNB | DOWN | 0.65 | 0.74 | 0.60 |
| 12-31 05:31 | +10 stop | BTC | DOWN | 0.59 | 0.71 | 0.88 |
| 12-31 05:31 | +20 | BTC | DOWN | 0.59 | open |  |
| 12-31 05:31 | +15 | BTC | DOWN | 0.59 | open |  |
| 12-31 05:31 | +10 | BTC | DOWN | 0.59 | 0.71 | 0.88 |
| 12-31 05:31 | +5 | BTC | DOWN | 0.59 | 0.71 | 0.88 |
| 12-31 05:31 | +5 | SOL | DOWN | 0.54 | 0.60 | 0.25 |
| 12-31 05:31 | +10 stop | NEAR | DOWN | 0.55 | 0.68 | 0.96 |
| 12-31 05:31 | +20 | NEAR | DOWN | 0.55 | 0.79 | 2.10 |
| 12-31 05:31 | +15 | NEAR | DOWN | 0.55 | 0.79 | 2.10 |
| 12-31 05:31 | +10 | NEAR | DOWN | 0.55 | 0.68 | 0.96 |
| 12-31 05:31 | +5 | NEAR | DOWN | 0.55 | 0.60 | 0.15 |
| 12-31 05:30 | +10 stop | SOL | DOWN | 0.66 | 0.47 | -2.24 |
| 12-31 05:30 | +20 | SOL | DOWN | 0.66 | open |  |
| 12-31 05:30 | +15 | SOL | DOWN | 0.67 | open |  |
| 12-31 05:30 | +10 | SOL | DOWN | 0.66 | open |  |
| 12-31 05:30 | +5 | SOL | DOWN | 0.66 | 0.71 | 0.19 |
| 12-31 05:30 | +10 stop | XRP | DOWN | 0.70 | 0.52 | -2.13 |
| 12-31 05:30 | +20 | XRP | DOWN | 0.70 | open |  |
| 12-31 05:30 | +15 | XRP | DOWN | 0.70 | open |  |
| 12-31 05:30 | +10 | XRP | DOWN | 0.70 | open |  |
| 12-31 05:30 | +5 | XRP | DOWN | 0.69 | open |  |
