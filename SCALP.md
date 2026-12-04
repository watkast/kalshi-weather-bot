# Range-Scalp Bot

*Updated Fri Dec 04 11:51 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 78532 | 68498 | 10034 (177) | 1 | $-21302.34 | -4.3% |
| **+10¢** | 58415 | 46677 | 11738 (223) | 1 | $-20090.18 | -5.5% |
| **+15¢** | 48928 | 36289 | 12639 (284) | 1 | $-18087.09 | -5.9% |
| **+20¢** | 43542 | 30239 | 13303 (355) | 2 | $-16422.55 | -6.0% |
| **+10¢ (15¢ stop)** | 95548 | 95312 | 236 (139) | 0 | $-35524.59 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-04 11:48 | +10 stop | HYPE | DOWN | 0.63 | 0.77 | 1.10 |
| 12-04 11:47 | +10 stop | HYPE | UP | 0.58 | 0.43 | -1.86 |
| 12-04 11:47 | +20 | HYPE | UP | 0.58 | open |  |
| 12-04 11:47 | +15 | HYPE | UP | 0.58 | open |  |
| 12-04 11:47 | +10 | HYPE | UP | 0.58 | open |  |
| 12-04 11:47 | +5 | HYPE | UP | 0.58 | open |  |
| 12-04 11:46 | +10 stop | BTC | DOWN | 0.70 | 0.81 | 0.84 |
| 12-04 11:46 | +20 | BTC | DOWN | 0.70 | 0.90 | 1.79 |
| 12-04 11:46 | +15 | BTC | DOWN | 0.70 | 0.90 | 1.79 |
| 12-04 11:46 | +10 | BTC | DOWN | 0.70 | 0.81 | 0.84 |
| 12-04 11:46 | +5 | BTC | DOWN | 0.70 | 0.76 | 0.32 |
| 12-04 11:46 | +10 stop | ETH | DOWN | 0.65 | 0.76 | 0.81 |
| 12-04 11:46 | +20 | ETH | DOWN | 0.65 | open |  |
| 12-04 11:46 | +15 | ETH | DOWN | 0.64 | 0.82 | 1.52 |
| 12-04 11:46 | +10 | ETH | DOWN | 0.64 | 0.74 | 0.69 |
| 12-04 11:46 | +5 | ETH | DOWN | 0.64 | 0.72 | 0.50 |
| 12-04 11:46 | +10 stop | XRP | DOWN | 0.71 | 0.88 | 1.47 |
| 12-04 11:46 | +20 | XRP | DOWN | 0.71 | 0.92 | 1.88 |
| 12-04 11:46 | +15 | XRP | DOWN | 0.71 | 0.88 | 1.47 |
| 12-04 11:46 | +10 | XRP | DOWN | 0.71 | 0.88 | 1.47 |
| 12-04 11:46 | +5 | XRP | DOWN | 0.71 | 0.88 | 1.47 |
| 12-04 11:46 | +10 stop | ZEC | DOWN | 0.68 | 0.79 | 0.82 |
| 12-04 11:46 | +20 | ZEC | DOWN | 0.68 | 0.92 | 2.15 |
| 12-04 11:46 | +15 | ZEC | DOWN | 0.68 | 0.84 | 1.34 |
| 12-04 11:46 | +10 | ZEC | DOWN | 0.68 | 0.79 | 0.82 |
| 12-04 11:46 | +5 | ZEC | DOWN | 0.68 | 0.73 | 0.20 |
| 12-04 11:46 | +10 stop | SOL | DOWN | 0.70 | 0.81 | 0.84 |
| 12-04 11:46 | +20 | SOL | DOWN | 0.70 | 0.91 | 1.92 |
| 12-04 11:46 | +15 | SOL | DOWN | 0.70 | 0.85 | 1.26 |
| 12-04 11:46 | +10 | SOL | DOWN | 0.70 | 0.81 | 0.84 |
| 12-04 11:46 | +5 | SOL | DOWN | 0.70 | 0.81 | 0.84 |
| 12-04 11:39 | +10 stop | HYPE | UP | 0.60 | 0.76 | 1.27 |
| 12-04 11:39 | +20 | HYPE | UP | 0.61 | 0.81 | 1.72 |
| 12-04 11:39 | +15 | HYPE | UP | 0.62 | 0.81 | 1.62 |
| 12-04 11:39 | +10 | HYPE | UP | 0.65 | 0.76 | 0.81 |
| 12-04 11:39 | +5 | HYPE | UP | 0.62 | 0.68 | 0.24 |
| 12-04 11:39 | +10 stop | NEAR | UP | 0.51 | 0.61 | 0.65 |
| 12-04 11:39 | +20 | NEAR | UP | 0.51 | 0.74 | 1.98 |
| 12-04 11:39 | +15 | NEAR | UP | 0.51 | 0.74 | 1.98 |
| 12-04 11:39 | +10 | NEAR | UP | 0.51 | 0.61 | 0.65 |
