# Range-Scalp Bot

*Updated Wed Dec 16 18:28 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 87490 | 76292 | 11198 (224) | 8 | $-23681.40 | -4.3% |
| **+10¢** | 64945 | 51857 | 13088 (278) | 8 | $-22254.55 | -5.5% |
| **+15¢** | 54358 | 40265 | 14093 (352) | 8 | $-20109.26 | -5.9% |
| **+20¢** | 48384 | 33557 | 14827 (432) | 8 | $-18169.57 | -6.0% |
| **+10¢ (15¢ stop)** | 105982 | 105682 | 300 (182) | 0 | $-38739.11 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-16 18:27 | +5 | DOGE | DOWN | 0.62 | open |  |
| 12-16 18:27 | +10 stop | DOGE | DOWN | 0.65 | 0.50 | -1.84 |
| 12-16 18:26 | +10 stop | XRP | UP | 0.58 | 0.92 | 3.21 |
| 12-16 18:25 | +10 stop | BNB | UP | 0.66 | 0.51 | -1.84 |
| 12-16 18:25 | +10 stop | ZEC | DOWN | 0.59 | 0.77 | 1.50 |
| 12-16 18:24 | +10 stop | BTC | UP | 0.54 | 0.69 | 1.17 |
| 12-16 18:23 | +10 stop | ZEC | UP | 0.60 | 0.45 | -1.85 |
| 12-16 18:23 | +20 | ZEC | UP | 0.60 | open |  |
| 12-16 18:23 | +15 | ZEC | UP | 0.60 | open |  |
| 12-16 18:23 | +10 | ZEC | UP | 0.60 | open |  |
| 12-16 18:23 | +5 | ZEC | UP | 0.60 | open |  |
| 12-16 18:23 | +10 stop | BNB | UP | 0.63 | 0.78 | 1.20 |
| 12-16 18:22 | +10 stop | BTC | UP | 0.65 | 0.78 | 1.01 |
| 12-16 18:22 | +10 stop | SOL | UP | 0.67 | 0.80 | 0.98 |
| 12-16 18:21 | +5 | HYPE | DOWN | 0.53 | open |  |
| 12-16 18:21 | +10 stop | NEAR | UP | 0.62 | 0.45 | -2.05 |
| 12-16 18:21 | +10 stop | HYPE | DOWN | 0.55 | 0.25 | -3.32 |
| 12-16 18:21 | +20 | HYPE | DOWN | 0.55 | open |  |
| 12-16 18:21 | +15 | HYPE | DOWN | 0.55 | open |  |
| 12-16 18:21 | +10 | HYPE | DOWN | 0.54 | open |  |
| 12-16 18:21 | +5 | HYPE | DOWN | 0.56 | 0.61 | 0.15 |
| 12-16 18:20 | +5 | BNB | DOWN | 0.57 | open |  |
| 12-16 18:20 | +10 stop | ETH | UP | 0.62 | 0.77 | 1.20 |
| 12-16 18:20 | +5 | BNB | DOWN | 0.63 | 0.68 | 0.17 |
| 12-16 18:20 | +10 stop | NEAR | DOWN | 0.67 | 0.44 | -2.64 |
| 12-16 18:20 | +20 | NEAR | DOWN | 0.67 | 0.87 | 1.76 |
| 12-16 18:20 | +15 | NEAR | DOWN | 0.67 | 0.85 | 1.55 |
| 12-16 18:20 | +10 | NEAR | DOWN | 0.67 | 0.81 | 1.13 |
| 12-16 18:20 | +5 | NEAR | DOWN | 0.67 | 0.75 | 0.50 |
| 12-16 18:20 | +15 | ZEC | UP | 0.70 | 0.87 | 1.47 |
| 12-16 18:20 | +5 | ZEC | UP | 0.69 | 0.75 | 0.31 |
| 12-16 18:19 | +10 stop | ZEC | UP | 0.66 | 0.78 | 0.91 |
| 12-16 18:19 | +10 | ZEC | UP | 0.66 | 0.78 | 0.91 |
| 12-16 18:19 | +10 stop | BTC | DOWN | 0.64 | 0.49 | -1.85 |
| 12-16 18:19 | +10 | BTC | DOWN | 0.65 | open |  |
| 12-16 18:19 | +5 | BTC | DOWN | 0.65 | open |  |
| 12-16 18:18 | +5 | DOGE | DOWN | 0.57 | 0.62 | 0.16 |
| 12-16 18:18 | +10 stop | XRP | UP | 0.38 | 0.54 | 1.25 |
| 12-16 18:17 | +5 | ZEC | UP | 0.59 | 0.66 | 0.37 |
| 12-16 18:16 | +5 | NEAR | DOWN | 0.64 | 0.69 | 0.19 |
