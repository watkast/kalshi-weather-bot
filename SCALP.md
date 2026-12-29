# Range-Scalp Bot

*Updated Tue Dec 29 06:13 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 105356 | 91911 | 13445 (277) | 1 | $-28324.46 | -4.3% |
| **+10¢** | 77878 | 62122 | 15756 (343) | 2 | $-27023.11 | -5.5% |
| **+15¢** | 65138 | 48207 | 16931 (427) | 2 | $-24204.23 | -5.9% |
| **+20¢** | 57979 | 40169 | 17810 (528) | 2 | $-21767.52 | -6.0% |
| **+10¢ (15¢ stop)** | 126792 | 126418 | 374 (222) | 0 | $-44894.76 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-29 06:12 | +10 stop | BTC | DOWN | 0.51 | 0.25 | -2.92 |
| 12-29 06:11 | +10 stop | BTC | DOWN | 0.50 | 0.61 | 0.75 |
| 12-29 06:09 | +10 stop | BTC | DOWN | 0.58 | 0.69 | 0.77 |
| 12-29 06:08 | +10 stop | ETH | DOWN | 0.69 | 0.91 | 1.98 |
| 12-29 06:06 | +10 stop | DOGE | UP | 0.62 | 0.80 | 1.51 |
| 12-29 06:06 | +15 | DOGE | UP | 0.62 | 0.80 | 1.51 |
| 12-29 06:06 | +10 stop | ETH | UP | 0.63 | 0.48 | -1.85 |
| 12-29 06:05 | +10 stop | HYPE | UP | 0.70 | 0.81 | 0.84 |
| 12-29 06:05 | +10 stop | ETH | DOWN | 0.63 | 0.47 | -1.95 |
| 12-29 06:05 | +10 stop | HYPE | DOWN | 0.57 | 0.40 | -2.05 |
| 12-29 06:04 | +20 | NEAR | UP | 0.68 | 0.91 | 2.12 |
| 12-29 06:04 | +15 | NEAR | UP | 0.68 | 0.86 | 1.55 |
| 12-29 06:04 | +5 | NEAR | UP | 0.68 | 0.80 | 0.92 |
| 12-29 06:04 | +10 | DOGE | UP | 0.70 | 0.80 | 0.74 |
| 12-29 06:03 | +10 stop | DOGE | UP | 0.71 | 0.51 | -2.33 |
| 12-29 06:03 | +5 | DOGE | UP | 0.71 | 0.80 | 0.63 |
| 12-29 06:03 | +10 stop | ETH | UP | 0.68 | 0.49 | -2.24 |
| 12-29 06:03 | +10 stop | HYPE | UP | 0.65 | 0.47 | -2.14 |
| 12-29 06:03 | +5 | HYPE | UP | 0.66 | 0.71 | 0.19 |
| 12-29 06:03 | +10 stop | SOL | UP | 0.65 | 0.50 | -1.84 |
| 12-29 06:03 | +10 stop | NEAR | UP | 0.70 | 0.80 | 0.73 |
| 12-29 06:03 | +10 | NEAR | UP | 0.70 | 0.80 | 0.73 |
| 12-29 06:03 | +5 | NEAR | UP | 0.70 | 0.75 | 0.21 |
| 12-29 06:03 | +10 stop | BNB | UP | 0.68 | 0.79 | 0.82 |
| 12-29 06:02 | +10 stop | BTC | DOWN | 0.51 | 0.62 | 0.75 |
| 12-29 06:02 | +10 stop | DOGE | DOWN | 0.56 | 0.35 | -2.44 |
| 12-29 06:02 | +10 stop | HYPE | DOWN | 0.60 | 0.43 | -2.05 |
| 12-29 06:02 | +20 | HYPE | DOWN | 0.60 | open |  |
| 12-29 06:02 | +15 | HYPE | DOWN | 0.60 | open |  |
| 12-29 06:02 | +10 | HYPE | DOWN | 0.60 | open |  |
| 12-29 06:02 | +5 | HYPE | DOWN | 0.60 | 0.67 | 0.37 |
| 12-29 06:02 | +10 stop | ETH | DOWN | 0.68 | 0.48 | -2.34 |
| 12-29 06:02 | +20 | ETH | DOWN | 0.68 | 0.91 | 2.07 |
| 12-29 06:02 | +15 | ETH | DOWN | 0.68 | 0.91 | 2.07 |
| 12-29 06:02 | +10 | ETH | DOWN | 0.68 | 0.91 | 2.07 |
| 12-29 06:02 | +5 | ETH | DOWN | 0.68 | 0.77 | 0.61 |
| 12-29 06:02 | +10 stop | SOL | DOWN | 0.69 | 0.54 | -1.83 |
| 12-29 06:02 | +20 | SOL | DOWN | 0.69 | open |  |
| 12-29 06:02 | +15 | SOL | DOWN | 0.69 | open |  |
| 12-29 06:02 | +10 | SOL | DOWN | 0.69 | open |  |
