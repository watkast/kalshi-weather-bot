# Range-Scalp Bot

*Updated Tue Dec 08 09:16 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 82408 | 71864 | 10544 (195) | 0 | $-22434.56 | -4.3% |
| **+10¢** | 61236 | 48900 | 12336 (243) | 0 | $-21208.16 | -5.5% |
| **+15¢** | 51281 | 38007 | 13274 (308) | 0 | $-19102.90 | -5.9% |
| **+20¢** | 45647 | 31679 | 13968 (383) | 0 | $-17311.56 | -6.0% |
| **+10¢ (15¢ stop)** | 100096 | 99834 | 262 (156) | 0 | $-36995.04 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-08 09:13 | +10 stop | HYPE | UP | 0.40 | 0.68 | 2.52 |
| 12-08 09:12 | +10 stop | XRP | DOWN | 0.71 | 0.50 | -2.43 |
| 12-08 09:12 | +10 stop | ETH | UP | 0.54 | 0.64 | 0.65 |
| 12-08 09:12 | +5 | ETH | UP | 0.54 | 0.64 | 0.65 |
| 12-08 09:11 | +10 stop | NEAR | DOWN | 0.60 | 0.73 | 0.99 |
| 12-08 09:11 | +5 | NEAR | DOWN | 0.62 | 0.68 | 0.28 |
| 12-08 09:11 | +10 stop | HYPE | UP | 0.47 | 0.60 | 0.95 |
| 12-08 09:10 | +10 stop | ETH | UP | 0.63 | 0.77 | 1.10 |
| 12-08 09:10 | +5 | XRP | UP | 0.65 | 0.72 | 0.39 |
| 12-08 09:10 | +10 stop | XRP | UP | 0.61 | 0.42 | -2.25 |
| 12-08 09:10 | +5 | XRP | UP | 0.61 | 0.69 | 0.48 |
| 12-08 09:09 | +10 stop | ETH | UP | 0.56 | 0.68 | 0.86 |
| 12-08 09:09 | +10 stop | HYPE | DOWN | 0.62 | 0.47 | -1.85 |
| 12-08 09:09 | +10 stop | NEAR | DOWN | 0.57 | 0.38 | -2.25 |
| 12-08 09:08 | +10 stop | ETH | UP | 0.65 | 0.50 | -1.84 |
| 12-08 09:08 | +10 stop | DOGE | DOWN | 0.57 | 0.75 | 1.48 |
| 12-08 09:08 | +10 stop | BTC | DOWN | 0.64 | 0.76 | 0.90 |
| 12-08 09:07 | +10 stop | DOGE | DOWN | 0.58 | 0.68 | 0.66 |
| 12-08 09:07 | +5 | NEAR | UP | 0.54 | 0.61 | 0.35 |
| 12-08 09:06 | +5 | XRP | UP | 0.57 | 0.63 | 0.28 |
| 12-08 09:06 | +10 stop | NEAR | UP | 0.61 | 0.44 | -2.05 |
| 12-08 09:06 | +5 | NEAR | UP | 0.61 | 0.67 | 0.27 |
| 12-08 09:05 | +5 | SOL | UP | 0.68 | 0.79 | 0.85 |
| 12-08 09:05 | +10 stop | XRP | UP | 0.65 | 0.44 | -2.44 |
| 12-08 09:05 | +10 | XRP | UP | 0.65 | 0.79 | 1.12 |
| 12-08 09:05 | +5 | XRP | UP | 0.65 | 0.70 | 0.19 |
| 12-08 09:05 | +10 stop | BTC | DOWN | 0.48 | 0.59 | 0.75 |
| 12-08 09:05 | +5 | SOL | UP | 0.56 | 0.63 | 0.35 |
| 12-08 09:05 | +10 stop | HYPE | UP | 0.69 | 0.47 | -2.53 |
| 12-08 09:05 | +20 | HYPE | UP | 0.69 | 0.93 | 2.21 |
| 12-08 09:05 | +15 | HYPE | UP | 0.70 | 0.93 | 2.11 |
| 12-08 09:05 | +10 | HYPE | UP | 0.70 | 0.83 | 1.05 |
| 12-08 09:05 | +5 | HYPE | UP | 0.71 | 0.83 | 0.95 |
| 12-08 09:05 | +10 stop | BNB | DOWN | 0.61 | 0.72 | 0.80 |
| 12-08 09:04 | +20 | ZEC | DOWN | 0.69 | 0.92 | 2.10 |
| 12-08 09:03 | +10 stop | NEAR | DOWN | 0.43 | 0.26 | -2.02 |
| 12-08 09:02 | +10 stop | ZEC | DOWN | 0.70 | 0.80 | 0.73 |
| 12-08 09:02 | +15 | ZEC | DOWN | 0.69 | 0.86 | 1.46 |
| 12-08 09:02 | +10 | ZEC | DOWN | 0.69 | 0.80 | 0.83 |
| 12-08 09:02 | +5 | ZEC | DOWN | 0.71 | 0.80 | 0.63 |
