# Range-Scalp Bot

*Updated Sun Dec 06 07:43 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 80435 | 70150 | 10285 (183) | 0 | $-21878.79 | -4.3% |
| **+10¢** | 59807 | 47763 | 12044 (229) | 0 | $-20745.97 | -5.5% |
| **+15¢** | 50111 | 37149 | 12962 (290) | 0 | $-18685.89 | -5.9% |
| **+20¢** | 44606 | 30970 | 13636 (365) | 0 | $-16897.04 | -6.0% |
| **+10¢ (15¢ stop)** | 97733 | 97491 | 242 (145) | 0 | $-36111.35 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-06 07:32 | +10 stop | HYPE | UP | 0.69 | 0.80 | 0.83 |
| 12-06 07:32 | +10 | HYPE | UP | 0.70 | 0.80 | 0.73 |
| 12-06 07:32 | +5 | HYPE | UP | 0.69 | 0.77 | 0.52 |
| 12-06 07:30 | +10 stop | BTC | UP | 0.71 | 0.85 | 1.16 |
| 12-06 07:30 | +20 | BTC | UP | 0.71 | 0.93 | 1.95 |
| 12-06 07:30 | +15 | BTC | UP | 0.71 | 0.87 | 1.37 |
| 12-06 07:30 | +10 | BTC | UP | 0.71 | 0.85 | 1.16 |
| 12-06 07:30 | +5 | BTC | UP | 0.71 | 0.80 | 0.63 |
| 12-06 07:30 | +10 stop | HYPE | UP | 0.61 | 0.72 | 0.78 |
| 12-06 07:30 | +20 | HYPE | UP | 0.61 | 0.82 | 1.82 |
| 12-06 07:30 | +15 | HYPE | UP | 0.61 | 0.77 | 1.30 |
| 12-06 07:30 | +10 | HYPE | UP | 0.61 | 0.72 | 0.78 |
| 12-06 07:30 | +5 | HYPE | UP | 0.61 | 0.72 | 0.78 |
| 12-06 07:28 | +10 stop | SOL | DOWN | 0.70 | 0.24 | -4.88 |
| 12-06 07:28 | +15 | SOL | DOWN | 0.70 | yes | -7.15 |
| 12-06 07:27 | +10 stop | DOGE | DOWN | 0.52 | 0.62 | 0.65 |
| 12-06 07:26 | +10 stop | DOGE | UP | 0.66 | 0.36 | -3.33 |
| 12-06 07:25 | +10 stop | BNB | DOWN | 0.70 | 0.80 | 0.73 |
| 12-06 07:25 | +20 | BNB | DOWN | 0.69 | 0.90 | 1.88 |
| 12-06 07:25 | +15 | BNB | DOWN | 0.69 | 0.87 | 1.57 |
| 12-06 07:25 | +10 | BNB | DOWN | 0.69 | 0.80 | 0.83 |
| 12-06 07:25 | +5 | BNB | DOWN | 0.69 | 0.75 | 0.31 |
| 12-06 07:24 | +10 stop | DOGE | DOWN | 0.57 | 0.39 | -2.15 |
| 12-06 07:23 | +10 stop | SOL | DOWN | 0.58 | 0.41 | -2.05 |
| 12-06 07:22 | +5 | BTC | DOWN | 0.71 | 0.79 | 0.53 |
| 12-06 07:22 | +10 stop | NEAR | DOWN | 0.56 | 0.71 | 1.17 |
| 12-06 07:22 | +20 | NEAR | DOWN | 0.56 | 0.76 | 1.69 |
| 12-06 07:22 | +15 | NEAR | DOWN | 0.56 | 0.71 | 1.17 |
| 12-06 07:22 | +10 | NEAR | DOWN | 0.56 | 0.71 | 1.17 |
| 12-06 07:22 | +5 | NEAR | DOWN | 0.55 | 0.71 | 1.27 |
| 12-06 07:21 | +10 stop | ZEC | DOWN | 0.57 | 0.72 | 1.17 |
| 12-06 07:21 | +15 | ZEC | DOWN | 0.57 | 0.72 | 1.17 |
| 12-06 07:21 | +10 | ZEC | DOWN | 0.57 | 0.72 | 1.17 |
| 12-06 07:21 | +5 | ZEC | DOWN | 0.57 | 0.64 | 0.35 |
| 12-06 07:21 | +10 stop | DOGE | DOWN | 0.53 | 0.65 | 0.86 |
| 12-06 07:21 | +10 stop | XRP | UP | 0.56 | 0.74 | 1.48 |
| 12-06 07:20 | +5 | ETH | DOWN | 0.69 | 0.78 | 0.62 |
| 12-06 07:19 | +10 stop | BNB | DOWN | 0.56 | 0.68 | 0.86 |
| 12-06 07:19 | +10 | BNB | DOWN | 0.55 | 0.68 | 0.96 |
| 12-06 07:19 | +10 stop | BNB | DOWN | 0.49 | 0.62 | 0.95 |
