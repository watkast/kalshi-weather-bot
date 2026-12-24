# Range-Scalp Bot

*Updated Thu Dec 24 22:29 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 99231 | 86563 | 12668 (253) | 0 | $-26737.01 | -4.3% |
| **+10¢** | 73433 | 58599 | 14834 (309) | 0 | $-25436.65 | -5.5% |
| **+15¢** | 61457 | 45513 | 15944 (393) | 0 | $-22748.32 | -5.9% |
| **+20¢** | 54650 | 37874 | 16776 (489) | 0 | $-20545.97 | -6.0% |
| **+10¢ (15¢ stop)** | 119608 | 119265 | 343 (203) | 0 | $-42919.12 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-24 22:19 | +10 stop | HYPE | UP | 0.66 | 0.49 | -2.04 |
| 12-24 22:19 | +10 | HYPE | UP | 0.65 | 0.80 | 1.22 |
| 12-24 22:19 | +5 | HYPE | UP | 0.67 | 0.80 | 1.02 |
| 12-24 22:16 | +10 stop | HYPE | UP | 0.71 | 0.84 | 1.05 |
| 12-24 22:16 | +20 | HYPE | UP | 0.71 | 0.92 | 1.90 |
| 12-24 22:16 | +15 | HYPE | UP | 0.71 | 0.87 | 1.37 |
| 12-24 22:16 | +10 | HYPE | UP | 0.71 | 0.84 | 1.05 |
| 12-24 22:16 | +5 | HYPE | UP | 0.71 | 0.84 | 1.05 |
| 12-24 22:16 | +10 stop | BTC | DOWN | 0.23 | 0.67 | 4.11 |
| 12-24 22:16 | +20 | BTC | DOWN | 0.23 | 0.67 | 4.11 |
| 12-24 22:16 | +15 | BTC | DOWN | 0.24 | 0.67 | 4.01 |
| 12-24 22:16 | +10 | BTC | DOWN | 0.24 | 0.67 | 4.01 |
| 12-24 22:16 | +5 | BTC | DOWN | 0.24 | 0.67 | 4.01 |
| 12-24 22:16 | +10 stop | DOGE | DOWN | 0.19 | 0.61 | 3.92 |
| 12-24 22:16 | +20 | DOGE | DOWN | 0.20 | 0.61 | 3.84 |
| 12-24 22:16 | +15 | DOGE | DOWN | 0.19 | 0.61 | 3.92 |
| 12-24 22:16 | +10 | DOGE | DOWN | 0.19 | 0.61 | 3.92 |
| 12-24 22:16 | +5 | DOGE | DOWN | 0.20 | 0.61 | 3.81 |
| 12-24 22:16 | +10 stop | ETH | DOWN | 0.25 | 0.62 | 3.39 |
| 12-24 22:16 | +20 | ETH | DOWN | 0.25 | 0.62 | 3.39 |
| 12-24 22:16 | +15 | ETH | DOWN | 0.25 | 0.62 | 3.39 |
| 12-24 22:16 | +10 | ETH | DOWN | 0.25 | 0.62 | 3.39 |
| 12-24 22:16 | +5 | ETH | DOWN | 0.23 | 0.62 | 3.60 |
| 12-24 22:08 | +10 stop | HYPE | DOWN | 0.65 | 0.47 | -2.14 |
| 12-24 22:08 | +5 | HYPE | DOWN | 0.64 | yes | -6.57 |
| 12-24 22:06 | +10 stop | SOL | UP | 0.71 | 0.84 | 1.05 |
| 12-24 22:05 | +10 stop | HYPE | DOWN | 0.64 | 0.49 | -1.85 |
| 12-24 22:05 | +15 | HYPE | DOWN | 0.64 | yes | -6.57 |
| 12-24 22:05 | +10 | HYPE | DOWN | 0.64 | yes | -6.57 |
| 12-24 22:05 | +5 | HYPE | DOWN | 0.64 | 0.69 | 0.18 |
| 12-24 22:05 | +10 stop | BNB | UP | 0.69 | 0.81 | 0.89 |
| 12-24 22:05 | +10 stop | BTC | UP | 0.61 | 0.75 | 1.09 |
| 12-24 22:05 | +10 stop | DOGE | UP | 0.61 | 0.72 | 0.78 |
| 12-24 22:05 | +10 stop | ETH | DOWN | 0.68 | 0.25 | -4.60 |
| 12-24 22:05 | +15 | ETH | DOWN | 0.68 | yes | -6.96 |
| 12-24 22:05 | +10 | ETH | DOWN | 0.68 | yes | -6.96 |
| 12-24 22:05 | +5 | ETH | DOWN | 0.68 | yes | -6.96 |
| 12-24 22:05 | +10 stop | SOL | DOWN | 0.63 | 0.30 | -3.62 |
| 12-24 22:05 | +10 | SOL | DOWN | 0.62 | yes | -6.37 |
| 12-24 22:05 | +5 | SOL | DOWN | 0.62 | yes | -6.37 |
