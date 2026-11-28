# Range-Scalp Bot

*Updated Sat Nov 28 13:25 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 74743 | 65227 | 9516 (171) | 0 | $-19944.10 | -4.2% |
| **+10¢** | 55679 | 44564 | 11115 (217) | 1 | $-18563.19 | -5.3% |
| **+15¢** | 46615 | 34646 | 11969 (275) | 2 | $-16614.07 | -5.7% |
| **+20¢** | 41475 | 28872 | 12603 (343) | 3 | $-15021.86 | -5.8% |
| **+10¢ (15¢ stop)** | 90959 | 90739 | 220 (136) | 0 | $-33600.77 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-28 13:25 | +10 stop | NEAR | DOWN | 0.57 | 0.68 | 0.80 |
| 11-28 13:25 | +15 | NEAR | DOWN | 0.57 | open |  |
| 11-28 13:25 | +10 | NEAR | DOWN | 0.56 | 0.68 | 0.86 |
| 11-28 13:25 | +5 | NEAR | DOWN | 0.56 | 0.68 | 0.86 |
| 11-28 13:25 | +10 stop | HYPE | UP | 0.57 | 0.67 | 0.66 |
| 11-28 13:25 | +5 | HYPE | UP | 0.57 | 0.67 | 0.66 |
| 11-28 13:23 | +10 stop | ZEC | DOWN | 0.69 | 0.54 | -1.83 |
| 11-28 13:22 | +10 stop | ZEC | DOWN | 0.68 | 0.52 | -1.94 |
| 11-28 13:22 | +10 | ZEC | DOWN | 0.68 | 0.79 | 0.82 |
| 11-28 13:22 | +5 | ZEC | DOWN | 0.68 | 0.76 | 0.51 |
| 11-28 13:21 | +5 | NEAR | DOWN | 0.63 | 0.68 | 0.21 |
| 11-28 13:20 | +5 | NEAR | DOWN | 0.57 | 0.65 | 0.46 |
| 11-28 13:19 | +5 | HYPE | UP | 0.59 | 0.74 | 1.19 |
| 11-28 13:17 | +10 stop | HYPE | DOWN | 0.50 | 0.25 | -2.82 |
| 11-28 13:17 | +20 | HYPE | DOWN | 0.50 | open |  |
| 11-28 13:17 | +15 | HYPE | DOWN | 0.50 | open |  |
| 11-28 13:17 | +10 | HYPE | DOWN | 0.51 | open |  |
| 11-28 13:17 | +5 | HYPE | DOWN | 0.51 | 0.56 | 0.14 |
| 11-28 13:16 | +10 stop | NEAR | DOWN | 0.58 | 0.68 | 0.66 |
| 11-28 13:16 | +20 | NEAR | DOWN | 0.58 | open |  |
| 11-28 13:16 | +15 | NEAR | DOWN | 0.59 | 0.77 | 1.50 |
| 11-28 13:16 | +10 | NEAR | DOWN | 0.59 | 0.70 | 0.78 |
| 11-28 13:16 | +5 | NEAR | DOWN | 0.60 | 0.67 | 0.37 |
| 11-28 13:16 | +10 stop | ZEC | DOWN | 0.67 | 0.77 | 0.71 |
| 11-28 13:16 | +20 | ZEC | DOWN | 0.67 | open |  |
| 11-28 13:16 | +15 | ZEC | DOWN | 0.67 | 0.86 | 1.65 |
| 11-28 13:16 | +10 | ZEC | DOWN | 0.67 | 0.77 | 0.71 |
| 11-28 13:16 | +5 | ZEC | DOWN | 0.67 | 0.75 | 0.50 |
| 11-28 13:16 | +10 stop | SOL | DOWN | 0.64 | 0.74 | 0.69 |
| 11-28 13:16 | +20 | SOL | DOWN | 0.64 | 0.84 | 1.73 |
| 11-28 13:16 | +15 | SOL | DOWN | 0.64 | 0.82 | 1.52 |
| 11-28 13:16 | +10 | SOL | DOWN | 0.64 | 0.74 | 0.69 |
| 11-28 13:16 | +5 | SOL | DOWN | 0.64 | 0.69 | 0.18 |
| 11-28 13:16 | +10 stop | XRP | DOWN | 0.64 | 0.74 | 0.69 |
| 11-28 13:16 | +20 | XRP | DOWN | 0.64 | 0.87 | 2.05 |
| 11-28 13:16 | +15 | XRP | DOWN | 0.64 | 0.81 | 1.42 |
| 11-28 13:16 | +10 | XRP | DOWN | 0.64 | 0.74 | 0.69 |
| 11-28 13:16 | +5 | XRP | DOWN | 0.64 | 0.70 | 0.28 |
| 11-28 13:16 | +10 stop | BNB | DOWN | 0.65 | 0.76 | 0.81 |
| 11-28 13:16 | +20 | BNB | DOWN | 0.65 | 0.85 | 1.75 |
