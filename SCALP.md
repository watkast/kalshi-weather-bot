# Range-Scalp Bot

*Updated Thu Dec 24 17:53 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 98891 | 86278 | 12613 (253) | 1 | $-26562.08 | -4.3% |
| **+10¢** | 73183 | 58408 | 14775 (309) | 1 | $-25278.50 | -5.5% |
| **+15¢** | 61259 | 45377 | 15882 (393) | 2 | $-22590.83 | -5.9% |
| **+20¢** | 54474 | 37763 | 16711 (488) | 2 | $-20395.26 | -6.0% |
| **+10¢ (15¢ stop)** | 119225 | 118882 | 343 (203) | 0 | $-42827.58 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-24 17:53 | +10 stop | HYPE | DOWN | 0.61 | 0.81 | 1.72 |
| 12-24 17:50 | +10 stop | HYPE | DOWN | 0.61 | 0.74 | 0.99 |
| 12-24 17:46 | +10 stop | BTC | DOWN | 0.62 | 0.73 | 0.79 |
| 12-24 17:46 | +20 | BTC | DOWN | 0.62 | 0.84 | 1.93 |
| 12-24 17:46 | +15 | BTC | DOWN | 0.62 | 0.80 | 1.51 |
| 12-24 17:46 | +10 | BTC | DOWN | 0.62 | 0.73 | 0.79 |
| 12-24 17:46 | +5 | BTC | DOWN | 0.62 | 0.73 | 0.79 |
| 12-24 17:45 | +10 stop | HYPE | DOWN | 0.71 | 0.54 | -2.03 |
| 12-24 17:45 | +20 | HYPE | DOWN | 0.71 | open |  |
| 12-24 17:45 | +15 | HYPE | DOWN | 0.71 | open |  |
| 12-24 17:45 | +10 | HYPE | DOWN | 0.71 | 0.81 | 0.74 |
| 12-24 17:45 | +5 | HYPE | DOWN | 0.71 | 0.81 | 0.74 |
| 12-24 17:45 | +10 stop | XRP | DOWN | 0.67 | 0.48 | -2.24 |
| 12-24 17:45 | +20 | XRP | DOWN | 0.67 | open |  |
| 12-24 17:45 | +15 | XRP | DOWN | 0.67 | open |  |
| 12-24 17:45 | +10 | XRP | DOWN | 0.67 | open |  |
| 12-24 17:45 | +5 | XRP | DOWN | 0.67 | open |  |
| 12-24 17:41 | +10 stop | XRP | UP | 0.59 | 0.71 | 0.84 |
| 12-24 17:41 | +10 | XRP | UP | 0.60 | 0.71 | 0.78 |
| 12-24 17:41 | +5 | XRP | UP | 0.61 | 0.68 | 0.37 |
| 12-24 17:41 | +10 stop | BNB | UP | 0.67 | 0.49 | -2.14 |
| 12-24 17:40 | +10 stop | HYPE | UP | 0.24 | 0.03 | -2.24 |
| 12-24 17:39 | +10 stop | XRP | DOWN | 0.56 | 0.68 | 0.86 |
| 12-24 17:39 | +10 | XRP | DOWN | 0.56 | 0.68 | 0.86 |
| 12-24 17:39 | +5 | XRP | DOWN | 0.56 | 0.68 | 0.86 |
| 12-24 17:38 | +10 stop | BNB | DOWN | 0.56 | 0.34 | -2.54 |
| 12-24 17:38 | +10 | BNB | DOWN | 0.56 | yes | -5.78 |
| 12-24 17:38 | +5 | BNB | DOWN | 0.56 | yes | -5.78 |
| 12-24 17:38 | +10 stop | BTC | UP | 0.63 | 0.73 | 0.69 |
| 12-24 17:38 | +15 | BTC | UP | 0.62 | 0.93 | 2.84 |
| 12-24 17:37 | +10 stop | NEAR | UP | 0.66 | 0.49 | -2.04 |
| 12-24 17:37 | +10 | NEAR | UP | 0.66 | 0.82 | 1.33 |
| 12-24 17:37 | +5 | NEAR | UP | 0.66 | 0.82 | 1.33 |
| 12-24 17:37 | +10 | BTC | UP | 0.71 | 0.93 | 1.96 |
| 12-24 17:37 | +10 stop | XRP | DOWN | 0.67 | 0.77 | 0.71 |
| 12-24 17:37 | +20 | XRP | DOWN | 0.67 | yes | -6.86 |
| 12-24 17:37 | +15 | XRP | DOWN | 0.67 | yes | -6.86 |
| 12-24 17:37 | +10 | XRP | DOWN | 0.67 | 0.77 | 0.71 |
| 12-24 17:37 | +5 | XRP | DOWN | 0.68 | 0.73 | 0.20 |
| 12-24 17:37 | +5 | BTC | UP | 0.69 | 0.93 | 2.16 |
