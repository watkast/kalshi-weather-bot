# Range-Scalp Bot

*Updated Wed Dec 23 13:59 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 97402 | 84970 | 12432 (251) | 5 | $-26205.88 | -4.3% |
| **+10¢** | 72095 | 57547 | 14548 (307) | 7 | $-24852.19 | -5.5% |
| **+15¢** | 60355 | 44707 | 15648 (391) | 6 | $-22253.70 | -5.9% |
| **+20¢** | 53665 | 37205 | 16460 (483) | 6 | $-20074.79 | -6.0% |
| **+10¢ (15¢ stop)** | 117503 | 117161 | 342 (203) | 0 | $-42339.82 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 13:57 | +10 stop | SOL | UP | 0.64 | 0.78 | 1.10 |
| 12-23 13:57 | +10 stop | BTC | DOWN | 0.61 | 0.73 | 0.89 |
| 12-23 13:57 | +20 | BTC | DOWN | 0.61 | 0.88 | 2.45 |
| 12-23 13:57 | +15 | BTC | DOWN | 0.61 | 0.79 | 1.51 |
| 12-23 13:57 | +5 | BTC | DOWN | 0.60 | 0.65 | 0.17 |
| 12-23 13:56 | +10 stop | ETH | UP | 0.68 | 0.88 | 1.76 |
| 12-23 13:55 | +10 stop | SOL | DOWN | 0.67 | 0.50 | -2.04 |
| 12-23 13:55 | +15 | SOL | DOWN | 0.67 | open |  |
| 12-23 13:55 | +10 | SOL | DOWN | 0.67 | open |  |
| 12-23 13:55 | +5 | SOL | DOWN | 0.67 | open |  |
| 12-23 13:55 | +10 stop | ETH | UP | 0.45 | 0.62 | 1.35 |
| 12-23 13:55 | +10 stop | BNB | DOWN | 0.56 | 0.21 | -3.80 |
| 12-23 13:54 | +10 stop | SOL | DOWN | 0.63 | 0.73 | 0.69 |
| 12-23 13:53 | +10 stop | BTC | DOWN | 0.65 | 0.78 | 1.01 |
| 12-23 13:53 | +5 | BTC | DOWN | 0.65 | 0.78 | 1.01 |
| 12-23 13:53 | +10 stop | BNB | UP | 0.64 | 0.41 | -2.64 |
| 12-23 13:53 | +10 stop | ETH | UP | 0.69 | 0.51 | -2.13 |
| 12-23 13:53 | +5 | ETH | UP | 0.67 | 0.77 | 0.71 |
| 12-23 13:52 | +10 stop | DOGE | UP | 0.58 | 0.68 | 0.66 |
| 12-23 13:52 | +10 stop | SOL | UP | 0.50 | 0.63 | 0.95 |
| 12-23 13:52 | +10 stop | HYPE | UP | 0.53 | 0.63 | 0.65 |
| 12-23 13:52 | +10 stop | NEAR | DOWN | 0.68 | 0.82 | 1.13 |
| 12-23 13:52 | +10 stop | BTC | UP | 0.61 | 0.46 | -1.85 |
| 12-23 13:52 | +10 | BTC | UP | 0.62 | open |  |
| 12-23 13:52 | +5 | BTC | UP | 0.62 | 0.69 | 0.38 |
| 12-23 13:51 | +10 stop | BTC | DOWN | 0.41 | 0.54 | 0.95 |
| 12-23 13:51 | +10 | BTC | DOWN | 0.41 | 0.54 | 0.95 |
| 12-23 13:51 | +5 | BTC | DOWN | 0.43 | 0.54 | 0.74 |
| 12-23 13:51 | +10 stop | SOL | DOWN | 0.55 | 0.37 | -2.15 |
| 12-23 13:51 | +10 | SOL | DOWN | 0.55 | 0.68 | 0.96 |
| 12-23 13:51 | +5 | DOGE | DOWN | 0.65 | open |  |
| 12-23 13:50 | +10 stop | BNB | DOWN | 0.65 | 0.49 | -1.94 |
| 12-23 13:50 | +10 | BNB | DOWN | 0.65 | open |  |
| 12-23 13:50 | +5 | BNB | DOWN | 0.65 | open |  |
| 12-23 13:50 | +5 | BTC | DOWN | 0.57 | 0.63 | 0.25 |
| 12-23 13:50 | +5 | ETH | UP | 0.58 | 0.64 | 0.25 |
| 12-23 13:49 | +10 stop | NEAR | DOWN | 0.66 | 0.81 | 1.20 |
| 12-23 13:49 | +5 | DOGE | DOWN | 0.50 | 0.63 | 0.95 |
| 12-23 13:49 | +10 stop | BTC | DOWN | 0.58 | 0.71 | 0.97 |
| 12-23 13:49 | +15 | BTC | DOWN | 0.58 | 0.78 | 1.69 |
