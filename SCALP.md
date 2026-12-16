# Range-Scalp Bot

*Updated Wed Dec 16 15:53 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 87299 | 76129 | 11170 (224) | 4 | $-23623.62 | -4.3% |
| **+10¢** | 64806 | 51749 | 13057 (278) | 6 | $-22196.33 | -5.4% |
| **+15¢** | 54239 | 40181 | 14058 (352) | 6 | $-20037.85 | -5.9% |
| **+20¢** | 48274 | 33488 | 14786 (432) | 7 | $-18072.02 | -6.0% |
| **+10¢ (15¢ stop)** | 105755 | 105456 | 299 (182) | 2 | $-38626.60 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-16 15:52 | +10 stop | DOGE | UP | 0.59 | open |  |
| 12-16 15:52 | +10 | DOGE | UP | 0.60 | open |  |
| 12-16 15:52 | +5 | DOGE | UP | 0.59 | open |  |
| 12-16 15:52 | +10 stop | DOGE | UP | 0.58 | 0.69 | 0.77 |
| 12-16 15:52 | +15 | DOGE | UP | 0.58 | open |  |
| 12-16 15:52 | +10 | DOGE | UP | 0.58 | 0.69 | 0.77 |
| 12-16 15:52 | +5 | DOGE | UP | 0.58 | 0.69 | 0.77 |
| 12-16 15:51 | +10 stop | NEAR | DOWN | 0.71 | 0.84 | 1.05 |
| 12-16 15:51 | +5 | NEAR | DOWN | 0.71 | 0.77 | 0.32 |
| 12-16 15:51 | +10 stop | HYPE | DOWN | 0.62 | open |  |
| 12-16 15:51 | +10 stop | XRP | UP | 0.70 | 0.44 | -2.93 |
| 12-16 15:51 | +10 | XRP | UP | 0.70 | open |  |
| 12-16 15:51 | +5 | XRP | UP | 0.70 | open |  |
| 12-16 15:50 | +10 stop | SOL | UP | 0.49 | 0.33 | -1.99 |
| 12-16 15:50 | +5 | NEAR | UP | 0.48 | 0.65 | 1.36 |
| 12-16 15:49 | +10 stop | HYPE | DOWN | 0.60 | 0.40 | -2.34 |
| 12-16 15:49 | +10 stop | HYPE | DOWN | 0.52 | 0.64 | 0.85 |
| 12-16 15:49 | +5 | SOL | DOWN | 0.53 | 0.60 | 0.35 |
| 12-16 15:49 | +5 | DOGE | UP | 0.62 | 0.71 | 0.58 |
| 12-16 15:49 | +5 | XRP | UP | 0.68 | 0.73 | 0.20 |
| 12-16 15:49 | +5 | NEAR | UP | 0.56 | 0.63 | 0.35 |
| 12-16 15:49 | +5 | BNB | UP | 0.62 | 0.68 | 0.22 |
| 12-16 15:49 | +10 stop | ZEC | UP | 0.52 | 0.27 | -2.82 |
| 12-16 15:48 | +10 stop | NEAR | UP | 0.63 | 0.47 | -1.95 |
| 12-16 15:48 | +10 stop | SOL | DOWN | 0.51 | 0.36 | -1.85 |
| 12-16 15:48 | +5 | SOL | DOWN | 0.51 | 0.56 | 0.14 |
| 12-16 15:48 | +10 stop | NEAR | DOWN | 0.44 | 0.56 | 0.84 |
| 12-16 15:48 | +10 stop | ZEC | DOWN | 0.63 | 0.37 | -2.93 |
| 12-16 15:47 | +10 stop | DOGE | UP | 0.58 | 0.71 | 0.97 |
| 12-16 15:47 | +15 | DOGE | UP | 0.58 | 0.79 | 1.80 |
| 12-16 15:47 | +10 | DOGE | UP | 0.59 | 0.71 | 0.88 |
| 12-16 15:47 | +5 | DOGE | UP | 0.59 | 0.66 | 0.37 |
| 12-16 15:47 | +10 stop | XRP | UP | 0.61 | 0.71 | 0.68 |
| 12-16 15:47 | +20 | XRP | UP | 0.61 | open |  |
| 12-16 15:47 | +15 | XRP | UP | 0.61 | open |  |
| 12-16 15:47 | +10 | XRP | UP | 0.61 | 0.71 | 0.68 |
| 12-16 15:47 | +5 | XRP | UP | 0.61 | 0.67 | 0.27 |
| 12-16 15:47 | +10 stop | BTC | UP | 0.57 | 0.70 | 0.97 |
| 12-16 15:47 | +15 | BTC | UP | 0.57 | 0.77 | 1.69 |
| 12-16 15:47 | +10 | BTC | UP | 0.57 | 0.70 | 0.97 |
