# Range-Scalp Bot

*Updated Sat Dec 05 16:23 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 79563 | 69395 | 10168 (183) | 5 | $-21609.81 | -4.3% |
| **+10¢** | 59164 | 47259 | 11905 (229) | 5 | $-20464.80 | -5.5% |
| **+15¢** | 49553 | 36739 | 12814 (290) | 7 | $-18421.09 | -5.9% |
| **+20¢** | 44110 | 30625 | 13485 (364) | 8 | $-16682.61 | -6.0% |
| **+10¢ (15¢ stop)** | 96718 | 96476 | 242 (145) | 3 | $-35802.79 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-05 16:22 | +10 stop | ZEC | DOWN | 0.63 | open |  |
| 12-05 16:22 | +5 | ZEC | DOWN | 0.64 | open |  |
| 12-05 16:22 | +10 stop | BNB | UP | 0.54 | 0.66 | 0.91 |
| 12-05 16:22 | +10 | BNB | UP | 0.57 | 0.68 | 0.71 |
| 12-05 16:21 | +10 stop | HYPE | UP | 0.65 | open |  |
| 12-05 16:21 | +5 | XRP | UP | 0.71 | open |  |
| 12-05 16:20 | +10 stop | ZEC | DOWN | 0.58 | 0.68 | 0.66 |
| 12-05 16:20 | +20 | ZEC | DOWN | 0.59 | open |  |
| 12-05 16:20 | +15 | ZEC | DOWN | 0.59 | open |  |
| 12-05 16:20 | +10 | ZEC | DOWN | 0.59 | open |  |
| 12-05 16:20 | +5 | ZEC | DOWN | 0.60 | 0.68 | 0.47 |
| 12-05 16:20 | +20 | ETH | UP | 0.71 | open |  |
| 12-05 16:20 | +15 | ETH | UP | 0.71 | open |  |
| 12-05 16:20 | +10 | ETH | UP | 0.71 | open |  |
| 12-05 16:20 | +5 | ETH | UP | 0.71 | 0.78 | 0.42 |
| 12-05 16:20 | +10 stop | DOGE | UP | 0.68 | 0.79 | 0.82 |
| 12-05 16:20 | +20 | DOGE | UP | 0.69 | open |  |
| 12-05 16:20 | +15 | DOGE | UP | 0.69 | open |  |
| 12-05 16:20 | +10 | DOGE | UP | 0.69 | 0.79 | 0.73 |
| 12-05 16:20 | +5 | DOGE | UP | 0.69 | 0.79 | 0.73 |
| 12-05 16:20 | +10 stop | HYPE | DOWN | 0.59 | 0.44 | -1.85 |
| 12-05 16:20 | +15 | HYPE | DOWN | 0.61 | open |  |
| 12-05 16:20 | +10 | HYPE | DOWN | 0.61 | open |  |
| 12-05 16:20 | +10 stop | XRP | UP | 0.64 | 0.74 | 0.69 |
| 12-05 16:20 | +15 | XRP | UP | 0.64 | open |  |
| 12-05 16:20 | +10 | XRP | UP | 0.65 | open |  |
| 12-05 16:20 | +5 | XRP | UP | 0.65 | 0.73 | 0.50 |
| 12-05 16:20 | +10 stop | SOL | UP | 0.63 | 0.73 | 0.70 |
| 12-05 16:20 | +10 | SOL | UP | 0.63 | 0.73 | 0.70 |
| 12-05 16:20 | +5 | SOL | UP | 0.62 | 0.72 | 0.68 |
| 12-05 16:19 | +10 stop | BNB | UP | 0.56 | 0.68 | 0.86 |
| 12-05 16:19 | +10 | BNB | UP | 0.56 | 0.68 | 0.86 |
| 12-05 16:19 | +10 stop | NEAR | UP | 0.51 | open |  |
| 12-05 16:18 | +10 stop | BNB | DOWN | 0.63 | 0.24 | -4.20 |
| 12-05 16:18 | +5 | BNB | DOWN | 0.62 | open |  |
| 12-05 16:18 | +5 | HYPE | DOWN | 0.67 | open |  |
| 12-05 16:17 | +10 stop | XRP | UP | 0.61 | 0.80 | 1.61 |
| 12-05 16:17 | +20 | XRP | UP | 0.62 | open |  |
| 12-05 16:17 | +15 | XRP | UP | 0.61 | 0.80 | 1.61 |
| 12-05 16:17 | +10 | XRP | UP | 0.62 | 0.80 | 1.51 |
