# Range-Scalp Bot

*Updated Thu Dec 31 11:09 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 108061 | 94275 | 13786 (284) | 6 | $-29036.32 | -4.3% |
| **+10¢** | 79882 | 63720 | 16162 (354) | 6 | $-27688.26 | -5.5% |
| **+15¢** | 66797 | 49422 | 17375 (446) | 6 | $-24848.67 | -5.9% |
| **+20¢** | 59440 | 41165 | 18275 (548) | 6 | $-22358.75 | -6.0% |
| **+10¢ (15¢ stop)** | 129906 | 129516 | 390 (235) | 1 | $-45881.34 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 11:09 | +10 stop | DOGE | UP | 0.69 | open |  |
| 12-31 11:09 | +15 | DOGE | UP | 0.69 | open |  |
| 12-31 11:09 | +10 | DOGE | UP | 0.69 | open |  |
| 12-31 11:08 | +10 stop | DOGE | UP | 0.63 | 0.75 | 0.89 |
| 12-31 11:07 | +10 stop | DOGE | DOWN | 0.61 | 0.38 | -2.64 |
| 12-31 11:07 | +5 | DOGE | DOWN | 0.61 | open |  |
| 12-31 11:06 | +10 stop | BTC | UP | 0.71 | 0.86 | 1.26 |
| 12-31 11:06 | +10 stop | ETH | UP | 0.65 | 0.77 | 0.91 |
| 12-31 11:06 | +10 stop | NEAR | DOWN | 0.67 | 0.23 | -4.69 |
| 12-31 11:06 | +20 | NEAR | DOWN | 0.68 | open |  |
| 12-31 11:06 | +15 | NEAR | DOWN | 0.69 | open |  |
| 12-31 11:06 | +10 | NEAR | DOWN | 0.69 | open |  |
| 12-31 11:06 | +5 | NEAR | DOWN | 0.69 | open |  |
| 12-31 11:05 | +10 stop | BNB | DOWN | 0.59 | 0.42 | -2.05 |
| 12-31 11:05 | +10 | BNB | DOWN | 0.59 | open |  |
| 12-31 11:05 | +5 | BNB | DOWN | 0.59 | open |  |
| 12-31 11:05 | +10 stop | DOGE | DOWN | 0.58 | 0.36 | -2.55 |
| 12-31 11:05 | +15 | ETH | DOWN | 0.54 | open |  |
| 12-31 11:05 | +5 | ZEC | UP | 0.63 | 0.72 | 0.59 |
| 12-31 11:04 | +5 | HYPE | DOWN | 0.67 | open |  |
| 12-31 11:04 | +10 stop | SOL | UP | 0.59 | 0.71 | 0.88 |
| 12-31 11:04 | +10 | SOL | UP | 0.59 | 0.71 | 0.88 |
| 12-31 11:04 | +10 stop | XRP | UP | 0.61 | 0.79 | 1.51 |
| 12-31 11:04 | +10 | XRP | UP | 0.61 | 0.79 | 1.51 |
| 12-31 11:04 | +5 | SOL | UP | 0.63 | 0.71 | 0.48 |
| 12-31 11:04 | +5 | XRP | UP | 0.64 | 0.79 | 1.21 |
| 12-31 11:04 | +5 | ZEC | UP | 0.51 | 0.57 | 0.24 |
| 12-31 11:04 | +10 stop | HYPE | DOWN | 0.62 | 0.45 | -2.04 |
| 12-31 11:03 | +5 | HYPE | DOWN | 0.56 | 0.64 | 0.45 |
| 12-31 11:02 | +10 stop | DOGE | DOWN | 0.53 | 0.73 | 1.68 |
| 12-31 11:02 | +10 stop | ETH | DOWN | 0.59 | 0.43 | -1.95 |
| 12-31 11:02 | +10 | ETH | DOWN | 0.59 | open |  |
| 12-31 11:02 | +5 | BTC | DOWN | 0.60 | open |  |
| 12-31 11:02 | +5 | ETH | DOWN | 0.64 | open |  |
| 12-31 11:01 | +10 stop | SOL | UP | 0.55 | 0.66 | 0.76 |
| 12-31 11:01 | +20 | SOL | UP | 0.55 | 0.75 | 1.68 |
| 12-31 11:01 | +15 | SOL | UP | 0.55 | 0.71 | 1.27 |
| 12-31 11:01 | +10 | SOL | UP | 0.55 | 0.66 | 0.76 |
| 12-31 11:01 | +5 | SOL | UP | 0.55 | 0.63 | 0.45 |
| 12-31 11:01 | +10 stop | HYPE | UP | 0.60 | 0.37 | -2.64 |
