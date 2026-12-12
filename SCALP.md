# Range-Scalp Bot

*Updated Sat Dec 12 19:35 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 85335 | 74421 | 10914 (213) | 5 | $-23125.72 | -4.3% |
| **+10¢** | 63361 | 50592 | 12769 (266) | 7 | $-21824.51 | -5.5% |
| **+15¢** | 53025 | 39279 | 13746 (332) | 9 | $-19757.50 | -5.9% |
| **+20¢** | 47184 | 32727 | 14457 (408) | 8 | $-17868.51 | -6.0% |
| **+10¢ (15¢ stop)** | 103467 | 103184 | 283 (172) | 5 | $-37981.05 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-12 19:35 | +5 | BNB | UP | 0.69 | 0.81 | 0.94 |
| 12-12 19:34 | +10 stop | XRP | DOWN | 0.54 | open |  |
| 12-12 19:33 | +10 stop | DOGE | DOWN | 0.56 | open |  |
| 12-12 19:33 | +15 | ZEC | DOWN | 0.62 | open |  |
| 12-12 19:33 | +10 stop | ETH | UP | 0.61 | 0.73 | 0.89 |
| 12-12 19:33 | +15 | ETH | UP | 0.61 | open |  |
| 12-12 19:33 | +10 | ETH | UP | 0.61 | 0.73 | 0.89 |
| 12-12 19:33 | +5 | ETH | UP | 0.61 | 0.66 | 0.17 |
| 12-12 19:33 | +10 stop | NEAR | DOWN | 0.60 | open |  |
| 12-12 19:33 | +10 stop | SOL | UP | 0.52 | open |  |
| 12-12 19:33 | +10 | SOL | UP | 0.52 | open |  |
| 12-12 19:33 | +5 | SOL | UP | 0.52 | open |  |
| 12-12 19:33 | +5 | BNB | UP | 0.60 | 0.69 | 0.58 |
| 12-12 19:33 | +5 | ZEC | DOWN | 0.67 | 0.75 | 0.50 |
| 12-12 19:32 | +10 stop | XRP | UP | 0.60 | 0.45 | -1.85 |
| 12-12 19:32 | +10 | XRP | UP | 0.60 | open |  |
| 12-12 19:32 | +10 stop | DOGE | UP | 0.59 | 0.44 | -1.85 |
| 12-12 19:32 | +20 | DOGE | UP | 0.59 | open |  |
| 12-12 19:32 | +15 | DOGE | UP | 0.59 | open |  |
| 12-12 19:32 | +10 | DOGE | UP | 0.59 | open |  |
| 12-12 19:32 | +5 | DOGE | UP | 0.59 | open |  |
| 12-12 19:32 | +10 stop | ZEC | UP | 0.46 | 0.23 | -2.61 |
| 12-12 19:32 | +10 | ZEC | UP | 0.47 | open |  |
| 12-12 19:32 | +5 | ZEC | UP | 0.47 | 0.55 | 0.44 |
| 12-12 19:32 | +5 | XRP | UP | 0.68 | open |  |
| 12-12 19:32 | +10 stop | ZEC | DOWN | 0.46 | 0.58 | 0.84 |
| 12-12 19:32 | +20 | ZEC | DOWN | 0.46 | 0.75 | 2.58 |
| 12-12 19:32 | +15 | ZEC | DOWN | 0.46 | 0.63 | 1.35 |
| 12-12 19:32 | +10 | ZEC | DOWN | 0.46 | 0.58 | 0.84 |
| 12-12 19:32 | +5 | ZEC | DOWN | 0.46 | 0.58 | 0.84 |
| 12-12 19:31 | +5 | HYPE | DOWN | 0.70 | 0.75 | 0.21 |
| 12-12 19:31 | +10 stop | HYPE | DOWN | 0.71 | open |  |
| 12-12 19:31 | +20 | HYPE | DOWN | 0.71 | open |  |
| 12-12 19:31 | +15 | HYPE | DOWN | 0.71 | open |  |
| 12-12 19:31 | +10 | HYPE | DOWN | 0.71 | open |  |
| 12-12 19:31 | +10 stop | NEAR | DOWN | 0.64 | 0.47 | -2.05 |
| 12-12 19:31 | +20 | NEAR | DOWN | 0.64 | open |  |
| 12-12 19:31 | +15 | NEAR | DOWN | 0.64 | open |  |
| 12-12 19:31 | +10 | NEAR | DOWN | 0.65 | open |  |
| 12-12 19:31 | +5 | NEAR | DOWN | 0.65 | open |  |
