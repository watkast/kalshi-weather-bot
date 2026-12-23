# Range-Scalp Bot

*Updated Wed Dec 23 15:01 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 97477 | 85036 | 12441 (251) | 0 | $-26226.88 | -4.3% |
| **+10¢** | 72152 | 57590 | 14562 (307) | 0 | $-24889.61 | -5.5% |
| **+15¢** | 60404 | 44743 | 15661 (391) | 0 | $-22274.86 | -5.9% |
| **+20¢** | 53710 | 37237 | 16473 (483) | 0 | $-20084.02 | -6.0% |
| **+10¢ (15¢ stop)** | 117581 | 117239 | 342 (203) | 0 | $-42342.75 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 14:58 | +10 stop | SOL | UP | 0.22 | 0.56 | 3.09 |
| 12-23 14:57 | +10 stop | HYPE | DOWN | 0.45 | 0.58 | 0.94 |
| 12-23 14:57 | +10 | HYPE | DOWN | 0.45 | 0.58 | 0.94 |
| 12-23 14:57 | +5 | HYPE | DOWN | 0.45 | 0.58 | 0.94 |
| 12-23 14:56 | +10 stop | XRP | DOWN | 0.53 | 0.94 | 3.86 |
| 12-23 14:56 | +5 | XRP | DOWN | 0.53 | 0.58 | 0.14 |
| 12-23 14:56 | +10 stop | BTC | DOWN | 0.65 | 0.50 | -1.84 |
| 12-23 14:56 | +20 | BTC | DOWN | 0.64 | 0.92 | 2.56 |
| 12-23 14:56 | +15 | BTC | DOWN | 0.65 | 0.92 | 2.47 |
| 12-23 14:56 | +10 | BTC | DOWN | 0.65 | 0.92 | 2.47 |
| 12-23 14:56 | +5 | BTC | DOWN | 0.65 | 0.92 | 2.47 |
| 12-23 14:56 | +5 | SOL | DOWN | 0.57 | 0.86 | 2.63 |
| 12-23 14:55 | +10 stop | BNB | UP | 0.61 | 0.73 | 0.89 |
| 12-23 14:55 | +10 stop | ETH | UP | 0.59 | 0.69 | 0.68 |
| 12-23 14:55 | +5 | ETH | UP | 0.63 | 0.69 | 0.28 |
| 12-23 14:55 | +10 stop | SOL | DOWN | 0.56 | 0.32 | -2.74 |
| 12-23 14:55 | +20 | SOL | DOWN | 0.55 | 0.86 | 2.83 |
| 12-23 14:55 | +15 | SOL | DOWN | 0.54 | 0.86 | 2.93 |
| 12-23 14:55 | +10 | SOL | DOWN | 0.54 | 0.86 | 2.93 |
| 12-23 14:55 | +5 | SOL | DOWN | 0.54 | 0.63 | 0.55 |
| 12-23 14:55 | +10 stop | HYPE | DOWN | 0.58 | 0.70 | 0.87 |
| 12-23 14:55 | +10 | HYPE | DOWN | 0.61 | 0.71 | 0.68 |
| 12-23 14:55 | +5 | HYPE | DOWN | 0.61 | 0.67 | 0.27 |
| 12-23 14:54 | +10 stop | XRP | DOWN | 0.49 | 0.59 | 0.65 |
| 12-23 14:54 | +10 stop | BNB | DOWN | 0.66 | 0.36 | -3.33 |
| 12-23 14:54 | +10 | BNB | DOWN | 0.66 | yes | -6.76 |
| 12-23 14:54 | +5 | BNB | DOWN | 0.66 | yes | -6.76 |
| 12-23 14:53 | +5 | ETH | UP | 0.48 | 0.55 | 0.34 |
| 12-23 14:53 | +10 stop | XRP | DOWN | 0.60 | 0.72 | 0.88 |
| 12-23 14:53 | +10 stop | SOL | DOWN | 0.58 | 0.75 | 1.38 |
| 12-23 14:53 | +10 | SOL | DOWN | 0.57 | 0.75 | 1.50 |
| 12-23 14:53 | +5 | SOL | DOWN | 0.57 | 0.66 | 0.58 |
| 12-23 14:52 | +10 | BTC | DOWN | 0.64 | 0.79 | 1.21 |
| 12-23 14:52 | +5 | BTC | DOWN | 0.64 | 0.71 | 0.38 |
| 12-23 14:52 | +10 stop | BNB | UP | 0.55 | 0.33 | -2.54 |
| 12-23 14:52 | +10 stop | HYPE | DOWN | 0.52 | 0.76 | 2.12 |
| 12-23 14:51 | +10 stop | BTC | DOWN | 0.63 | 0.79 | 1.31 |
| 12-23 14:51 | +5 | BTC | DOWN | 0.63 | 0.72 | 0.58 |
| 12-23 14:51 | +10 stop | ETH | UP | 0.68 | 0.48 | -2.32 |
| 12-23 14:51 | +15 | ETH | UP | 0.66 | 0.86 | 1.75 |
