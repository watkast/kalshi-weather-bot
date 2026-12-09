# Range-Scalp Bot

*Updated Wed Dec 09 08:44 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 83182 | 72538 | 10644 (197) | 0 | $-22653.77 | -4.3% |
| **+10¢** | 61790 | 49323 | 12467 (245) | 0 | $-21540.52 | -5.5% |
| **+15¢** | 51743 | 38324 | 13419 (311) | 0 | $-19470.07 | -6.0% |
| **+20¢** | 46066 | 31949 | 14117 (386) | 0 | $-17635.11 | -6.1% |
| **+10¢ (15¢ stop)** | 101011 | 100744 | 267 (161) | 0 | $-37402.39 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-09 08:31 | +10 stop | NEAR | UP | 0.60 | 0.74 | 1.09 |
| 12-09 08:31 | +20 | NEAR | UP | 0.60 | 0.81 | 1.82 |
| 12-09 08:31 | +15 | NEAR | UP | 0.60 | 0.75 | 1.19 |
| 12-09 08:31 | +10 | NEAR | UP | 0.60 | 0.74 | 1.09 |
| 12-09 08:31 | +5 | NEAR | UP | 0.60 | 0.67 | 0.37 |
| 12-09 08:27 | +10 stop | BNB | UP | 0.48 | 0.60 | 0.85 |
| 12-09 08:26 | +10 stop | BNB | DOWN | 0.59 | 0.44 | -1.85 |
| 12-09 08:26 | +5 | BNB | DOWN | 0.59 | 0.75 | 1.29 |
| 12-09 08:25 | +10 stop | SOL | DOWN | 0.70 | 0.49 | -2.43 |
| 12-09 08:25 | +5 | SOL | DOWN | 0.50 | 0.61 | 0.75 |
| 12-09 08:25 | +10 stop | XRP | UP | 0.55 | 0.15 | -4.27 |
| 12-09 08:25 | +5 | XRP | UP | 0.55 | no | -5.67 |
| 12-09 08:25 | +5 | SOL | UP | 0.52 | 0.68 | 1.23 |
| 12-09 08:24 | +10 stop | BTC | DOWN | 0.66 | 0.90 | 2.20 |
| 12-09 08:24 | +20 | BTC | DOWN | 0.66 | 0.90 | 2.20 |
| 12-09 08:24 | +10 stop | XRP | UP | 0.59 | 0.69 | 0.68 |
| 12-09 08:24 | +5 | XRP | UP | 0.59 | 0.69 | 0.68 |
| 12-09 08:24 | +5 | SOL | UP | 0.47 | 0.68 | 1.76 |
| 12-09 08:23 | +5 | SOL | UP | 0.50 | 0.59 | 0.55 |
| 12-09 08:22 | +15 | BTC | DOWN | 0.66 | 0.90 | 2.20 |
| 12-09 08:22 | +10 stop | XRP | UP | 0.69 | 0.52 | -1.99 |
| 12-09 08:22 | +20 | XRP | UP | 0.69 | no | -7.01 |
| 12-09 08:22 | +10 | XRP | UP | 0.69 | no | -7.06 |
| 12-09 08:22 | +5 | XRP | UP | 0.66 | 0.76 | 0.71 |
| 12-09 08:22 | +15 | ZEC | DOWN | 0.71 | 0.91 | 1.73 |
| 12-09 08:22 | +10 | ZEC | DOWN | 0.71 | 0.91 | 1.73 |
| 12-09 08:22 | +10 stop | HYPE | UP | 0.69 | 0.79 | 0.73 |
| 12-09 08:22 | +10 | HYPE | UP | 0.69 | 0.79 | 0.73 |
| 12-09 08:22 | +5 | HYPE | UP | 0.69 | 0.74 | 0.21 |
| 12-09 08:22 | +5 | SOL | UP | 0.61 | 0.69 | 0.49 |
| 12-09 08:21 | +10 stop | ZEC | DOWN | 0.58 | 0.68 | 0.66 |
| 12-09 08:21 | +10 stop | DOGE | UP | 0.68 | 0.49 | -2.24 |
| 12-09 08:21 | +20 | DOGE | UP | 0.68 | no | -6.96 |
| 12-09 08:21 | +15 | DOGE | UP | 0.68 | no | -6.96 |
| 12-09 08:21 | +10 | DOGE | UP | 0.68 | no | -6.96 |
| 12-09 08:21 | +5 | DOGE | UP | 0.68 | no | -6.96 |
| 12-09 08:20 | +10 stop | BTC | DOWN | 0.58 | 0.71 | 0.97 |
| 12-09 08:20 | +10 stop | SOL | UP | 0.62 | 0.45 | -2.05 |
| 12-09 08:20 | +15 | SOL | UP | 0.61 | no | -6.27 |
| 12-09 08:20 | +10 | SOL | UP | 0.61 | no | -6.27 |
