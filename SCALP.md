# Range-Scalp Bot

*Updated Thu Dec 24 19:15 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 98974 | 86351 | 12623 (253) | 0 | $-26582.86 | -4.3% |
| **+10¢** | 73247 | 58459 | 14788 (309) | 0 | $-25307.17 | -5.5% |
| **+15¢** | 61314 | 45420 | 15894 (393) | 0 | $-22594.67 | -5.9% |
| **+20¢** | 54526 | 37802 | 16724 (488) | 0 | $-20394.43 | -6.0% |
| **+10¢ (15¢ stop)** | 119320 | 118977 | 343 (203) | 0 | $-42822.16 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-24 19:09 | +10 stop | HYPE | DOWN | 0.65 | 0.76 | 0.81 |
| 12-24 19:06 | +10 stop | HYPE | UP | 0.58 | 0.35 | -2.63 |
| 12-24 19:04 | +10 stop | SOL | DOWN | 0.59 | 0.73 | 1.09 |
| 12-24 19:04 | +20 | SOL | DOWN | 0.59 | 0.82 | 2.02 |
| 12-24 19:04 | +15 | SOL | DOWN | 0.58 | 0.73 | 1.18 |
| 12-24 19:04 | +10 | SOL | DOWN | 0.57 | 0.73 | 1.28 |
| 12-24 19:04 | +5 | SOL | DOWN | 0.57 | 0.73 | 1.28 |
| 12-24 19:03 | +10 stop | BTC | DOWN | 0.65 | 0.77 | 0.91 |
| 12-24 19:03 | +10 | BTC | DOWN | 0.65 | 0.77 | 0.91 |
| 12-24 19:03 | +10 stop | DOGE | DOWN | 0.60 | 0.70 | 0.68 |
| 12-24 19:03 | +10 | DOGE | DOWN | 0.60 | 0.70 | 0.68 |
| 12-24 19:03 | +5 | BTC | DOWN | 0.68 | 0.77 | 0.61 |
| 12-24 19:03 | +5 | DOGE | DOWN | 0.63 | 0.70 | 0.38 |
| 12-24 19:02 | +10 stop | BNB | DOWN | 0.62 | 0.75 | 0.99 |
| 12-24 19:02 | +20 | BNB | DOWN | 0.61 | 0.82 | 1.82 |
| 12-24 19:02 | +15 | BNB | DOWN | 0.61 | 0.79 | 1.51 |
| 12-24 19:02 | +10 | BNB | DOWN | 0.61 | 0.75 | 1.09 |
| 12-24 19:02 | +5 | BNB | DOWN | 0.61 | 0.68 | 0.37 |
| 12-24 19:02 | +10 stop | BTC | DOWN | 0.58 | 0.69 | 0.77 |
| 12-24 19:02 | +20 | BTC | DOWN | 0.58 | 0.83 | 2.22 |
| 12-24 19:02 | +15 | BTC | DOWN | 0.58 | 0.77 | 1.59 |
| 12-24 19:02 | +10 | BTC | DOWN | 0.58 | 0.69 | 0.77 |
| 12-24 19:02 | +5 | BTC | DOWN | 0.58 | 0.65 | 0.36 |
| 12-24 19:02 | +10 stop | HYPE | UP | 0.66 | 0.51 | -1.84 |
| 12-24 19:02 | +20 | HYPE | UP | 0.66 | no | -6.76 |
| 12-24 19:02 | +15 | HYPE | UP | 0.66 | no | -6.76 |
| 12-24 19:02 | +10 | HYPE | UP | 0.66 | no | -6.76 |
| 12-24 19:02 | +5 | HYPE | UP | 0.66 | no | -6.76 |
| 12-24 19:02 | +10 stop | XRP | DOWN | 0.61 | 0.75 | 1.09 |
| 12-24 19:02 | +20 | XRP | DOWN | 0.61 | 0.81 | 1.72 |
| 12-24 19:02 | +15 | XRP | DOWN | 0.62 | 0.78 | 1.30 |
| 12-24 19:02 | +10 | XRP | DOWN | 0.62 | 0.75 | 0.99 |
| 12-24 19:02 | +5 | XRP | DOWN | 0.63 | 0.75 | 0.89 |
| 12-24 19:02 | +10 stop | ZEC | DOWN | 0.66 | 0.79 | 1.02 |
| 12-24 19:02 | +20 | ZEC | DOWN | 0.66 | 0.89 | 2.07 |
| 12-24 19:02 | +15 | ZEC | DOWN | 0.66 | 0.83 | 1.44 |
| 12-24 19:02 | +10 | ZEC | DOWN | 0.66 | 0.79 | 1.02 |
| 12-24 19:02 | +5 | ZEC | DOWN | 0.66 | 0.73 | 0.40 |
| 12-24 19:01 | +10 stop | DOGE | DOWN | 0.54 | 0.67 | 0.96 |
| 12-24 19:01 | +20 | DOGE | DOWN | 0.54 | 0.78 | 2.09 |
