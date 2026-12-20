# Range-Scalp Bot

*Updated Sun Dec 20 05:37 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 92731 | 80892 | 11839 (241) | 8 | $-24877.80 | -4.3% |
| **+10¢** | 68761 | 54913 | 13848 (298) | 8 | $-23443.11 | -5.4% |
| **+15¢** | 57557 | 42657 | 14900 (381) | 8 | $-20978.89 | -5.8% |
| **+20¢** | 51196 | 35532 | 15664 (465) | 9 | $-18864.57 | -5.9% |
| **+10¢ (15¢ stop)** | 112132 | 111809 | 323 (194) | 3 | $-40570.47 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 05:36 | +10 stop | ZEC | UP | 0.59 | 0.70 | 0.78 |
| 12-20 05:36 | +10 stop | ETH | UP | 0.67 | open |  |
| 12-20 05:36 | +10 stop | SOL | UP | 0.60 | open |  |
| 12-20 05:36 | +10 stop | HYPE | DOWN | 0.68 | open |  |
| 12-20 05:36 | +15 | HYPE | DOWN | 0.68 | open |  |
| 12-20 05:36 | +10 | HYPE | DOWN | 0.68 | open |  |
| 12-20 05:36 | +5 | HYPE | DOWN | 0.68 | open |  |
| 12-20 05:33 | +10 stop | NEAR | DOWN | 0.58 | 0.35 | -2.63 |
| 12-20 05:32 | +10 stop | DOGE | UP | 0.56 | 0.66 | 0.68 |
| 12-20 05:32 | +10 stop | ETH | UP | 0.56 | 0.68 | 0.86 |
| 12-20 05:32 | +10 stop | ZEC | UP | 0.60 | 0.43 | -2.05 |
| 12-20 05:32 | +10 stop | XRP | UP | 0.58 | 0.68 | 0.67 |
| 12-20 05:32 | +20 | XRP | UP | 0.58 | open |  |
| 12-20 05:32 | +15 | XRP | UP | 0.58 | 0.73 | 1.20 |
| 12-20 05:32 | +10 | XRP | UP | 0.58 | 0.68 | 0.68 |
| 12-20 05:32 | +5 | XRP | UP | 0.57 | 0.63 | 0.25 |
| 12-20 05:31 | +10 stop | BTC | UP | 0.62 | 0.76 | 1.10 |
| 12-20 05:31 | +10 stop | SOL | DOWN | 0.57 | 0.36 | -2.45 |
| 12-20 05:31 | +10 stop | BNB | UP | 0.54 | 0.64 | 0.65 |
| 12-20 05:31 | +10 stop | ETH | DOWN | 0.70 | 0.47 | -2.63 |
| 12-20 05:31 | +20 | ETH | DOWN | 0.70 | open |  |
| 12-20 05:31 | +15 | ETH | DOWN | 0.70 | open |  |
| 12-20 05:31 | +10 | ETH | DOWN | 0.70 | open |  |
| 12-20 05:31 | +5 | ETH | DOWN | 0.70 | open |  |
| 12-20 05:31 | +10 stop | NEAR | DOWN | 0.69 | 0.50 | -2.23 |
| 12-20 05:31 | +20 | NEAR | DOWN | 0.69 | open |  |
| 12-20 05:31 | +15 | NEAR | DOWN | 0.69 | open |  |
| 12-20 05:31 | +10 | NEAR | DOWN | 0.69 | open |  |
| 12-20 05:31 | +5 | NEAR | DOWN | 0.69 | open |  |
| 12-20 05:31 | +10 stop | BNB | DOWN | 0.65 | 0.45 | -2.37 |
| 12-20 05:31 | +20 | BNB | DOWN | 0.65 | open |  |
| 12-20 05:31 | +15 | BNB | DOWN | 0.65 | open |  |
| 12-20 05:31 | +10 | BNB | DOWN | 0.65 | open |  |
| 12-20 05:31 | +5 | BNB | DOWN | 0.65 | open |  |
| 12-20 05:31 | +10 stop | DOGE | DOWN | 0.65 | 0.49 | -1.94 |
| 12-20 05:31 | +20 | DOGE | DOWN | 0.65 | open |  |
| 12-20 05:31 | +15 | DOGE | DOWN | 0.65 | open |  |
| 12-20 05:31 | +10 | DOGE | DOWN | 0.65 | open |  |
| 12-20 05:31 | +5 | DOGE | DOWN | 0.65 | open |  |
| 12-20 05:31 | +10 stop | BTC | DOWN | 0.67 | 0.41 | -2.93 |
