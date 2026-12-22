# Range-Scalp Bot

*Updated Tue Dec 22 20:01 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 96340 | 84032 | 12308 (251) | 0 | $-25939.08 | -4.3% |
| **+10¢** | 71329 | 56932 | 14397 (307) | 0 | $-24562.40 | -5.5% |
| **+15¢** | 59706 | 44217 | 15489 (391) | 0 | $-22050.91 | -5.9% |
| **+20¢** | 53081 | 36789 | 16292 (481) | 0 | $-19933.63 | -6.0% |
| **+10¢ (15¢ stop)** | 116290 | 115948 | 342 (203) | 0 | $-41995.15 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 19:52 | +5 | NEAR | DOWN | 0.62 | yes | -6.37 |
| 12-22 19:52 | +10 stop | SOL | DOWN | 0.67 | 0.25 | -4.50 |
| 12-22 19:52 | +10 | SOL | DOWN | 0.67 | yes | -6.86 |
| 12-22 19:52 | +5 | SOL | DOWN | 0.67 | yes | -6.86 |
| 12-22 19:51 | +10 stop | BNB | UP | 0.66 | 0.92 | 2.33 |
| 12-22 19:50 | +10 stop | ETH | DOWN | 0.63 | 0.45 | -2.15 |
| 12-22 19:49 | +5 | DOGE | UP | 0.62 | 0.72 | 0.68 |
| 12-22 19:49 | +10 stop | BNB | UP | 0.68 | 0.52 | -1.94 |
| 12-22 19:49 | +5 | BNB | UP | 0.69 | 0.92 | 2.04 |
| 12-22 19:49 | +10 stop | ETH | DOWN | 0.45 | 0.59 | 1.05 |
| 12-22 19:48 | +10 stop | NEAR | DOWN | 0.60 | 0.10 | -5.24 |
| 12-22 19:48 | +15 | NEAR | DOWN | 0.60 | yes | -6.17 |
| 12-22 19:48 | +10 | NEAR | DOWN | 0.60 | yes | -6.17 |
| 12-22 19:48 | +10 stop | DOGE | UP | 0.63 | 0.80 | 1.41 |
| 12-22 19:48 | +10 | DOGE | UP | 0.63 | 0.80 | 1.41 |
| 12-22 19:48 | +5 | DOGE | UP | 0.64 | 0.69 | 0.18 |
| 12-22 19:48 | +10 stop | XRP | UP | 0.63 | 0.87 | 2.15 |
| 12-22 19:48 | +10 | XRP | UP | 0.63 | 0.87 | 2.15 |
| 12-22 19:48 | +5 | XRP | UP | 0.62 | 0.68 | 0.27 |
| 12-22 19:48 | +10 stop | HYPE | UP | 0.68 | 0.78 | 0.71 |
| 12-22 19:47 | +5 | DOGE | UP | 0.61 | 0.69 | 0.48 |
| 12-22 19:47 | +10 stop | BNB | UP | 0.58 | 0.68 | 0.66 |
| 12-22 19:47 | +10 stop | ETH | DOWN | 0.48 | 0.59 | 0.75 |
| 12-22 19:47 | +10 stop | NEAR | DOWN | 0.49 | 0.67 | 1.46 |
| 12-22 19:47 | +10 | NEAR | DOWN | 0.49 | 0.67 | 1.46 |
| 12-22 19:46 | +10 stop | SOL | DOWN | 0.70 | 0.82 | 0.94 |
| 12-22 19:46 | +20 | SOL | DOWN | 0.70 | yes | -7.15 |
| 12-22 19:46 | +15 | SOL | DOWN | 0.70 | yes | -7.20 |
| 12-22 19:46 | +10 | SOL | DOWN | 0.70 | 0.82 | 0.94 |
| 12-22 19:46 | +5 | SOL | DOWN | 0.70 | 0.77 | 0.42 |
| 12-22 19:46 | +10 stop | ZEC | UP | 0.53 | 0.77 | 2.09 |
| 12-22 19:46 | +20 | ZEC | UP | 0.53 | 0.77 | 2.09 |
| 12-22 19:46 | +15 | ZEC | UP | 0.53 | 0.77 | 2.09 |
| 12-22 19:46 | +10 | ZEC | UP | 0.53 | 0.77 | 2.09 |
| 12-22 19:46 | +5 | ZEC | UP | 0.53 | 0.77 | 2.09 |
| 12-22 19:46 | +10 stop | HYPE | DOWN | 0.63 | 0.47 | -1.95 |
| 12-22 19:46 | +20 | HYPE | DOWN | 0.62 | yes | -6.37 |
| 12-22 19:46 | +15 | HYPE | DOWN | 0.63 | yes | -6.47 |
| 12-22 19:46 | +10 | HYPE | DOWN | 0.63 | yes | -6.47 |
| 12-22 19:46 | +5 | HYPE | DOWN | 0.63 | yes | -6.47 |
