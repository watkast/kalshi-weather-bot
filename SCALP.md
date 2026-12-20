# Range-Scalp Bot

*Updated Sun Dec 20 01:01 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 92418 | 80612 | 11806 (241) | 0 | $-24842.47 | -4.3% |
| **+10¢** | 68518 | 54707 | 13811 (298) | 0 | $-23435.47 | -5.4% |
| **+15¢** | 57358 | 42497 | 14861 (381) | 0 | $-21009.31 | -5.8% |
| **+20¢** | 51024 | 35399 | 15625 (465) | 0 | $-18907.39 | -5.9% |
| **+10¢ (15¢ stop)** | 111740 | 111417 | 323 (194) | 0 | $-40534.86 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 00:55 | +10 stop | HYPE | UP | 0.58 | 0.68 | 0.66 |
| 12-20 00:55 | +10 | HYPE | UP | 0.65 | 0.83 | 1.54 |
| 12-20 00:55 | +5 | HYPE | UP | 0.65 | 0.70 | 0.19 |
| 12-20 00:52 | +10 stop | BTC | DOWN | 0.62 | 0.72 | 0.68 |
| 12-20 00:52 | +10 stop | XRP | DOWN | 0.65 | 0.75 | 0.70 |
| 12-20 00:52 | +10 | XRP | DOWN | 0.65 | 0.75 | 0.70 |
| 12-20 00:52 | +5 | HYPE | UP | 0.53 | 0.63 | 0.65 |
| 12-20 00:51 | +10 stop | SOL | DOWN | 0.70 | 0.80 | 0.73 |
| 12-20 00:51 | +15 | SOL | DOWN | 0.70 | 0.87 | 1.47 |
| 12-20 00:51 | +10 | SOL | DOWN | 0.70 | 0.80 | 0.73 |
| 12-20 00:51 | +10 stop | BTC | DOWN | 0.56 | 0.66 | 0.66 |
| 12-20 00:49 | +20 | ETH | DOWN | 0.70 | 0.91 | 1.91 |
| 12-20 00:49 | +15 | ETH | DOWN | 0.70 | 0.86 | 1.36 |
| 12-20 00:49 | +5 | ETH | DOWN | 0.70 | 0.75 | 0.21 |
| 12-20 00:49 | +5 | DOGE | DOWN | 0.67 | 0.75 | 0.50 |
| 12-20 00:49 | +10 stop | SOL | UP | 0.56 | 0.32 | -2.74 |
| 12-20 00:48 | +10 stop | HYPE | UP | 0.62 | 0.74 | 0.89 |
| 12-20 00:48 | +15 | BTC | DOWN | 0.58 | 0.77 | 1.59 |
| 12-20 00:48 | +10 stop | DOGE | DOWN | 0.63 | 0.75 | 0.89 |
| 12-20 00:48 | +10 | DOGE | DOWN | 0.63 | 0.75 | 0.89 |
| 12-20 00:48 | +5 | DOGE | DOWN | 0.63 | 0.68 | 0.17 |
| 12-20 00:48 | +10 stop | NEAR | DOWN | 0.70 | 0.51 | -2.22 |
| 12-20 00:48 | +10 stop | BTC | DOWN | 0.66 | 0.50 | -1.94 |
| 12-20 00:47 | +10 stop | ETH | DOWN | 0.67 | 0.78 | 0.81 |
| 12-20 00:47 | +10 | ETH | DOWN | 0.67 | 0.78 | 0.81 |
| 12-20 00:47 | +5 | ETH | DOWN | 0.67 | 0.73 | 0.30 |
| 12-20 00:47 | +5 | XRP | DOWN | 0.65 | 0.74 | 0.60 |
| 12-20 00:47 | +10 stop | SOL | UP | 0.68 | 0.52 | -1.94 |
| 12-20 00:46 | +10 stop | ETH | UP | 0.49 | 0.59 | 0.65 |
| 12-20 00:46 | +10 | ETH | UP | 0.49 | 0.59 | 0.65 |
| 12-20 00:46 | +5 | ETH | UP | 0.49 | 0.59 | 0.65 |
| 12-20 00:46 | +10 stop | BTC | UP | 0.63 | 0.45 | -2.15 |
| 12-20 00:46 | +10 | BTC | UP | 0.63 | no | -6.47 |
| 12-20 00:46 | +5 | BTC | UP | 0.63 | no | -6.47 |
| 12-20 00:46 | +10 stop | HYPE | UP | 0.66 | 0.41 | -2.83 |
| 12-20 00:46 | +20 | HYPE | UP | 0.66 | 0.88 | 1.96 |
| 12-20 00:46 | +15 | HYPE | UP | 0.66 | 0.83 | 1.44 |
| 12-20 00:46 | +10 | HYPE | UP | 0.65 | 0.75 | 0.70 |
| 12-20 00:46 | +5 | HYPE | UP | 0.65 | 0.70 | 0.19 |
| 12-20 00:46 | +5 | DOGE | DOWN | 0.50 | 0.62 | 0.85 |
