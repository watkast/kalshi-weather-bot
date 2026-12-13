# Range-Scalp Bot

*Updated Sun Dec 13 11:08 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 85715 | 74744 | 10971 (214) | 4 | $-23281.14 | -4.3% |
| **+10¢** | 63643 | 50809 | 12834 (267) | 5 | $-21975.91 | -5.5% |
| **+15¢** | 53265 | 39447 | 13818 (336) | 7 | $-19902.11 | -6.0% |
| **+20¢** | 47394 | 32860 | 14534 (411) | 7 | $-18036.61 | -6.1% |
| **+10¢ (15¢ stop)** | 103984 | 103698 | 286 (174) | 4 | $-38259.92 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-13 11:07 | +10 stop | BTC | UP | 0.64 | open |  |
| 12-13 11:07 | +15 | ETH | UP | 0.59 | open |  |
| 12-13 11:07 | +10 stop | SOL | UP | 0.55 | 0.66 | 0.76 |
| 12-13 11:06 | +10 stop | XRP | UP | 0.61 | open |  |
| 12-13 11:06 | +10 stop | ETH | UP | 0.59 | open |  |
| 12-13 11:06 | +10 | ETH | UP | 0.58 | 0.68 | 0.66 |
| 12-13 11:05 | +5 | ETH | UP | 0.63 | 0.68 | 0.17 |
| 12-13 11:05 | +10 stop | DOGE | UP | 0.57 | 0.70 | 0.97 |
| 12-13 11:05 | +10 stop | ZEC | UP | 0.61 | 0.74 | 0.99 |
| 12-13 11:05 | +20 | ZEC | UP | 0.61 | 0.81 | 1.72 |
| 12-13 11:05 | +15 | ZEC | UP | 0.61 | 0.76 | 1.20 |
| 12-13 11:05 | +10 | ZEC | UP | 0.61 | 0.74 | 0.99 |
| 12-13 11:05 | +5 | ZEC | UP | 0.62 | 0.74 | 0.90 |
| 12-13 11:04 | +10 stop | NEAR | DOWN | 0.70 | open |  |
| 12-13 11:04 | +10 stop | BTC | DOWN | 0.54 | 0.37 | -2.05 |
| 12-13 11:04 | +20 | BTC | DOWN | 0.54 | open |  |
| 12-13 11:04 | +15 | BTC | DOWN | 0.54 | open |  |
| 12-13 11:04 | +10 | BTC | DOWN | 0.54 | open |  |
| 12-13 11:04 | +5 | BTC | DOWN | 0.54 | open |  |
| 12-13 11:04 | +10 stop | HYPE | UP | 0.63 | 0.73 | 0.73 |
| 12-13 11:04 | +10 | HYPE | UP | 0.63 | 0.73 | 0.73 |
| 12-13 11:04 | +5 | HYPE | UP | 0.63 | 0.70 | 0.42 |
| 12-13 11:04 | +10 stop | SOL | DOWN | 0.60 | 0.45 | -1.85 |
| 12-13 11:04 | +10 stop | BNB | UP | 0.66 | 0.79 | 1.04 |
| 12-13 11:04 | +20 | BNB | UP | 0.66 | 0.87 | 1.88 |
| 12-13 11:04 | +15 | BNB | UP | 0.67 | 0.82 | 1.27 |
| 12-13 11:04 | +10 | BNB | UP | 0.67 | 0.79 | 0.96 |
| 12-13 11:04 | +5 | BNB | UP | 0.67 | 0.74 | 0.44 |
| 12-13 11:04 | +10 stop | ETH | UP | 0.49 | 0.61 | 0.85 |
| 12-13 11:04 | +20 | ETH | UP | 0.49 | open |  |
| 12-13 11:04 | +15 | ETH | UP | 0.49 | 0.64 | 1.15 |
| 12-13 11:04 | +10 | ETH | UP | 0.49 | 0.61 | 0.85 |
| 12-13 11:04 | +5 | ETH | UP | 0.49 | 0.57 | 0.44 |
| 12-13 11:03 | +5 | DOGE | UP | 0.68 | 0.74 | 0.31 |
| 12-13 11:02 | +5 | XRP | UP | 0.71 | open |  |
| 12-13 11:01 | +10 stop | SOL | UP | 0.65 | 0.49 | -1.94 |
| 12-13 11:01 | +20 | SOL | UP | 0.65 | open |  |
| 12-13 11:01 | +15 | SOL | UP | 0.65 | open |  |
| 12-13 11:01 | +10 | SOL | UP | 0.65 | open |  |
| 12-13 11:01 | +5 | SOL | UP | 0.64 | open |  |
