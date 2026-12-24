# Range-Scalp Bot

*Updated Thu Dec 24 23:00 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 99273 | 86603 | 12670 (253) | 2 | $-26720.86 | -4.3% |
| **+10¢** | 73458 | 58622 | 14836 (309) | 1 | $-25421.10 | -5.5% |
| **+15¢** | 61479 | 45533 | 15946 (393) | 1 | $-22724.98 | -5.9% |
| **+20¢** | 54670 | 37892 | 16778 (489) | 1 | $-20518.58 | -6.0% |
| **+10¢ (15¢ stop)** | 119646 | 119303 | 343 (203) | 0 | $-42913.80 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-24 22:59 | +10 stop | HYPE | UP | 0.19 | 0.57 | 3.51 |
| 12-24 22:59 | +5 | HYPE | UP | 0.19 | 0.57 | 3.51 |
| 12-24 22:50 | +10 stop | HYPE | DOWN | 0.50 | 0.35 | -1.84 |
| 12-24 22:50 | +20 | HYPE | DOWN | 0.50 | 0.78 | 2.49 |
| 12-24 22:50 | +15 | HYPE | DOWN | 0.50 | 0.78 | 2.49 |
| 12-24 22:50 | +10 | HYPE | DOWN | 0.50 | 0.78 | 2.49 |
| 12-24 22:50 | +5 | HYPE | DOWN | 0.50 | 0.59 | 0.55 |
| 12-24 22:50 | +5 | SOL | DOWN | 0.48 | 0.58 | 0.64 |
| 12-24 22:49 | +10 stop | NEAR | UP | 0.52 | 0.64 | 0.85 |
| 12-24 22:49 | +10 | NEAR | UP | 0.52 | 0.64 | 0.85 |
| 12-24 22:49 | +5 | XRP | UP | 0.57 | 0.65 | 0.46 |
| 12-24 22:49 | +5 | DOGE | UP | 0.63 | 0.71 | 0.48 |
| 12-24 22:48 | +5 | NEAR | UP | 0.58 | 0.64 | 0.25 |
| 12-24 22:48 | +5 | BTC | DOWN | 0.66 | open |  |
| 12-24 22:48 | +10 stop | ETH | DOWN | 0.55 | 0.66 | 0.76 |
| 12-24 22:48 | +10 stop | HYPE | DOWN | 0.58 | 0.76 | 1.49 |
| 12-24 22:48 | +10 | HYPE | DOWN | 0.58 | 0.76 | 1.49 |
| 12-24 22:48 | +10 stop | SOL | DOWN | 0.63 | 0.43 | -2.35 |
| 12-24 22:48 | +5 | ETH | DOWN | 0.55 | 0.66 | 0.76 |
| 12-24 22:47 | +5 | HYPE | DOWN | 0.61 | 0.76 | 1.20 |
| 12-24 22:47 | +5 | SOL | DOWN | 0.62 | 0.68 | 0.27 |
| 12-24 22:47 | +10 stop | NEAR | UP | 0.51 | 0.61 | 0.65 |
| 12-24 22:47 | +10 | NEAR | UP | 0.51 | 0.61 | 0.65 |
| 12-24 22:47 | +5 | NEAR | UP | 0.51 | 0.59 | 0.45 |
| 12-24 22:47 | +5 | DOGE | UP | 0.48 | 0.63 | 1.15 |
| 12-24 22:47 | +10 stop | ZEC | UP | 0.52 | 0.63 | 0.75 |
| 12-24 22:47 | +5 | ETH | UP | 0.48 | 0.54 | 0.24 |
| 12-24 22:47 | +5 | XRP | UP | 0.50 | 0.56 | 0.24 |
| 12-24 22:47 | +10 stop | BNB | UP | 0.60 | 0.44 | -1.95 |
| 12-24 22:47 | +20 | BNB | UP | 0.59 | 0.84 | 2.23 |
| 12-24 22:47 | +15 | BNB | UP | 0.59 | 0.84 | 2.23 |
| 12-24 22:47 | +10 | BNB | UP | 0.59 | 0.69 | 0.68 |
| 12-24 22:47 | +5 | BNB | UP | 0.58 | 0.63 | 0.15 |
| 12-24 22:46 | +5 | BTC | DOWN | 0.60 | 0.68 | 0.47 |
| 12-24 22:46 | +10 stop | HYPE | DOWN | 0.52 | 0.63 | 0.75 |
| 12-24 22:46 | +20 | HYPE | DOWN | 0.52 | 0.76 | 2.09 |
| 12-24 22:46 | +15 | HYPE | DOWN | 0.52 | 0.76 | 2.09 |
| 12-24 22:46 | +10 | HYPE | DOWN | 0.52 | 0.63 | 0.75 |
| 12-24 22:46 | +5 | HYPE | DOWN | 0.53 | 0.59 | 0.25 |
| 12-24 22:46 | +10 stop | ZEC | DOWN | 0.54 | 0.37 | -2.05 |
