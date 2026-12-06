# Range-Scalp Bot

*Updated Sun Dec 06 18:37 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 80892 | 70554 | 10338 (184) | 2 | $-21972.55 | -4.3% |
| **+10¢** | 60139 | 48037 | 12102 (229) | 2 | $-20826.30 | -5.5% |
| **+15¢** | 50388 | 37362 | 13026 (291) | 2 | $-18757.75 | -5.9% |
| **+20¢** | 44843 | 31140 | 13703 (365) | 2 | $-16964.57 | -6.0% |
| **+10¢ (15¢ stop)** | 98255 | 98010 | 245 (146) | 1 | $-36282.44 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-06 18:35 | +10 stop | DOGE | UP | 0.68 | 0.51 | -2.04 |
| 12-06 18:35 | +10 | DOGE | UP | 0.68 | open |  |
| 12-06 18:35 | +5 | DOGE | UP | 0.68 | open |  |
| 12-06 18:33 | +5 | XRP | UP | 0.60 | 0.74 | 1.09 |
| 12-06 18:32 | +10 stop | SOL | DOWN | 0.59 | open |  |
| 12-06 18:32 | +15 | SOL | DOWN | 0.59 | open |  |
| 12-06 18:32 | +10 | SOL | DOWN | 0.59 | open |  |
| 12-06 18:32 | +5 | SOL | DOWN | 0.59 | open |  |
| 12-06 18:32 | +10 stop | ETH | UP | 0.68 | 0.83 | 1.24 |
| 12-06 18:32 | +10 | ETH | UP | 0.68 | 0.83 | 1.24 |
| 12-06 18:32 | +5 | ETH | UP | 0.68 | 0.76 | 0.51 |
| 12-06 18:32 | +5 | XRP | UP | 0.53 | 0.64 | 0.72 |
| 12-06 18:32 | +10 stop | SOL | UP | 0.46 | 0.63 | 1.35 |
| 12-06 18:32 | +20 | SOL | UP | 0.46 | open |  |
| 12-06 18:32 | +15 | SOL | UP | 0.46 | 0.63 | 1.35 |
| 12-06 18:32 | +10 | SOL | UP | 0.46 | 0.63 | 1.35 |
| 12-06 18:32 | +5 | SOL | UP | 0.46 | 0.63 | 1.35 |
| 12-06 18:31 | +10 stop | HYPE | UP | 0.69 | 0.79 | 0.74 |
| 12-06 18:31 | +20 | HYPE | UP | 0.69 | 0.89 | 1.79 |
| 12-06 18:31 | +15 | HYPE | UP | 0.69 | 0.84 | 1.26 |
| 12-06 18:31 | +10 | HYPE | UP | 0.69 | 0.79 | 0.74 |
| 12-06 18:31 | +5 | HYPE | UP | 0.69 | 0.76 | 0.43 |
| 12-06 18:31 | +10 stop | DOGE | UP | 0.68 | 0.79 | 0.82 |
| 12-06 18:31 | +20 | DOGE | UP | 0.68 | open |  |
| 12-06 18:31 | +15 | DOGE | UP | 0.68 | open |  |
| 12-06 18:31 | +10 | DOGE | UP | 0.68 | 0.79 | 0.82 |
| 12-06 18:31 | +5 | DOGE | UP | 0.68 | 0.79 | 0.82 |
| 12-06 18:31 | +10 stop | NEAR | UP | 0.71 | 0.82 | 0.84 |
| 12-06 18:31 | +20 | NEAR | UP | 0.71 | 0.92 | 1.86 |
| 12-06 18:31 | +15 | NEAR | UP | 0.71 | 0.87 | 1.37 |
| 12-06 18:31 | +10 | NEAR | UP | 0.71 | 0.82 | 0.84 |
| 12-06 18:31 | +5 | NEAR | UP | 0.71 | 0.77 | 0.32 |
| 12-06 18:31 | +10 stop | ETH | UP | 0.61 | 0.72 | 0.78 |
| 12-06 18:31 | +20 | ETH | UP | 0.61 | 0.83 | 1.93 |
| 12-06 18:31 | +15 | ETH | UP | 0.61 | 0.76 | 1.20 |
| 12-06 18:31 | +10 | ETH | UP | 0.61 | 0.72 | 0.78 |
| 12-06 18:31 | +5 | ETH | UP | 0.61 | 0.72 | 0.78 |
| 12-06 18:31 | +10 stop | BTC | UP | 0.68 | 0.79 | 0.82 |
| 12-06 18:31 | +20 | BTC | UP | 0.68 | 0.88 | 1.76 |
| 12-06 18:31 | +15 | BTC | UP | 0.68 | 0.83 | 1.24 |
