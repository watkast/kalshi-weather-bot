# Range-Scalp Bot

*Updated Thu Dec 24 10:19 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 98515 | 85961 | 12554 (253) | 0 | $-26368.85 | -4.3% |
| **+10¢** | 72906 | 58202 | 14704 (309) | 0 | $-25055.80 | -5.5% |
| **+15¢** | 61041 | 45230 | 15811 (393) | 0 | $-22386.33 | -5.8% |
| **+20¢** | 54276 | 37643 | 16633 (487) | 0 | $-20174.64 | -5.9% |
| **+10¢ (15¢ stop)** | 118793 | 118450 | 343 (203) | 0 | $-42676.43 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-24 10:16 | +10 stop | BTC | DOWN | 0.66 | 0.86 | 1.75 |
| 12-24 10:16 | +20 | BTC | DOWN | 0.66 | 0.86 | 1.75 |
| 12-24 10:16 | +15 | BTC | DOWN | 0.66 | 0.86 | 1.75 |
| 12-24 10:16 | +10 | BTC | DOWN | 0.66 | 0.86 | 1.75 |
| 12-24 10:16 | +5 | BTC | DOWN | 0.66 | 0.72 | 0.29 |
| 12-24 10:16 | +10 stop | DOGE | DOWN | 0.56 | 0.75 | 1.58 |
| 12-24 10:16 | +20 | DOGE | DOWN | 0.56 | 0.85 | 2.63 |
| 12-24 10:16 | +15 | DOGE | DOWN | 0.56 | 0.75 | 1.58 |
| 12-24 10:16 | +10 | DOGE | DOWN | 0.56 | 0.75 | 1.58 |
| 12-24 10:16 | +5 | DOGE | DOWN | 0.56 | 0.75 | 1.58 |
| 12-24 10:10 | +10 stop | BTC | DOWN | 0.55 | 0.32 | -2.64 |
| 12-24 10:10 | +10 | BTC | DOWN | 0.55 | yes | -5.68 |
| 12-24 10:10 | +5 | BTC | DOWN | 0.55 | yes | -5.68 |
| 12-24 10:10 | +10 stop | SOL | UP | 0.67 | 0.81 | 1.13 |
| 12-24 10:10 | +20 | SOL | UP | 0.67 | 0.94 | 2.53 |
| 12-24 10:10 | +15 | SOL | UP | 0.67 | 0.86 | 1.65 |
| 12-24 10:10 | +10 | SOL | UP | 0.67 | 0.81 | 1.13 |
| 12-24 10:10 | +5 | SOL | UP | 0.67 | 0.81 | 1.13 |
| 12-24 10:08 | +10 stop | BNB | DOWN | 0.71 | 0.81 | 0.74 |
| 12-24 10:08 | +10 | BNB | DOWN | 0.71 | 0.81 | 0.74 |
| 12-24 10:08 | +5 | BNB | DOWN | 0.71 | 0.81 | 0.74 |
| 12-24 10:08 | +10 stop | ETH | DOWN | 0.69 | 0.87 | 1.57 |
| 12-24 10:08 | +20 | ETH | DOWN | 0.69 | 0.89 | 1.78 |
| 12-24 10:07 | +10 stop | HYPE | DOWN | 0.61 | 0.77 | 1.30 |
| 12-24 10:07 | +10 | HYPE | DOWN | 0.64 | 0.77 | 1.00 |
| 12-24 10:07 | +5 | HYPE | DOWN | 0.65 | 0.70 | 0.19 |
| 12-24 10:07 | +10 stop | XRP | UP | 0.66 | 0.84 | 1.54 |
| 12-24 10:07 | +20 | XRP | UP | 0.66 | 0.88 | 1.96 |
| 12-24 10:07 | +15 | XRP | UP | 0.66 | 0.84 | 1.54 |
| 12-24 10:07 | +10 | XRP | UP | 0.66 | 0.84 | 1.54 |
| 12-24 10:07 | +5 | XRP | UP | 0.66 | 0.75 | 0.60 |
| 12-24 10:07 | +15 | ETH | DOWN | 0.71 | 0.87 | 1.37 |
| 12-24 10:07 | +10 | ETH | DOWN | 0.71 | 0.87 | 1.37 |
| 12-24 10:07 | +5 | ETH | DOWN | 0.71 | 0.87 | 1.37 |
| 12-24 10:07 | +5 | BTC | DOWN | 0.62 | 0.72 | 0.68 |
| 12-24 10:07 | +10 stop | BTC | DOWN | 0.62 | 0.72 | 0.68 |
| 12-24 10:06 | +5 | ETH | DOWN | 0.61 | 0.69 | 0.48 |
| 12-24 10:06 | +10 stop | BTC | UP | 0.51 | 0.61 | 0.65 |
| 12-24 10:06 | +10 stop | DOGE | UP | 0.66 | 0.76 | 0.71 |
| 12-24 10:06 | +10 stop | ETH | DOWN | 0.61 | 0.71 | 0.68 |
