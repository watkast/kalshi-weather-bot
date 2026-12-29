# Range-Scalp Bot

*Updated Tue Dec 29 01:01 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 105172 | 91761 | 13411 (273) | 0 | $-28232.22 | -4.3% |
| **+10¢** | 77738 | 62021 | 15717 (336) | 0 | $-26961.57 | -5.5% |
| **+15¢** | 65020 | 48130 | 16890 (420) | 0 | $-24142.57 | -5.9% |
| **+20¢** | 57872 | 40104 | 17768 (521) | 0 | $-21714.00 | -6.0% |
| **+10¢ (15¢ stop)** | 126540 | 126171 | 369 (221) | 0 | $-44744.80 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-29 00:55 | +15 | DOGE | DOWN | 0.69 | 0.93 | 2.21 |
| 12-29 00:55 | +5 | DOGE | DOWN | 0.69 | 0.82 | 1.04 |
| 12-29 00:55 | +10 stop | DOGE | DOWN | 0.66 | 0.82 | 1.33 |
| 12-29 00:54 | +5 | ETH | DOWN | 0.71 | 0.95 | 2.26 |
| 12-29 00:54 | +10 stop | BNB | DOWN | 0.62 | 0.90 | 2.56 |
| 12-29 00:54 | +10 stop | HYPE | DOWN | 0.63 | 0.79 | 1.31 |
| 12-29 00:54 | +10 stop | XRP | DOWN | 0.70 | 0.55 | -1.83 |
| 12-29 00:54 | +5 | XRP | DOWN | 0.69 | 0.76 | 0.42 |
| 12-29 00:54 | +10 stop | ZEC | DOWN | 0.71 | 0.81 | 0.74 |
| 12-29 00:53 | +10 stop | BTC | UP | 0.62 | 0.47 | -1.85 |
| 12-29 00:53 | +10 stop | ETH | DOWN | 0.60 | 0.45 | -1.85 |
| 12-29 00:53 | +15 | ETH | DOWN | 0.60 | 0.95 | 3.34 |
| 12-29 00:53 | +10 | ETH | DOWN | 0.60 | 0.95 | 3.34 |
| 12-29 00:53 | +5 | ETH | DOWN | 0.60 | 0.66 | 0.27 |
| 12-29 00:53 | +10 stop | DOGE | DOWN | 0.50 | 0.65 | 1.16 |
| 12-29 00:53 | +5 | XRP | DOWN | 0.44 | 0.56 | 0.84 |
| 12-29 00:52 | +10 stop | XRP | DOWN | 0.62 | 0.47 | -1.85 |
| 12-29 00:52 | +10 stop | ZEC | DOWN | 0.68 | 0.49 | -2.24 |
| 12-29 00:52 | +5 | ZEC | DOWN | 0.69 | 0.81 | 0.94 |
| 12-29 00:52 | +5 | SOL | DOWN | 0.62 | 0.68 | 0.27 |
| 12-29 00:51 | +10 stop | HYPE | DOWN | 0.64 | 0.49 | -1.85 |
| 12-29 00:51 | +10 stop | ETH | UP | 0.53 | 0.66 | 0.96 |
| 12-29 00:51 | +10 stop | HYPE | DOWN | 0.58 | 0.68 | 0.66 |
| 12-29 00:51 | +10 stop | ZEC | DOWN | 0.57 | 0.69 | 0.87 |
| 12-29 00:50 | +10 stop | DOGE | UP | 0.53 | 0.33 | -2.34 |
| 12-29 00:50 | +10 stop | ETH | UP | 0.70 | 0.55 | -1.83 |
| 12-29 00:50 | +10 stop | NEAR | DOWN | 0.69 | 0.81 | 0.94 |
| 12-29 00:50 | +15 | NEAR | DOWN | 0.69 | 0.84 | 1.25 |
| 12-29 00:50 | +10 | NEAR | DOWN | 0.69 | 0.81 | 0.94 |
| 12-29 00:50 | +5 | NEAR | DOWN | 0.69 | 0.77 | 0.52 |
| 12-29 00:50 | +10 stop | BTC | UP | 0.63 | 0.47 | -1.95 |
| 12-29 00:49 | +10 stop | ZEC | DOWN | 0.50 | 0.62 | 0.85 |
| 12-29 00:49 | +10 stop | HYPE | DOWN | 0.61 | 0.42 | -2.25 |
| 12-29 00:49 | +5 | SOL | DOWN | 0.56 | 0.61 | 0.15 |
| 12-29 00:48 | +10 stop | BNB | UP | 0.51 | 0.36 | -1.85 |
| 12-29 00:48 | +10 stop | BTC | UP | 0.49 | 0.62 | 0.95 |
| 12-29 00:48 | +10 stop | ETH | UP | 0.50 | 0.60 | 0.65 |
| 12-29 00:48 | +10 stop | SOL | DOWN | 0.57 | 0.68 | 0.76 |
| 12-29 00:48 | +10 | SOL | DOWN | 0.57 | 0.68 | 0.76 |
| 12-29 00:48 | +5 | SOL | DOWN | 0.57 | 0.63 | 0.25 |
