# Range-Scalp Bot

*Updated Sun Dec 20 05:17 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 92724 | 80885 | 11839 (241) | 0 | $-24880.32 | -4.3% |
| **+10¢** | 68755 | 54907 | 13848 (298) | 0 | $-23447.97 | -5.4% |
| **+15¢** | 57550 | 42650 | 14900 (381) | 2 | $-20987.71 | -5.8% |
| **+20¢** | 51190 | 35526 | 15664 (465) | 3 | $-18875.84 | -5.9% |
| **+10¢ (15¢ stop)** | 112111 | 111788 | 323 (194) | 0 | $-40556.48 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 05:16 | +10 stop | NEAR | DOWN | 0.63 | 0.74 | 0.79 |
| 12-20 05:16 | +20 | NEAR | DOWN | 0.62 | open |  |
| 12-20 05:16 | +15 | NEAR | DOWN | 0.62 | open |  |
| 12-20 05:16 | +10 | NEAR | DOWN | 0.62 | 0.74 | 0.89 |
| 12-20 05:16 | +5 | NEAR | DOWN | 0.62 | 0.71 | 0.58 |
| 12-20 05:16 | +10 stop | ETH | DOWN | 0.64 | 0.79 | 1.21 |
| 12-20 05:16 | +20 | ETH | DOWN | 0.63 | open |  |
| 12-20 05:16 | +15 | ETH | DOWN | 0.62 | 0.79 | 1.41 |
| 12-20 05:16 | +10 | ETH | DOWN | 0.62 | 0.79 | 1.41 |
| 12-20 05:16 | +5 | ETH | DOWN | 0.62 | 0.79 | 1.41 |
| 12-20 05:16 | +10 stop | XRP | DOWN | 0.55 | 0.74 | 1.58 |
| 12-20 05:16 | +20 | XRP | DOWN | 0.55 | 0.75 | 1.68 |
| 12-20 05:16 | +15 | XRP | DOWN | 0.55 | 0.74 | 1.58 |
| 12-20 05:16 | +10 | XRP | DOWN | 0.55 | 0.74 | 1.56 |
| 12-20 05:16 | +5 | XRP | DOWN | 0.55 | 0.74 | 1.56 |
| 12-20 05:16 | +10 stop | SOL | DOWN | 0.62 | 0.88 | 2.35 |
| 12-20 05:16 | +20 | SOL | DOWN | 0.62 | 0.88 | 2.35 |
| 12-20 05:16 | +15 | SOL | DOWN | 0.62 | 0.88 | 2.35 |
| 12-20 05:16 | +10 | SOL | DOWN | 0.62 | 0.88 | 2.35 |
| 12-20 05:16 | +5 | SOL | DOWN | 0.62 | 0.88 | 2.35 |
| 12-20 05:15 | +10 stop | ZEC | DOWN | 0.70 | 0.82 | 0.94 |
| 12-20 05:15 | +20 | ZEC | DOWN | 0.68 | open |  |
| 12-20 05:15 | +15 | ZEC | DOWN | 0.68 | open |  |
| 12-20 05:15 | +10 | ZEC | DOWN | 0.68 | 0.82 | 1.13 |
| 12-20 05:15 | +5 | ZEC | DOWN | 0.68 | 0.73 | 0.20 |
| 12-20 05:09 | +10 stop | BTC | UP | 0.55 | 0.74 | 1.58 |
| 12-20 05:09 | +15 | BNB | UP | 0.58 | 0.74 | 1.26 |
| 12-20 05:09 | +10 | BNB | UP | 0.58 | 0.68 | 0.66 |
| 12-20 05:08 | +20 | ETH | UP | 0.66 | 0.89 | 2.07 |
| 12-20 05:08 | +10 stop | ETH | UP | 0.65 | 0.77 | 0.91 |
| 12-20 05:08 | +10 stop | XRP | UP | 0.68 | 0.82 | 1.13 |
| 12-20 05:07 | +10 stop | BNB | UP | 0.70 | 0.88 | 1.57 |
| 12-20 05:07 | +10 stop | BTC | UP | 0.59 | 0.71 | 0.88 |
| 12-20 05:06 | +5 | ETH | DOWN | 0.59 | yes | -6.07 |
| 12-20 05:06 | +10 stop | ETH | DOWN | 0.61 | 0.45 | -1.95 |
| 12-20 05:06 | +10 stop | DOGE | UP | 0.62 | 0.85 | 2.04 |
| 12-20 05:05 | +10 stop | XRP | DOWN | 0.68 | 0.38 | -3.33 |
| 12-20 05:05 | +20 | XRP | DOWN | 0.68 | yes | -6.96 |
| 12-20 05:05 | +15 | XRP | DOWN | 0.68 | yes | -6.96 |
| 12-20 05:05 | +10 | XRP | DOWN | 0.69 | yes | -7.05 |
