# Range-Scalp Bot

*Updated Sat Dec 12 05:30 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 84992 | 74128 | 10864 (212) | 0 | $-22997.19 | -4.3% |
| **+10¢** | 63108 | 50392 | 12716 (265) | 0 | $-21728.82 | -5.5% |
| **+15¢** | 52821 | 39129 | 13692 (331) | 0 | $-19671.18 | -5.9% |
| **+20¢** | 47009 | 32608 | 14401 (408) | 0 | $-17774.11 | -6.0% |
| **+10¢ (15¢ stop)** | 103076 | 102793 | 283 (172) | 0 | $-37865.39 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-12 05:26 | +10 stop | SOL | UP | 0.69 | 0.80 | 0.83 |
| 12-12 05:25 | +10 stop | HYPE | DOWN | 0.55 | 0.34 | -2.44 |
| 12-12 05:25 | +10 stop | DOGE | DOWN | 0.52 | 0.67 | 1.16 |
| 12-12 05:24 | +10 stop | HYPE | UP | 0.45 | 0.59 | 1.05 |
| 12-12 05:24 | +10 stop | NEAR | UP | 0.51 | 0.64 | 0.95 |
| 12-12 05:23 | +10 stop | SOL | UP | 0.55 | 0.34 | -2.44 |
| 12-12 05:23 | +10 stop | HYPE | UP | 0.69 | 0.54 | -1.83 |
| 12-12 05:23 | +15 | HYPE | UP | 0.69 | 0.88 | 1.67 |
| 12-12 05:23 | +10 | HYPE | UP | 0.69 | 0.88 | 1.67 |
| 12-12 05:23 | +5 | HYPE | UP | 0.69 | 0.77 | 0.52 |
| 12-12 05:22 | +10 stop | ETH | DOWN | 0.67 | 0.84 | 1.44 |
| 12-12 05:22 | +10 | ETH | DOWN | 0.67 | 0.84 | 1.44 |
| 12-12 05:22 | +5 | ETH | DOWN | 0.67 | 0.75 | 0.50 |
| 12-12 05:22 | +10 stop | ZEC | UP | 0.71 | 0.85 | 1.16 |
| 12-12 05:22 | +5 | NEAR | DOWN | 0.59 | 0.77 | 1.50 |
| 12-12 05:22 | +10 stop | NEAR | DOWN | 0.59 | 0.42 | -2.05 |
| 12-12 05:22 | +10 stop | DOGE | UP | 0.58 | 0.71 | 0.97 |
| 12-12 05:22 | +10 stop | XRP | UP | 0.66 | 0.81 | 1.23 |
| 12-12 05:20 | +10 stop | ZEC | UP | 0.53 | 0.35 | -2.14 |
| 12-12 05:20 | +10 stop | DOGE | UP | 0.68 | 0.43 | -2.84 |
| 12-12 05:20 | +10 stop | ETH | DOWN | 0.69 | 0.82 | 1.04 |
| 12-12 05:20 | +20 | ETH | DOWN | 0.69 | yes | -7.05 |
| 12-12 05:20 | +15 | ETH | DOWN | 0.69 | 0.84 | 1.25 |
| 12-12 05:20 | +10 | ETH | DOWN | 0.69 | 0.82 | 1.04 |
| 12-12 05:20 | +5 | ETH | DOWN | 0.69 | 0.75 | 0.31 |
| 12-12 05:20 | +10 stop | NEAR | UP | 0.61 | 0.46 | -1.85 |
| 12-12 05:20 | +10 stop | XRP | UP | 0.57 | 0.39 | -2.15 |
| 12-12 05:20 | +10 stop | HYPE | DOWN | 0.55 | 0.71 | 1.27 |
| 12-12 05:20 | +15 | HYPE | DOWN | 0.55 | 0.71 | 1.27 |
| 12-12 05:20 | +10 | HYPE | DOWN | 0.55 | 0.71 | 1.27 |
| 12-12 05:20 | +5 | HYPE | DOWN | 0.55 | 0.64 | 0.55 |
| 12-12 05:20 | +5 | SOL | DOWN | 0.66 | yes | -6.76 |
| 12-12 05:18 | +10 stop | DOGE | DOWN | 0.64 | 0.41 | -2.61 |
| 12-12 05:18 | +20 | DOGE | DOWN | 0.63 | yes | -6.47 |
| 12-12 05:18 | +15 | DOGE | DOWN | 0.63 | yes | -6.47 |
| 12-12 05:18 | +10 | DOGE | DOWN | 0.63 | yes | -6.47 |
| 12-12 05:18 | +5 | DOGE | DOWN | 0.63 | yes | -6.47 |
| 12-12 05:18 | +5 | NEAR | DOWN | 0.57 | 0.66 | 0.58 |
| 12-12 05:17 | +10 stop | ZEC | DOWN | 0.61 | 0.43 | -2.15 |
| 12-12 05:17 | +20 | ZEC | DOWN | 0.61 | yes | -6.27 |
