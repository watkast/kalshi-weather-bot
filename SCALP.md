# Range-Scalp Bot

*Updated Sat Dec 19 16:56 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 91871 | 80143 | 11728 (236) | 1 | $-24675.65 | -4.3% |
| **+10¢** | 68113 | 54392 | 13721 (293) | 1 | $-23254.03 | -5.4% |
| **+15¢** | 57016 | 42247 | 14769 (374) | 3 | $-20902.41 | -5.8% |
| **+20¢** | 50728 | 35202 | 15526 (458) | 2 | $-18772.33 | -5.9% |
| **+10¢ (15¢ stop)** | 111081 | 110768 | 313 (189) | 0 | $-40265.98 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 16:55 | +10 stop | NEAR | DOWN | 0.71 | 0.81 | 0.74 |
| 12-19 16:55 | +15 | NEAR | DOWN | 0.70 | open |  |
| 12-19 16:55 | +10 | NEAR | DOWN | 0.70 | 0.81 | 0.84 |
| 12-19 16:55 | +5 | NEAR | DOWN | 0.70 | 0.81 | 0.84 |
| 12-19 16:55 | +10 stop | BNB | UP | 0.60 | 0.41 | -2.24 |
| 12-19 16:54 | +10 stop | SOL | DOWN | 0.57 | 0.69 | 0.87 |
| 12-19 16:54 | +20 | SOL | DOWN | 0.58 | 0.79 | 1.80 |
| 12-19 16:54 | +15 | SOL | DOWN | 0.58 | 0.79 | 1.80 |
| 12-19 16:54 | +10 | SOL | DOWN | 0.58 | 0.69 | 0.77 |
| 12-19 16:54 | +5 | SOL | DOWN | 0.58 | 0.63 | 0.15 |
| 12-19 16:54 | +10 stop | BTC | DOWN | 0.51 | 0.64 | 0.95 |
| 12-19 16:53 | +10 stop | BNB | DOWN | 0.62 | 0.35 | -3.03 |
| 12-19 16:53 | +15 | BNB | DOWN | 0.62 | open |  |
| 12-19 16:53 | +10 | BNB | DOWN | 0.62 | 0.74 | 0.89 |
| 12-19 16:53 | +5 | BNB | DOWN | 0.62 | 0.74 | 0.89 |
| 12-19 16:53 | +10 stop | HYPE | UP | 0.53 | 0.63 | 0.65 |
| 12-19 16:51 | +10 stop | HYPE | UP | 0.71 | 0.51 | -2.33 |
| 12-19 16:50 | +5 | BTC | DOWN | 0.70 | 0.77 | 0.42 |
| 12-19 16:50 | +10 stop | BTC | DOWN | 0.70 | 0.53 | -2.03 |
| 12-19 16:49 | +5 | SOL | DOWN | 0.64 | 0.76 | 0.90 |
| 12-19 16:48 | +10 stop | ETH | DOWN | 0.67 | 0.84 | 1.44 |
| 12-19 16:48 | +10 | ETH | DOWN | 0.67 | 0.84 | 1.44 |
| 12-19 16:47 | +10 stop | HYPE | DOWN | 0.67 | 0.49 | -2.14 |
| 12-19 16:47 | +20 | HYPE | DOWN | 0.67 | open |  |
| 12-19 16:47 | +15 | HYPE | DOWN | 0.67 | open |  |
| 12-19 16:47 | +10 | HYPE | DOWN | 0.67 | open |  |
| 12-19 16:47 | +5 | HYPE | DOWN | 0.67 | open |  |
| 12-19 16:47 | +10 stop | SOL | DOWN | 0.58 | 0.76 | 1.49 |
| 12-19 16:47 | +20 | SOL | DOWN | 0.58 | 0.83 | 2.22 |
| 12-19 16:47 | +15 | SOL | DOWN | 0.58 | 0.76 | 1.49 |
| 12-19 16:47 | +10 | SOL | DOWN | 0.58 | 0.76 | 1.49 |
| 12-19 16:47 | +5 | SOL | DOWN | 0.58 | 0.63 | 0.15 |
| 12-19 16:47 | +10 stop | ZEC | DOWN | 0.61 | 0.72 | 0.79 |
| 12-19 16:47 | +20 | ZEC | DOWN | 0.61 | 0.88 | 2.46 |
| 12-19 16:47 | +15 | ZEC | DOWN | 0.61 | 0.76 | 1.21 |
| 12-19 16:47 | +10 | ZEC | DOWN | 0.61 | 0.72 | 0.79 |
| 12-19 16:47 | +5 | ZEC | DOWN | 0.61 | 0.72 | 0.79 |
| 12-19 16:46 | +5 | ETH | DOWN | 0.71 | 0.84 | 1.05 |
| 12-19 16:46 | +10 stop | BTC | DOWN | 0.61 | 0.46 | -1.85 |
| 12-19 16:46 | +20 | BTC | DOWN | 0.61 | 0.88 | 2.45 |
