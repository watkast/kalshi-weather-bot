# Range-Scalp Bot

*Updated Mon Dec 07 17:14 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 81792 | 71329 | 10463 (194) | 7 | $-22224.15 | -4.3% |
| **+10¢** | 60784 | 48539 | 12245 (242) | 8 | $-21048.99 | -5.5% |
| **+15¢** | 50914 | 37740 | 13174 (306) | 9 | $-18928.66 | -5.9% |
| **+20¢** | 45312 | 31450 | 13862 (381) | 9 | $-17148.19 | -6.0% |
| **+10¢ (15¢ stop)** | 99365 | 99103 | 262 (156) | 0 | $-36676.99 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-07 17:11 | +10 stop | BTC | UP | 0.51 | 0.21 | -3.30 |
| 12-07 17:10 | +10 stop | BTC | UP | 0.69 | 0.54 | -1.83 |
| 12-07 17:07 | +10 stop | BNB | UP | 0.62 | 0.76 | 1.10 |
| 12-07 17:07 | +5 | BNB | UP | 0.58 | 0.76 | 1.49 |
| 12-07 17:07 | +10 stop | BTC | DOWN | 0.58 | 0.30 | -3.13 |
| 12-07 17:07 | +10 | BTC | DOWN | 0.58 | 0.78 | 1.69 |
| 12-07 17:07 | +5 | BTC | DOWN | 0.60 | 0.78 | 1.50 |
| 12-07 17:07 | +10 stop | ETH | UP | 0.71 | 0.83 | 0.95 |
| 12-07 17:07 | +5 | BNB | DOWN | 0.44 | 0.52 | 0.44 |
| 12-07 17:06 | +10 stop | XRP | UP | 0.62 | 0.81 | 1.62 |
| 12-07 17:06 | +10 stop | SOL | UP | 0.68 | 0.78 | 0.72 |
| 12-07 17:06 | +10 stop | DOGE | UP | 0.69 | 0.79 | 0.73 |
| 12-07 17:06 | +5 | ETH | DOWN | 0.58 | open |  |
| 12-07 17:06 | +10 stop | BNB | DOWN | 0.64 | 0.41 | -2.64 |
| 12-07 17:06 | +10 | BNB | DOWN | 0.64 | open |  |
| 12-07 17:06 | +5 | BNB | DOWN | 0.63 | 0.68 | 0.17 |
| 12-07 17:06 | +5 | HYPE | DOWN | 0.65 | open |  |
| 12-07 17:05 | +5 | HYPE | DOWN | 0.55 | 0.63 | 0.45 |
| 12-07 17:05 | +10 stop | SOL | DOWN | 0.57 | 0.39 | -2.15 |
| 12-07 17:05 | +20 | SOL | DOWN | 0.57 | open |  |
| 12-07 17:05 | +15 | SOL | DOWN | 0.57 | open |  |
| 12-07 17:05 | +10 | SOL | DOWN | 0.57 | open |  |
| 12-07 17:05 | +5 | SOL | DOWN | 0.57 | open |  |
| 12-07 17:04 | +10 stop | NEAR | UP | 0.69 | 0.85 | 1.36 |
| 12-07 17:04 | +10 stop | ZEC | UP | 0.56 | 0.76 | 1.69 |
| 12-07 17:03 | +10 stop | BTC | DOWN | 0.71 | 0.81 | 0.74 |
| 12-07 17:03 | +20 | BTC | DOWN | 0.71 | open |  |
| 12-07 17:03 | +15 | BTC | DOWN | 0.71 | open |  |
| 12-07 17:03 | +10 | BTC | DOWN | 0.71 | 0.81 | 0.74 |
| 12-07 17:03 | +5 | BTC | DOWN | 0.71 | 0.81 | 0.74 |
| 12-07 17:03 | +10 stop | BNB | DOWN | 0.66 | 0.77 | 0.81 |
| 12-07 17:03 | +20 | BNB | DOWN | 0.66 | open |  |
| 12-07 17:03 | +15 | BNB | DOWN | 0.66 | open |  |
| 12-07 17:03 | +10 | BNB | DOWN | 0.66 | 0.77 | 0.81 |
| 12-07 17:03 | +5 | BNB | DOWN | 0.66 | 0.74 | 0.50 |
| 12-07 17:03 | +10 stop | DOGE | DOWN | 0.67 | 0.52 | -1.84 |
| 12-07 17:03 | +10 | DOGE | DOWN | 0.67 | open |  |
| 12-07 17:03 | +5 | DOGE | DOWN | 0.68 | open |  |
| 12-07 17:03 | +10 stop | ETH | DOWN | 0.62 | 0.35 | -3.03 |
| 12-07 17:03 | +20 | ETH | DOWN | 0.62 | open |  |
