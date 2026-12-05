# Range-Scalp Bot

*Updated Sat Dec 05 05:35 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 79391 | 69247 | 10144 (182) | 1 | $-21539.59 | -4.3% |
| **+10¢** | 59030 | 47156 | 11874 (228) | 1 | $-20384.78 | -5.5% |
| **+15¢** | 49443 | 36661 | 12782 (289) | 1 | $-18350.43 | -5.9% |
| **+20¢** | 44007 | 30554 | 13453 (363) | 1 | $-16631.30 | -6.0% |
| **+10¢ (15¢ stop)** | 96494 | 96253 | 241 (144) | 1 | $-35724.28 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-05 05:34 | +10 stop | SOL | DOWN | 0.65 | open |  |
| 12-05 05:34 | +20 | SOL | DOWN | 0.65 | open |  |
| 12-05 05:34 | +15 | SOL | DOWN | 0.65 | open |  |
| 12-05 05:34 | +10 | SOL | DOWN | 0.65 | open |  |
| 12-05 05:34 | +5 | SOL | DOWN | 0.65 | open |  |
| 12-05 05:30 | +10 stop | SOL | DOWN | 0.59 | 0.70 | 0.78 |
| 12-05 05:30 | +20 | SOL | DOWN | 0.59 | 0.80 | 1.81 |
| 12-05 05:30 | +15 | SOL | DOWN | 0.59 | 0.78 | 1.60 |
| 12-05 05:30 | +10 | SOL | DOWN | 0.59 | 0.70 | 0.78 |
| 12-05 05:30 | +5 | SOL | DOWN | 0.59 | 0.65 | 0.27 |
| 12-05 05:30 | +10 stop | HYPE | DOWN | 0.63 | 0.74 | 0.79 |
| 12-05 05:30 | +20 | HYPE | DOWN | 0.62 | 0.83 | 1.83 |
| 12-05 05:30 | +15 | HYPE | DOWN | 0.62 | 0.77 | 1.20 |
| 12-05 05:30 | +10 | HYPE | DOWN | 0.62 | 0.74 | 0.89 |
| 12-05 05:30 | +5 | HYPE | DOWN | 0.63 | 0.69 | 0.28 |
| 12-05 05:19 | +10 stop | BTC | UP | 0.67 | 0.77 | 0.71 |
| 12-05 05:18 | +5 | BNB | UP | 0.67 | 0.74 | 0.40 |
| 12-05 05:18 | +10 stop | HYPE | UP | 0.62 | 0.73 | 0.80 |
| 12-05 05:17 | +10 stop | ETH | UP | 0.59 | 0.76 | 1.40 |
| 12-05 05:17 | +10 stop | BNB | UP | 0.58 | 0.74 | 1.28 |
| 12-05 05:17 | +20 | BNB | UP | 0.58 | 0.79 | 1.80 |
| 12-05 05:17 | +15 | BNB | UP | 0.58 | 0.74 | 1.28 |
| 12-05 05:17 | +10 | BNB | UP | 0.58 | 0.74 | 1.28 |
| 12-05 05:17 | +5 | BNB | UP | 0.58 | 0.64 | 0.25 |
| 12-05 05:17 | +10 stop | SOL | UP | 0.67 | 0.78 | 0.81 |
| 12-05 05:17 | +20 | SOL | UP | 0.67 | 0.93 | 2.37 |
| 12-05 05:17 | +15 | SOL | UP | 0.67 | 0.83 | 1.34 |
| 12-05 05:17 | +10 | SOL | UP | 0.67 | 0.78 | 0.81 |
| 12-05 05:17 | +5 | SOL | UP | 0.67 | 0.75 | 0.50 |
| 12-05 05:17 | +10 stop | NEAR | UP | 0.63 | 0.74 | 0.79 |
| 12-05 05:17 | +20 | NEAR | UP | 0.63 | 0.83 | 1.73 |
| 12-05 05:17 | +15 | NEAR | UP | 0.63 | 0.83 | 1.73 |
| 12-05 05:17 | +10 | NEAR | UP | 0.63 | 0.74 | 0.79 |
| 12-05 05:17 | +5 | NEAR | UP | 0.63 | 0.74 | 0.79 |
| 12-05 05:16 | +10 stop | HYPE | DOWN | 0.60 | 0.43 | -2.05 |
| 12-05 05:16 | +20 | HYPE | DOWN | 0.60 | yes | -6.17 |
| 12-05 05:16 | +15 | HYPE | DOWN | 0.60 | yes | -6.17 |
| 12-05 05:16 | +10 | HYPE | DOWN | 0.61 | yes | -6.27 |
| 12-05 05:16 | +5 | HYPE | DOWN | 0.61 | yes | -6.27 |
| 12-05 05:16 | +10 stop | BTC | DOWN | 0.61 | 0.38 | -2.64 |
