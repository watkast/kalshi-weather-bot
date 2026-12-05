# Range-Scalp Bot

*Updated Sat Dec 05 23:26 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 79833 | 69609 | 10224 (183) | 0 | $-21843.93 | -4.3% |
| **+10¢** | 59370 | 47402 | 11968 (229) | 0 | $-20697.62 | -5.5% |
| **+15¢** | 49739 | 36862 | 12877 (290) | 0 | $-18612.01 | -6.0% |
| **+20¢** | 44285 | 30735 | 13550 (364) | 0 | $-16861.12 | -6.1% |
| **+10¢ (15¢ stop)** | 97054 | 96812 | 242 (145) | 0 | $-35942.77 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-05 23:17 | +10 stop | XRP | DOWN | 0.71 | 0.82 | 0.84 |
| 12-05 23:17 | +20 | XRP | DOWN | 0.71 | 0.93 | 2.00 |
| 12-05 23:17 | +15 | XRP | DOWN | 0.71 | 0.87 | 1.37 |
| 12-05 23:17 | +10 | XRP | DOWN | 0.71 | 0.82 | 0.84 |
| 12-05 23:17 | +5 | XRP | DOWN | 0.71 | 0.80 | 0.63 |
| 12-05 23:17 | +5 | BTC | DOWN | 0.64 | 0.69 | 0.18 |
| 12-05 23:16 | +5 | ZEC | DOWN | 0.71 | 0.80 | 0.63 |
| 12-05 23:16 | +10 stop | NEAR | DOWN | 0.66 | 0.79 | 1.02 |
| 12-05 23:16 | +20 | NEAR | DOWN | 0.66 | 0.88 | 1.96 |
| 12-05 23:16 | +15 | NEAR | DOWN | 0.66 | 0.82 | 1.33 |
| 12-05 23:16 | +10 | NEAR | DOWN | 0.66 | 0.79 | 1.02 |
| 12-05 23:16 | +5 | NEAR | DOWN | 0.66 | 0.73 | 0.40 |
| 12-05 23:16 | +10 stop | BTC | DOWN | 0.62 | 0.77 | 1.20 |
| 12-05 23:16 | +20 | BTC | DOWN | 0.62 | 0.82 | 1.72 |
| 12-05 23:16 | +15 | BTC | DOWN | 0.62 | 0.77 | 1.20 |
| 12-05 23:16 | +10 | BTC | DOWN | 0.62 | 0.77 | 1.20 |
| 12-05 23:16 | +5 | BTC | DOWN | 0.62 | 0.68 | 0.27 |
| 12-05 23:16 | +10 stop | ZEC | DOWN | 0.70 | 0.80 | 0.73 |
| 12-05 23:16 | +20 | ZEC | DOWN | 0.71 | 0.92 | 1.89 |
| 12-05 23:16 | +15 | ZEC | DOWN | 0.71 | 0.86 | 1.26 |
| 12-05 23:16 | +10 | ZEC | DOWN | 0.71 | 0.84 | 1.05 |
| 12-05 23:16 | +10 stop | SOL | DOWN | 0.66 | 0.76 | 0.75 |
| 12-05 23:16 | +20 | SOL | DOWN | 0.66 | 0.92 | 2.46 |
| 12-05 23:16 | +15 | SOL | DOWN | 0.66 | 0.83 | 1.44 |
| 12-05 23:16 | +10 | SOL | DOWN | 0.66 | 0.76 | 0.71 |
| 12-05 23:16 | +5 | SOL | DOWN | 0.66 | 0.74 | 0.50 |
| 12-05 23:16 | +10 stop | HYPE | DOWN | 0.62 | 0.76 | 1.10 |
| 12-05 23:16 | +20 | HYPE | DOWN | 0.61 | 0.81 | 1.72 |
| 12-05 23:16 | +15 | HYPE | DOWN | 0.61 | 0.76 | 1.20 |
| 12-05 23:16 | +10 | HYPE | DOWN | 0.61 | 0.76 | 1.20 |
| 12-05 23:16 | +5 | HYPE | DOWN | 0.61 | 0.68 | 0.37 |
| 12-05 23:09 | +10 stop | ZEC | UP | 0.67 | 0.77 | 0.71 |
| 12-05 23:09 | +10 stop | XRP | UP | 0.70 | 0.88 | 1.57 |
| 12-05 23:08 | +10 stop | ZEC | UP | 0.55 | 0.65 | 0.70 |
| 12-05 23:07 | +10 stop | SOL | UP | 0.58 | 0.72 | 1.07 |
| 12-05 23:07 | +10 stop | BNB | UP | 0.70 | 0.82 | 0.91 |
| 12-05 23:07 | +15 | BNB | UP | 0.69 | 0.85 | 1.36 |
| 12-05 23:07 | +10 | BNB | UP | 0.69 | 0.80 | 0.83 |
| 12-05 23:07 | +10 stop | HYPE | UP | 0.59 | 0.73 | 1.09 |
| 12-05 23:07 | +10 stop | XRP | UP | 0.57 | 0.71 | 1.07 |
