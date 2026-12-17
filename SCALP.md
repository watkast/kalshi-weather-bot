# Range-Scalp Bot

*Updated Thu Dec 17 11:38 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 88317 | 77017 | 11300 (229) | 8 | $-23861.15 | -4.3% |
| **+10¢** | 65542 | 52339 | 13203 (284) | 8 | $-22384.83 | -5.4% |
| **+15¢** | 54857 | 40645 | 14212 (360) | 8 | $-20152.83 | -5.9% |
| **+20¢** | 48815 | 33863 | 14952 (441) | 9 | $-18210.29 | -5.9% |
| **+10¢ (15¢ stop)** | 106919 | 106616 | 303 (185) | 5 | $-38889.19 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 11:38 | +10 stop | BTC | DOWN | 0.54 | open |  |
| 12-17 11:37 | +5 | ZEC | DOWN | 0.65 | open |  |
| 12-17 11:37 | +5 | ETH | DOWN | 0.71 | open |  |
| 12-17 11:36 | +5 | ZEC | DOWN | 0.62 | 0.67 | 0.17 |
| 12-17 11:36 | +10 stop | BTC | UP | 0.57 | 0.40 | -2.05 |
| 12-17 11:36 | +5 | ZEC | DOWN | 0.59 | 0.66 | 0.37 |
| 12-17 11:36 | +10 stop | NEAR | UP | 0.71 | open |  |
| 12-17 11:36 | +10 | NEAR | UP | 0.71 | open |  |
| 12-17 11:36 | +5 | NEAR | UP | 0.71 | open |  |
| 12-17 11:36 | +10 stop | ETH | DOWN | 0.61 | open |  |
| 12-17 11:36 | +10 | ETH | DOWN | 0.61 | open |  |
| 12-17 11:36 | +5 | ETH | DOWN | 0.61 | 0.67 | 0.27 |
| 12-17 11:36 | +10 stop | DOGE | UP | 0.58 | 0.68 | 0.66 |
| 12-17 11:35 | +10 stop | NEAR | UP | 0.59 | 0.73 | 1.09 |
| 12-17 11:35 | +20 | NEAR | UP | 0.59 | open |  |
| 12-17 11:35 | +15 | NEAR | UP | 0.59 | 0.75 | 1.29 |
| 12-17 11:35 | +10 | NEAR | UP | 0.59 | 0.73 | 1.09 |
| 12-17 11:35 | +5 | NEAR | UP | 0.59 | 0.73 | 1.09 |
| 12-17 11:35 | +10 stop | DOGE | DOWN | 0.57 | 0.37 | -2.35 |
| 12-17 11:34 | +10 stop | BNB | UP | 0.70 | 0.82 | 0.94 |
| 12-17 11:34 | +10 stop | XRP | UP | 0.62 | 0.74 | 0.89 |
| 12-17 11:32 | +5 | SOL | DOWN | 0.65 | open |  |
| 12-17 11:31 | +10 stop | XRP | DOWN | 0.60 | 0.42 | -2.15 |
| 12-17 11:31 | +20 | XRP | DOWN | 0.60 | open |  |
| 12-17 11:31 | +15 | XRP | DOWN | 0.60 | open |  |
| 12-17 11:31 | +10 | XRP | DOWN | 0.59 | open |  |
| 12-17 11:31 | +5 | XRP | DOWN | 0.59 | open |  |
| 12-17 11:31 | +10 stop | SOL | DOWN | 0.63 | open |  |
| 12-17 11:31 | +20 | SOL | DOWN | 0.61 | open |  |
| 12-17 11:31 | +15 | SOL | DOWN | 0.61 | open |  |
| 12-17 11:31 | +10 | SOL | DOWN | 0.61 | open |  |
| 12-17 11:31 | +5 | SOL | DOWN | 0.61 | 0.68 | 0.40 |
| 12-17 11:31 | +10 stop | ETH | DOWN | 0.70 | 0.81 | 0.84 |
| 12-17 11:31 | +20 | ETH | DOWN | 0.70 | open |  |
| 12-17 11:31 | +15 | ETH | DOWN | 0.70 | open |  |
| 12-17 11:31 | +10 | ETH | DOWN | 0.70 | 0.81 | 0.84 |
| 12-17 11:31 | +5 | ETH | DOWN | 0.71 | 0.76 | 0.22 |
| 12-17 11:31 | +10 stop | BTC | DOWN | 0.64 | 0.39 | -2.84 |
| 12-17 11:31 | +20 | BTC | DOWN | 0.65 | open |  |
| 12-17 11:31 | +15 | BTC | DOWN | 0.66 | open |  |
