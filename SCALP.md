# Range-Scalp Bot

*Updated Mon Dec 28 22:27 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 105019 | 91636 | 13383 (273) | 1 | $-28126.45 | -4.3% |
| **+10¢** | 77630 | 61948 | 15682 (334) | 1 | $-26836.96 | -5.5% |
| **+15¢** | 64924 | 48072 | 16852 (418) | 2 | $-24010.06 | -5.9% |
| **+20¢** | 57788 | 40058 | 17730 (519) | 2 | $-21584.92 | -6.0% |
| **+10¢ (15¢ stop)** | 126357 | 125988 | 369 (221) | 0 | $-44671.43 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-28 22:27 | +10 stop | SOL | UP | 0.70 | 0.54 | -1.93 |
| 12-28 22:27 | +20 | SOL | UP | 0.70 | open |  |
| 12-28 22:27 | +15 | SOL | UP | 0.70 | open |  |
| 12-28 22:27 | +10 | SOL | UP | 0.70 | open |  |
| 12-28 22:27 | +5 | SOL | UP | 0.70 | open |  |
| 12-28 22:25 | +10 stop | SOL | DOWN | 0.48 | 0.58 | 0.64 |
| 12-28 22:24 | +10 stop | ZEC | DOWN | 0.67 | 0.90 | 2.09 |
| 12-28 22:24 | +10 stop | NEAR | DOWN | 0.64 | 0.77 | 1.00 |
| 12-28 22:24 | +20 | NEAR | DOWN | 0.64 | 0.88 | 2.15 |
| 12-28 22:24 | +15 | NEAR | DOWN | 0.64 | 0.80 | 1.31 |
| 12-28 22:24 | +10 | NEAR | DOWN | 0.64 | 0.77 | 1.00 |
| 12-28 22:24 | +5 | NEAR | DOWN | 0.64 | 0.70 | 0.28 |
| 12-28 22:24 | +10 stop | SOL | UP | 0.59 | 0.42 | -2.05 |
| 12-28 22:24 | +10 stop | DOGE | DOWN | 0.65 | 0.79 | 1.12 |
| 12-28 22:24 | +20 | DOGE | DOWN | 0.65 | open |  |
| 12-28 22:24 | +15 | DOGE | DOWN | 0.65 | open |  |
| 12-28 22:24 | +10 | DOGE | DOWN | 0.65 | 0.79 | 1.12 |
| 12-28 22:24 | +5 | DOGE | DOWN | 0.65 | 0.79 | 1.12 |
| 12-28 22:24 | +10 stop | XRP | UP | 0.67 | 0.52 | -1.84 |
| 12-28 22:23 | +10 | ZEC | DOWN | 0.57 | 0.69 | 0.87 |
| 12-28 22:23 | +5 | ZEC | DOWN | 0.59 | 0.69 | 0.68 |
| 12-28 22:21 | +5 | XRP | DOWN | 0.66 | 0.82 | 1.33 |
| 12-28 22:21 | +10 | SOL | DOWN | 0.71 | 0.89 | 1.58 |
| 12-28 22:21 | +5 | SOL | DOWN | 0.71 | 0.78 | 0.42 |
| 12-28 22:21 | +10 stop | XRP | DOWN | 0.69 | 0.46 | -2.63 |
| 12-28 22:20 | +10 stop | SOL | DOWN | 0.66 | 0.42 | -2.74 |
| 12-28 22:20 | +10 stop | ZEC | DOWN | 0.71 | 0.55 | -1.93 |
| 12-28 22:20 | +10 stop | BNB | DOWN | 0.70 | 0.82 | 0.94 |
| 12-28 22:20 | +10 stop | ETH | DOWN | 0.69 | 0.80 | 0.83 |
| 12-28 22:19 | +10 stop | HYPE | DOWN | 0.71 | 0.81 | 0.74 |
| 12-28 22:19 | +10 stop | ZEC | UP | 0.60 | 0.41 | -2.24 |
| 12-28 22:19 | +10 stop | DOGE | UP | 0.61 | 0.36 | -2.84 |
| 12-28 22:19 | +10 stop | SOL | UP | 0.66 | 0.43 | -2.64 |
| 12-28 22:19 | +5 | BTC | DOWN | 0.60 | 0.70 | 0.68 |
| 12-28 22:18 | +10 stop | BTC | DOWN | 0.59 | 0.70 | 0.78 |
| 12-28 22:18 | +20 | BTC | DOWN | 0.59 | 0.84 | 2.23 |
| 12-28 22:18 | +15 | BTC | DOWN | 0.59 | 0.84 | 2.23 |
| 12-28 22:18 | +10 | BTC | DOWN | 0.60 | 0.70 | 0.68 |
| 12-28 22:18 | +5 | BTC | DOWN | 0.59 | 0.64 | 0.16 |
| 12-28 22:18 | +5 | ETH | DOWN | 0.52 | 0.64 | 0.85 |
