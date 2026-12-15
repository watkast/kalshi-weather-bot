# Range-Scalp Bot

*Updated Tue Dec 15 08:13 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 86517 | 75456 | 11061 (217) | 1 | $-23400.06 | -4.3% |
| **+10¢** | 64243 | 51306 | 12937 (271) | 1 | $-22019.44 | -5.5% |
| **+15¢** | 53770 | 39837 | 13933 (343) | 2 | $-19919.02 | -5.9% |
| **+20¢** | 47844 | 33182 | 14662 (422) | 2 | $-18049.09 | -6.0% |
| **+10¢ (15¢ stop)** | 104891 | 104603 | 288 (175) | 1 | $-38340.70 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-15 08:13 | +10 stop | SOL | DOWN | 0.64 | open |  |
| 12-15 08:13 | +15 | SOL | DOWN | 0.67 | open |  |
| 12-15 08:13 | +10 | SOL | DOWN | 0.60 | 0.70 | 0.68 |
| 12-15 08:13 | +5 | SOL | DOWN | 0.59 | 0.70 | 0.78 |
| 12-15 08:12 | +10 stop | NEAR | UP | 0.62 | 0.37 | -2.84 |
| 12-15 08:10 | +10 stop | HYPE | DOWN | 0.60 | 0.76 | 1.31 |
| 12-15 08:10 | +20 | HYPE | DOWN | 0.60 | 0.86 | 2.35 |
| 12-15 08:10 | +15 | HYPE | DOWN | 0.60 | 0.76 | 1.31 |
| 12-15 08:10 | +10 | HYPE | DOWN | 0.60 | 0.76 | 1.29 |
| 12-15 08:10 | +5 | HYPE | DOWN | 0.61 | 0.76 | 1.22 |
| 12-15 08:09 | +5 | SOL | DOWN | 0.65 | 0.70 | 0.19 |
| 12-15 08:08 | +10 stop | NEAR | DOWN | 0.66 | 0.33 | -3.62 |
| 12-15 08:08 | +20 | NEAR | DOWN | 0.66 | 0.86 | 1.75 |
| 12-15 08:08 | +15 | NEAR | DOWN | 0.66 | 0.86 | 1.75 |
| 12-15 08:08 | +10 | NEAR | DOWN | 0.66 | 0.86 | 1.75 |
| 12-15 08:08 | +5 | NEAR | DOWN | 0.66 | 0.86 | 1.75 |
| 12-15 08:08 | +10 stop | DOGE | UP | 0.68 | 0.81 | 1.03 |
| 12-15 08:07 | +10 stop | BTC | DOWN | 0.69 | 0.80 | 0.83 |
| 12-15 08:07 | +10 stop | NEAR | DOWN | 0.63 | 0.76 | 1.00 |
| 12-15 08:07 | +10 | NEAR | DOWN | 0.63 | 0.76 | 1.00 |
| 12-15 08:06 | +5 | HYPE | DOWN | 0.63 | 0.74 | 0.79 |
| 12-15 08:06 | +5 | NEAR | DOWN | 0.61 | 0.70 | 0.58 |
| 12-15 08:06 | +10 stop | DOGE | UP | 0.61 | 0.45 | -1.95 |
| 12-15 08:05 | +10 stop | BTC | UP | 0.56 | 0.39 | -2.05 |
| 12-15 08:05 | +10 stop | BNB | DOWN | 0.67 | 0.80 | 1.02 |
| 12-15 08:05 | +20 | BNB | DOWN | 0.66 | 0.88 | 1.96 |
| 12-15 08:05 | +15 | BNB | DOWN | 0.66 | 0.84 | 1.54 |
| 12-15 08:05 | +10 | BNB | DOWN | 0.66 | 0.80 | 1.12 |
| 12-15 08:05 | +5 | BNB | DOWN | 0.66 | 0.73 | 0.40 |
| 12-15 08:05 | +10 stop | XRP | DOWN | 0.67 | 0.78 | 0.81 |
| 12-15 08:05 | +20 | XRP | DOWN | 0.67 | 0.87 | 1.76 |
| 12-15 08:05 | +15 | XRP | DOWN | 0.67 | 0.87 | 1.76 |
| 12-15 08:05 | +10 | XRP | DOWN | 0.67 | 0.78 | 0.81 |
| 12-15 08:05 | +5 | XRP | DOWN | 0.67 | 0.72 | 0.19 |
| 12-15 08:05 | +10 stop | HYPE | DOWN | 0.57 | 0.67 | 0.66 |
| 12-15 08:05 | +20 | HYPE | DOWN | 0.57 | 0.77 | 1.69 |
| 12-15 08:05 | +15 | HYPE | DOWN | 0.57 | 0.74 | 1.38 |
| 12-15 08:05 | +10 | HYPE | DOWN | 0.57 | 0.67 | 0.66 |
| 12-15 08:05 | +5 | HYPE | DOWN | 0.57 | 0.65 | 0.46 |
| 12-15 08:05 | +10 stop | SOL | DOWN | 0.64 | 0.77 | 1.00 |
