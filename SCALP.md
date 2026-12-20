# Range-Scalp Bot

*Updated Sun Dec 20 04:36 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 92669 | 80837 | 11832 (241) | 6 | $-24871.46 | -4.3% |
| **+10¢** | 68707 | 54867 | 13840 (298) | 7 | $-23443.36 | -5.4% |
| **+15¢** | 57511 | 42619 | 14892 (381) | 7 | $-20992.58 | -5.8% |
| **+20¢** | 51153 | 35497 | 15656 (465) | 8 | $-18886.37 | -5.9% |
| **+10¢ (15¢ stop)** | 112032 | 111709 | 323 (194) | 5 | $-40563.44 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 04:36 | +15 | BNB | UP | 0.62 | open |  |
| 12-20 04:36 | +10 stop | BTC | UP | 0.61 | open |  |
| 12-20 04:36 | +15 | BTC | UP | 0.61 | open |  |
| 12-20 04:36 | +10 | BTC | UP | 0.61 | open |  |
| 12-20 04:36 | +5 | BTC | UP | 0.59 | 0.66 | 0.37 |
| 12-20 04:35 | +5 | ZEC | UP | 0.68 | open |  |
| 12-20 04:35 | +10 stop | ZEC | UP | 0.66 | open |  |
| 12-20 04:35 | +10 stop | ETH | UP | 0.65 | open |  |
| 12-20 04:35 | +10 stop | NEAR | UP | 0.56 | 0.67 | 0.76 |
| 12-20 04:35 | +10 stop | BNB | UP | 0.69 | open |  |
| 12-20 04:35 | +10 | BNB | UP | 0.69 | open |  |
| 12-20 04:34 | +5 | BNB | UP | 0.69 | open |  |
| 12-20 04:34 | +10 stop | XRP | UP | 0.62 | 0.76 | 1.10 |
| 12-20 04:34 | +10 stop | HYPE | UP | 0.58 | open |  |
| 12-20 04:34 | +10 stop | BTC | UP | 0.58 | 0.72 | 1.07 |
| 12-20 04:33 | +10 stop | SOL | UP | 0.66 | 0.79 | 1.02 |
| 12-20 04:33 | +20 | SOL | UP | 0.66 | open |  |
| 12-20 04:33 | +15 | SOL | UP | 0.66 | 0.83 | 1.39 |
| 12-20 04:33 | +10 | SOL | UP | 0.66 | 0.79 | 0.97 |
| 12-20 04:33 | +5 | SOL | UP | 0.66 | 0.75 | 0.55 |
| 12-20 04:33 | +10 stop | XRP | DOWN | 0.55 | 0.40 | -1.85 |
| 12-20 04:33 | +20 | XRP | DOWN | 0.55 | open |  |
| 12-20 04:33 | +15 | XRP | DOWN | 0.55 | open |  |
| 12-20 04:33 | +10 | XRP | DOWN | 0.55 | open |  |
| 12-20 04:33 | +5 | XRP | DOWN | 0.55 | open |  |
| 12-20 04:32 | +10 stop | BTC | DOWN | 0.65 | 0.47 | -2.14 |
| 12-20 04:32 | +10 stop | ZEC | DOWN | 0.57 | 0.42 | -1.86 |
| 12-20 04:32 | +10 stop | NEAR | DOWN | 0.61 | 0.45 | -1.98 |
| 12-20 04:32 | +20 | NEAR | DOWN | 0.61 | open |  |
| 12-20 04:32 | +15 | NEAR | DOWN | 0.61 | open |  |
| 12-20 04:32 | +10 | NEAR | DOWN | 0.61 | open |  |
| 12-20 04:32 | +5 | NEAR | DOWN | 0.61 | open |  |
| 12-20 04:32 | +10 stop | DOGE | UP | 0.66 | 0.76 | 0.71 |
| 12-20 04:32 | +20 | DOGE | UP | 0.66 | 0.86 | 1.75 |
| 12-20 04:32 | +15 | DOGE | UP | 0.66 | 0.84 | 1.54 |
| 12-20 04:32 | +10 | DOGE | UP | 0.66 | 0.76 | 0.71 |
| 12-20 04:32 | +5 | DOGE | UP | 0.66 | 0.76 | 0.71 |
| 12-20 04:32 | +10 stop | ETH | DOWN | 0.63 | 0.45 | -2.15 |
| 12-20 04:32 | +20 | ETH | DOWN | 0.63 | open |  |
| 12-20 04:32 | +15 | ETH | DOWN | 0.63 | open |  |
