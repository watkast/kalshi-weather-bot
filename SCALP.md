# Range-Scalp Bot

*Updated Sat Dec 12 15:40 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 85031 | 74161 | 10870 (212) | 1 | $-23020.58 | -4.3% |
| **+10¢** | 63138 | 50416 | 12722 (265) | 1 | $-21740.60 | -5.5% |
| **+15¢** | 52846 | 39148 | 13698 (331) | 1 | $-19678.92 | -5.9% |
| **+20¢** | 47029 | 32623 | 14406 (408) | 1 | $-17774.06 | -6.0% |
| **+10¢ (15¢ stop)** | 103113 | 102830 | 283 (172) | 0 | $-37865.19 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-12 15:39 | +10 stop | XRP | DOWN | 0.67 | 0.78 | 0.81 |
| 12-12 15:39 | +15 | XRP | DOWN | 0.68 | 0.83 | 1.24 |
| 12-12 15:39 | +10 | XRP | DOWN | 0.66 | 0.78 | 0.91 |
| 12-12 15:39 | +5 | XRP | DOWN | 0.66 | 0.71 | 0.19 |
| 12-12 15:38 | +10 stop | NEAR | DOWN | 0.65 | 0.78 | 1.01 |
| 12-12 15:38 | +15 | NEAR | DOWN | 0.65 | 0.84 | 1.64 |
| 12-12 15:38 | +10 | NEAR | DOWN | 0.65 | 0.78 | 1.01 |
| 12-12 15:38 | +5 | NEAR | DOWN | 0.65 | 0.73 | 0.50 |
| 12-12 15:37 | +10 stop | HYPE | DOWN | 0.60 | 0.45 | -1.85 |
| 12-12 15:34 | +10 stop | HYPE | UP | 0.65 | 0.46 | -2.24 |
| 12-12 15:34 | +10 | HYPE | UP | 0.65 | open |  |
| 12-12 15:34 | +5 | HYPE | UP | 0.65 | open |  |
| 12-12 15:34 | +10 stop | XRP | DOWN | 0.63 | 0.75 | 0.89 |
| 12-12 15:34 | +20 | XRP | DOWN | 0.63 | 0.83 | 1.73 |
| 12-12 15:34 | +15 | XRP | DOWN | 0.63 | 0.80 | 1.41 |
| 12-12 15:34 | +10 | XRP | DOWN | 0.63 | 0.75 | 0.89 |
| 12-12 15:34 | +5 | XRP | DOWN | 0.63 | 0.68 | 0.17 |
| 12-12 15:34 | +10 stop | NEAR | DOWN | 0.68 | 0.83 | 1.24 |
| 12-12 15:34 | +20 | NEAR | DOWN | 0.68 | 0.93 | 2.29 |
| 12-12 15:34 | +15 | NEAR | DOWN | 0.68 | 0.83 | 1.24 |
| 12-12 15:34 | +10 | NEAR | DOWN | 0.68 | 0.83 | 1.24 |
| 12-12 15:34 | +5 | NEAR | DOWN | 0.68 | 0.73 | 0.20 |
| 12-12 15:34 | +5 | HYPE | UP | 0.56 | 0.65 | 0.56 |
| 12-12 15:33 | +5 | HYPE | UP | 0.49 | 0.55 | 0.24 |
| 12-12 15:33 | +5 | BNB | DOWN | 0.62 | 0.67 | 0.17 |
| 12-12 15:32 | +10 stop | ZEC | DOWN | 0.66 | 0.76 | 0.71 |
| 12-12 15:32 | +10 | ZEC | DOWN | 0.66 | 0.76 | 0.71 |
| 12-12 15:32 | +5 | ZEC | DOWN | 0.66 | 0.72 | 0.29 |
| 12-12 15:32 | +5 | BTC | DOWN | 0.68 | 0.74 | 0.30 |
| 12-12 15:32 | +10 stop | DOGE | DOWN | 0.62 | 0.73 | 0.79 |
| 12-12 15:32 | +20 | DOGE | DOWN | 0.62 | 0.83 | 1.83 |
| 12-12 15:32 | +15 | DOGE | DOWN | 0.62 | 0.79 | 1.41 |
| 12-12 15:32 | +10 | DOGE | DOWN | 0.62 | 0.73 | 0.79 |
| 12-12 15:32 | +5 | DOGE | DOWN | 0.62 | 0.73 | 0.79 |
| 12-12 15:31 | +10 stop | SOL | DOWN | 0.61 | 0.71 | 0.68 |
| 12-12 15:31 | +20 | SOL | DOWN | 0.61 | 0.89 | 2.56 |
| 12-12 15:31 | +15 | SOL | DOWN | 0.61 | 0.77 | 1.30 |
| 12-12 15:31 | +10 | SOL | DOWN | 0.61 | 0.71 | 0.68 |
| 12-12 15:31 | +5 | SOL | DOWN | 0.61 | 0.66 | 0.17 |
| 12-12 15:31 | +10 stop | ETH | DOWN | 0.65 | 0.77 | 0.91 |
