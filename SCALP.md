# Range-Scalp Bot

*Updated Thu Dec 17 04:06 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 88060 | 76792 | 11268 (224) | 5 | $-23829.24 | -4.3% |
| **+10¢** | 65363 | 52195 | 13168 (279) | 5 | $-22364.92 | -5.4% |
| **+15¢** | 54704 | 40530 | 14174 (353) | 8 | $-20164.90 | -5.9% |
| **+20¢** | 48682 | 33772 | 14910 (433) | 9 | $-18210.90 | -6.0% |
| **+10¢ (15¢ stop)** | 106615 | 106315 | 300 (182) | 5 | $-38817.60 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 04:05 | +10 stop | HYPE | UP | 0.68 | open |  |
| 12-17 04:05 | +15 | HYPE | UP | 0.68 | open |  |
| 12-17 04:05 | +10 | HYPE | UP | 0.68 | open |  |
| 12-17 04:05 | +5 | BNB | UP | 0.67 | open |  |
| 12-17 04:05 | +5 | HYPE | UP | 0.62 | 0.68 | 0.27 |
| 12-17 04:05 | +10 stop | XRP | DOWN | 0.46 | open |  |
| 12-17 04:05 | +10 stop | DOGE | DOWN | 0.55 | open |  |
| 12-17 04:04 | +10 stop | ZEC | UP | 0.51 | open |  |
| 12-17 04:04 | +20 | ZEC | UP | 0.51 | open |  |
| 12-17 04:04 | +15 | ZEC | UP | 0.51 | open |  |
| 12-17 04:04 | +10 | ZEC | UP | 0.51 | open |  |
| 12-17 04:04 | +5 | ZEC | UP | 0.51 | open |  |
| 12-17 04:03 | +5 | BTC | UP | 0.64 | open |  |
| 12-17 04:03 | +10 stop | XRP | UP | 0.59 | 0.43 | -1.95 |
| 12-17 04:03 | +10 stop | BNB | UP | 0.62 | open |  |
| 12-17 04:03 | +20 | BNB | UP | 0.62 | open |  |
| 12-17 04:03 | +15 | BNB | UP | 0.62 | open |  |
| 12-17 04:03 | +10 | BNB | UP | 0.62 | open |  |
| 12-17 04:03 | +5 | BNB | UP | 0.62 | 0.69 | 0.40 |
| 12-17 04:02 | +10 stop | HYPE | UP | 0.53 | 0.68 | 1.16 |
| 12-17 04:02 | +20 | HYPE | UP | 0.53 | open |  |
| 12-17 04:02 | +15 | HYPE | UP | 0.53 | 0.68 | 1.16 |
| 12-17 04:02 | +10 | HYPE | UP | 0.53 | 0.68 | 1.16 |
| 12-17 04:02 | +5 | HYPE | UP | 0.53 | 0.62 | 0.55 |
| 12-17 04:02 | +10 stop | DOGE | DOWN | 0.63 | 0.45 | -2.15 |
| 12-17 04:02 | +20 | DOGE | DOWN | 0.63 | open |  |
| 12-17 04:02 | +15 | DOGE | DOWN | 0.63 | open |  |
| 12-17 04:02 | +10 | DOGE | DOWN | 0.63 | open |  |
| 12-17 04:02 | +5 | DOGE | DOWN | 0.63 | open |  |
| 12-17 04:01 | +10 stop | SOL | UP | 0.60 | 0.70 | 0.68 |
| 12-17 04:01 | +20 | SOL | UP | 0.60 | open |  |
| 12-17 04:01 | +15 | SOL | UP | 0.60 | open |  |
| 12-17 04:01 | +10 | SOL | UP | 0.60 | 0.70 | 0.68 |
| 12-17 04:01 | +5 | SOL | UP | 0.60 | 0.67 | 0.37 |
| 12-17 04:01 | +10 stop | NEAR | UP | 0.70 | 0.80 | 0.73 |
| 12-17 04:01 | +20 | NEAR | UP | 0.70 | open |  |
| 12-17 04:01 | +15 | NEAR | UP | 0.70 | 0.87 | 1.47 |
| 12-17 04:01 | +10 | NEAR | UP | 0.70 | 0.80 | 0.73 |
| 12-17 04:01 | +5 | NEAR | UP | 0.70 | 0.76 | 0.32 |
| 12-17 04:01 | +10 stop | BTC | UP | 0.58 | 0.68 | 0.66 |
