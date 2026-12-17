# Range-Scalp Bot

*Updated Thu Dec 17 00:10 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 87785 | 76543 | 11242 (224) | 6 | $-23823.04 | -4.3% |
| **+10¢** | 65155 | 52019 | 13136 (279) | 7 | $-22370.32 | -5.5% |
| **+15¢** | 54534 | 40394 | 14140 (353) | 8 | $-20183.58 | -5.9% |
| **+20¢** | 48537 | 33662 | 14875 (433) | 7 | $-18235.74 | -6.0% |
| **+10¢ (15¢ stop)** | 106315 | 106015 | 300 (182) | 1 | $-38801.08 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 00:10 | +10 stop | BTC | DOWN | 0.58 | open |  |
| 12-17 00:09 | +10 stop | BNB | DOWN | 0.59 | 0.71 | 0.88 |
| 12-17 00:09 | +10 stop | HYPE | UP | 0.70 | 0.81 | 0.84 |
| 12-17 00:09 | +15 | HYPE | UP | 0.71 | open |  |
| 12-17 00:09 | +10 | HYPE | UP | 0.68 | 0.81 | 1.03 |
| 12-17 00:09 | +5 | HYPE | UP | 0.68 | 0.74 | 0.30 |
| 12-17 00:08 | +10 stop | DOGE | DOWN | 0.61 | 0.44 | -2.01 |
| 12-17 00:08 | +10 stop | NEAR | DOWN | 0.62 | 0.39 | -2.64 |
| 12-17 00:07 | +10 stop | HYPE | UP | 0.58 | 0.78 | 1.69 |
| 12-17 00:07 | +10 stop | DOGE | UP | 0.57 | 0.41 | -1.95 |
| 12-17 00:06 | +10 stop | BTC | DOWN | 0.61 | 0.73 | 0.89 |
| 12-17 00:06 | +5 | ETH | DOWN | 0.61 | 0.66 | 0.17 |
| 12-17 00:06 | +10 stop | NEAR | DOWN | 0.49 | 0.59 | 0.65 |
| 12-17 00:05 | +10 stop | HYPE | DOWN | 0.58 | 0.42 | -1.96 |
| 12-17 00:04 | +10 stop | BNB | DOWN | 0.62 | 0.76 | 1.10 |
| 12-17 00:04 | +5 | ZEC | UP | 0.70 | 0.77 | 0.43 |
| 12-17 00:04 | +10 stop | ETH | DOWN | 0.60 | 0.70 | 0.68 |
| 12-17 00:04 | +5 | ETH | DOWN | 0.60 | 0.66 | 0.27 |
| 12-17 00:04 | +10 stop | BTC | DOWN | 0.59 | 0.69 | 0.68 |
| 12-17 00:04 | +5 | ZEC | UP | 0.62 | 0.69 | 0.38 |
| 12-17 00:03 | +10 stop | XRP | DOWN | 0.67 | 0.80 | 1.02 |
| 12-17 00:03 | +10 stop | SOL | DOWN | 0.60 | 0.74 | 1.09 |
| 12-17 00:03 | +5 | ETH | UP | 0.49 | 0.55 | 0.24 |
| 12-17 00:03 | +5 | BNB | UP | 0.67 | open |  |
| 12-17 00:03 | +5 | NEAR | UP | 0.67 | open |  |
| 12-17 00:02 | +10 stop | ZEC | UP | 0.64 | 0.77 | 1.00 |
| 12-17 00:02 | +20 | ZEC | UP | 0.65 | 0.88 | 2.09 |
| 12-17 00:02 | +15 | ZEC | UP | 0.65 | 0.81 | 1.36 |
| 12-17 00:02 | +10 | ZEC | UP | 0.65 | 0.77 | 0.94 |
| 12-17 00:02 | +5 | ZEC | UP | 0.65 | 0.73 | 0.53 |
| 12-17 00:02 | +5 | XRP | UP | 0.63 | open |  |
| 12-17 00:02 | +10 stop | SOL | UP | 0.60 | 0.41 | -2.24 |
| 12-17 00:02 | +20 | SOL | UP | 0.60 | open |  |
| 12-17 00:02 | +15 | SOL | UP | 0.60 | open |  |
| 12-17 00:02 | +10 | SOL | UP | 0.60 | open |  |
| 12-17 00:02 | +5 | SOL | UP | 0.60 | open |  |
| 12-17 00:01 | +10 stop | XRP | UP | 0.57 | 0.36 | -2.45 |
| 12-17 00:01 | +20 | XRP | UP | 0.57 | open |  |
| 12-17 00:01 | +15 | XRP | UP | 0.56 | open |  |
| 12-17 00:01 | +10 | XRP | UP | 0.56 | open |  |
