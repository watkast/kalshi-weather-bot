# Range-Scalp Bot

*Updated Thu Dec 24 01:10 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 98060 | 85549 | 12511 (251) | 3 | $-26377.43 | -4.3% |
| **+10¢** | 72576 | 57932 | 14644 (307) | 4 | $-25019.20 | -5.5% |
| **+15¢** | 60758 | 45007 | 15751 (391) | 6 | $-22403.51 | -5.9% |
| **+20¢** | 54029 | 37461 | 16568 (485) | 7 | $-20182.88 | -6.0% |
| **+10¢ (15¢ stop)** | 118257 | 117914 | 343 (203) | 1 | $-42511.30 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-24 01:09 | +10 stop | NEAR | DOWN | 0.49 | 0.59 | 0.65 |
| 12-24 01:09 | +10 | NEAR | DOWN | 0.49 | 0.59 | 0.65 |
| 12-24 01:09 | +5 | NEAR | DOWN | 0.49 | 0.59 | 0.65 |
| 12-24 01:09 | +15 | HYPE | DOWN | 0.70 | 0.87 | 1.47 |
| 12-24 01:09 | +10 | HYPE | DOWN | 0.70 | 0.80 | 0.73 |
| 12-24 01:09 | +10 stop | BNB | UP | 0.66 | 0.50 | -1.94 |
| 12-24 01:09 | +10 | BNB | UP | 0.66 | open |  |
| 12-24 01:09 | +5 | BNB | UP | 0.66 | 0.72 | 0.29 |
| 12-24 01:08 | +10 stop | HYPE | DOWN | 0.67 | 0.79 | 0.92 |
| 12-24 01:08 | +5 | HYPE | DOWN | 0.67 | 0.79 | 0.92 |
| 12-24 01:08 | +10 stop | NEAR | DOWN | 0.50 | 0.60 | 0.66 |
| 12-24 01:08 | +15 | NEAR | DOWN | 0.50 | open |  |
| 12-24 01:08 | +10 | NEAR | DOWN | 0.49 | 0.60 | 0.75 |
| 12-24 01:08 | +5 | NEAR | DOWN | 0.49 | 0.60 | 0.75 |
| 12-24 01:07 | +10 stop | XRP | UP | 0.71 | open |  |
| 12-24 01:07 | +10 stop | HYPE | DOWN | 0.50 | 0.60 | 0.65 |
| 12-24 01:07 | +15 | HYPE | DOWN | 0.50 | 0.65 | 1.16 |
| 12-24 01:07 | +10 | HYPE | DOWN | 0.53 | 0.65 | 0.86 |
| 12-24 01:07 | +5 | HYPE | DOWN | 0.53 | 0.60 | 0.35 |
| 12-24 01:06 | +10 stop | BNB | UP | 0.65 | 0.76 | 0.81 |
| 12-24 01:06 | +10 | BNB | UP | 0.65 | 0.76 | 0.81 |
| 12-24 01:06 | +5 | BNB | UP | 0.65 | 0.70 | 0.19 |
| 12-24 01:05 | +5 | BTC | DOWN | 0.61 | open |  |
| 12-24 01:05 | +5 | XRP | DOWN | 0.68 | open |  |
| 12-24 01:03 | +5 | DOGE | DOWN | 0.71 | open |  |
| 12-24 01:03 | +5 | SOL | DOWN | 0.69 | 0.74 | 0.21 |
| 12-24 01:02 | +10 stop | HYPE | DOWN | 0.63 | 0.79 | 1.31 |
| 12-24 01:02 | +20 | HYPE | DOWN | 0.63 | 0.87 | 2.15 |
| 12-24 01:02 | +15 | HYPE | DOWN | 0.63 | 0.79 | 1.31 |
| 12-24 01:02 | +10 | HYPE | DOWN | 0.62 | 0.79 | 1.39 |
| 12-24 01:02 | +5 | HYPE | DOWN | 0.63 | 0.68 | 0.17 |
| 12-24 01:02 | +10 stop | BNB | DOWN | 0.69 | 0.82 | 1.06 |
| 12-24 01:02 | +20 | BNB | DOWN | 0.69 | open |  |
| 12-24 01:02 | +15 | BNB | DOWN | 0.69 | open |  |
| 12-24 01:02 | +10 | BNB | DOWN | 0.69 | 0.82 | 1.06 |
| 12-24 01:02 | +5 | BNB | DOWN | 0.68 | 0.73 | 0.20 |
| 12-24 01:02 | +10 stop | ETH | DOWN | 0.71 | 0.84 | 1.05 |
| 12-24 01:02 | +20 | ETH | DOWN | 0.71 | open |  |
| 12-24 01:02 | +15 | ETH | DOWN | 0.71 | open |  |
| 12-24 01:02 | +10 | ETH | DOWN | 0.71 | 0.84 | 1.05 |
