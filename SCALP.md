# Range-Scalp Bot

*Updated Thu Dec 10 01:54 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 83649 | 72951 | 10698 (200) | 0 | $-22742.65 | -4.3% |
| **+10¢** | 62115 | 49590 | 12525 (252) | 0 | $-21544.45 | -5.5% |
| **+15¢** | 52021 | 38536 | 13485 (316) | 0 | $-19489.61 | -6.0% |
| **+20¢** | 46312 | 32128 | 14184 (391) | 0 | $-17622.07 | -6.1% |
| **+10¢ (15¢ stop)** | 101549 | 101279 | 270 (162) | 0 | $-37545.94 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-10 01:46 | +10 stop | ZEC | DOWN | 0.69 | 0.79 | 0.73 |
| 12-10 01:46 | +20 | ZEC | DOWN | 0.69 | 0.90 | 1.88 |
| 12-10 01:46 | +15 | ZEC | DOWN | 0.69 | 0.85 | 1.36 |
| 12-10 01:46 | +10 | ZEC | DOWN | 0.69 | 0.79 | 0.73 |
| 12-10 01:46 | +5 | ZEC | DOWN | 0.69 | 0.74 | 0.21 |
| 12-10 01:45 | +10 stop | NEAR | DOWN | 0.66 | 0.76 | 0.74 |
| 12-10 01:45 | +20 | NEAR | DOWN | 0.66 | 0.89 | 2.10 |
| 12-10 01:45 | +15 | NEAR | DOWN | 0.66 | 0.83 | 1.47 |
| 12-10 01:45 | +10 | NEAR | DOWN | 0.66 | 0.76 | 0.74 |
| 12-10 01:45 | +5 | NEAR | DOWN | 0.65 | 0.76 | 0.78 |
| 12-10 01:45 | +10 stop | ETH | DOWN | 0.70 | 0.80 | 0.73 |
| 12-10 01:45 | +20 | ETH | DOWN | 0.70 | 0.92 | 1.97 |
| 12-10 01:45 | +15 | ETH | DOWN | 0.70 | 0.92 | 1.97 |
| 12-10 01:45 | +10 | ETH | DOWN | 0.70 | 0.80 | 0.73 |
| 12-10 01:45 | +5 | ETH | DOWN | 0.70 | 0.76 | 0.32 |
| 12-10 01:45 | +10 stop | SOL | DOWN | 0.70 | 0.81 | 0.84 |
| 12-10 01:45 | +20 | SOL | DOWN | 0.70 | 0.90 | 1.82 |
| 12-10 01:45 | +15 | SOL | DOWN | 0.70 | 0.87 | 1.45 |
| 12-10 01:45 | +10 | SOL | DOWN | 0.70 | 0.81 | 0.83 |
| 12-10 01:45 | +5 | SOL | DOWN | 0.70 | 0.78 | 0.51 |
| 12-10 01:45 | +10 stop | DOGE | DOWN | 0.69 | 0.82 | 1.04 |
| 12-10 01:45 | +20 | DOGE | DOWN | 0.69 | 0.91 | 1.96 |
| 12-10 01:45 | +15 | DOGE | DOWN | 0.69 | 0.84 | 1.25 |
| 12-10 01:45 | +10 | DOGE | DOWN | 0.68 | 0.82 | 1.11 |
| 12-10 01:45 | +5 | DOGE | DOWN | 0.69 | 0.82 | 1.04 |
| 12-10 01:38 | +10 stop | HYPE | DOWN | 0.69 | 0.89 | 1.78 |
| 12-10 01:38 | +10 stop | SOL | UP | 0.54 | 0.39 | -1.85 |
| 12-10 01:38 | +5 | SOL | UP | 0.54 | no | -5.58 |
| 12-10 01:37 | +10 stop | XRP | DOWN | 0.67 | 0.77 | 0.71 |
| 12-10 01:37 | +15 | XRP | DOWN | 0.67 | 0.89 | 1.97 |
| 12-10 01:37 | +10 | XRP | DOWN | 0.68 | 0.78 | 0.71 |
| 12-10 01:37 | +5 | XRP | DOWN | 0.68 | 0.76 | 0.51 |
| 12-10 01:37 | +10 stop | ETH | DOWN | 0.64 | 0.75 | 0.79 |
| 12-10 01:37 | +5 | ETH | DOWN | 0.64 | 0.75 | 0.79 |
| 12-10 01:37 | +10 stop | SOL | DOWN | 0.44 | 0.57 | 0.94 |
| 12-10 01:37 | +5 | SOL | DOWN | 0.44 | 0.57 | 0.94 |
| 12-10 01:37 | +10 stop | ZEC | DOWN | 0.69 | 0.89 | 1.78 |
| 12-10 01:37 | +5 | ZEC | DOWN | 0.70 | 0.75 | 0.21 |
| 12-10 01:36 | +10 stop | XRP | DOWN | 0.41 | 0.67 | 2.27 |
| 12-10 01:36 | +15 | XRP | DOWN | 0.42 | 0.67 | 2.16 |
