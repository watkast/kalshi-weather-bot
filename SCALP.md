# Range-Scalp Bot

*Updated Sun Dec 20 11:13 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 93136 | 81242 | 11894 (242) | 5 | $-25015.56 | -4.3% |
| **+10¢** | 69037 | 55119 | 13918 (299) | 6 | $-23649.37 | -5.5% |
| **+15¢** | 57781 | 42801 | 14980 (382) | 6 | $-21241.21 | -5.9% |
| **+20¢** | 51401 | 35653 | 15748 (466) | 6 | $-19129.30 | -5.9% |
| **+10¢ (15¢ stop)** | 112606 | 112283 | 323 (194) | 0 | $-40777.17 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 11:12 | +10 stop | BTC | UP | 0.66 | 0.47 | -2.24 |
| 12-20 11:11 | +10 stop | ZEC | UP | 0.59 | 0.74 | 1.19 |
| 12-20 11:11 | +5 | ZEC | UP | 0.59 | 0.67 | 0.47 |
| 12-20 11:11 | +10 stop | NEAR | UP | 0.57 | 0.68 | 0.76 |
| 12-20 11:10 | +10 | ETH | DOWN | 0.71 | 0.87 | 1.37 |
| 12-20 11:10 | +5 | ETH | DOWN | 0.71 | 0.87 | 1.37 |
| 12-20 11:10 | +10 stop | ETH | DOWN | 0.66 | 0.87 | 1.86 |
| 12-20 11:10 | +10 stop | ZEC | DOWN | 0.47 | 0.59 | 0.85 |
| 12-20 11:10 | +5 | ZEC | DOWN | 0.47 | 0.59 | 0.85 |
| 12-20 11:08 | +10 stop | XRP | DOWN | 0.61 | 0.79 | 1.51 |
| 12-20 11:08 | +20 | XRP | DOWN | 0.61 | 0.81 | 1.72 |
| 12-20 11:08 | +15 | XRP | DOWN | 0.61 | 0.79 | 1.51 |
| 12-20 11:08 | +10 | XRP | DOWN | 0.61 | 0.79 | 1.51 |
| 12-20 11:08 | +5 | XRP | DOWN | 0.61 | 0.67 | 0.27 |
| 12-20 11:08 | +10 stop | ETH | UP | 0.66 | 0.40 | -2.93 |
| 12-20 11:08 | +10 stop | SOL | UP | 0.64 | 0.78 | 1.10 |
| 12-20 11:07 | +10 stop | ETH | DOWN | 0.56 | 0.30 | -2.93 |
| 12-20 11:07 | +10 | ETH | DOWN | 0.56 | 0.68 | 0.86 |
| 12-20 11:07 | +5 | ETH | DOWN | 0.56 | 0.68 | 0.86 |
| 12-20 11:07 | +10 stop | HYPE | UP | 0.70 | 0.82 | 0.94 |
| 12-20 11:07 | +10 stop | DOGE | UP | 0.65 | 0.75 | 0.70 |
| 12-20 11:07 | +10 stop | SOL | DOWN | 0.58 | 0.34 | -2.74 |
| 12-20 11:07 | +5 | SOL | DOWN | 0.58 | open |  |
| 12-20 11:07 | +10 stop | ZEC | UP | 0.63 | 0.73 | 0.69 |
| 12-20 11:05 | +5 | BTC | DOWN | 0.61 | open |  |
| 12-20 11:05 | +10 stop | BTC | DOWN | 0.59 | 0.42 | -2.05 |
| 12-20 11:05 | +10 stop | ZEC | UP | 0.56 | 0.39 | -2.05 |
| 12-20 11:05 | +5 | ZEC | UP | 0.57 | 0.62 | 0.15 |
| 12-20 11:05 | +10 stop | HYPE | DOWN | 0.64 | 0.48 | -1.95 |
| 12-20 11:04 | +5 | ETH | DOWN | 0.64 | 0.75 | 0.79 |
| 12-20 11:04 | +5 | DOGE | UP | 0.62 | 0.70 | 0.48 |
| 12-20 11:04 | +10 stop | NEAR | DOWN | 0.69 | 0.47 | -2.53 |
| 12-20 11:04 | +20 | NEAR | DOWN | 0.69 | open |  |
| 12-20 11:04 | +15 | NEAR | DOWN | 0.69 | open |  |
| 12-20 11:04 | +10 | NEAR | DOWN | 0.69 | open |  |
| 12-20 11:04 | +5 | NEAR | DOWN | 0.69 | open |  |
| 12-20 11:03 | +10 stop | BTC | UP | 0.64 | 0.47 | -2.05 |
| 12-20 11:03 | +10 stop | SOL | DOWN | 0.60 | 0.75 | 1.19 |
| 12-20 11:03 | +10 stop | BNB | UP | 0.64 | 0.75 | 0.79 |
| 12-20 11:03 | +10 stop | ZEC | UP | 0.61 | 0.71 | 0.68 |
