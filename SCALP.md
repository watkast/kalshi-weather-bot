# Range-Scalp Bot

*Updated Tue Dec 29 04:41 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 105255 | 91830 | 13425 (277) | 6 | $-28240.99 | -4.3% |
| **+10¢** | 77803 | 62069 | 15734 (343) | 6 | $-26945.08 | -5.5% |
| **+15¢** | 65073 | 48165 | 16908 (427) | 6 | $-24127.10 | -5.9% |
| **+20¢** | 57921 | 40135 | 17786 (528) | 6 | $-21691.82 | -6.0% |
| **+10¢ (15¢ stop)** | 126650 | 126276 | 374 (222) | 0 | $-44804.31 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-29 04:39 | +10 stop | SOL | DOWN | 0.55 | 0.28 | -3.03 |
| 12-29 04:38 | +10 stop | SOL | UP | 0.54 | 0.37 | -2.05 |
| 12-29 04:37 | +10 stop | NEAR | DOWN | 0.64 | 0.75 | 0.79 |
| 12-29 04:37 | +10 stop | SOL | DOWN | 0.56 | 0.41 | -1.85 |
| 12-29 04:37 | +10 stop | ETH | DOWN | 0.67 | 0.78 | 0.81 |
| 12-29 04:36 | +10 stop | ZEC | UP | 0.54 | 0.65 | 0.76 |
| 12-29 04:36 | +10 | ZEC | UP | 0.55 | 0.65 | 0.66 |
| 12-29 04:36 | +5 | ZEC | UP | 0.55 | 0.65 | 0.66 |
| 12-29 04:35 | +5 | BNB | DOWN | 0.66 | 0.72 | 0.29 |
| 12-29 04:35 | +10 stop | SOL | UP | 0.62 | 0.46 | -1.93 |
| 12-29 04:35 | +10 stop | BNB | DOWN | 0.65 | 0.78 | 1.01 |
| 12-29 04:35 | +10 | BNB | DOWN | 0.65 | 0.78 | 1.01 |
| 12-29 04:35 | +10 stop | XRP | DOWN | 0.56 | 0.67 | 0.76 |
| 12-29 04:35 | +5 | BNB | DOWN | 0.63 | 0.68 | 0.17 |
| 12-29 04:35 | +10 stop | ETH | UP | 0.64 | 0.45 | -2.25 |
| 12-29 04:35 | +20 | ETH | UP | 0.64 | open |  |
| 12-29 04:35 | +15 | ETH | UP | 0.64 | open |  |
| 12-29 04:35 | +10 | ETH | UP | 0.64 | open |  |
| 12-29 04:35 | +5 | ETH | UP | 0.64 | open |  |
| 12-29 04:34 | +10 stop | HYPE | DOWN | 0.65 | 0.80 | 1.22 |
| 12-29 04:34 | +10 stop | BTC | DOWN | 0.64 | 0.77 | 1.00 |
| 12-29 04:34 | +10 stop | DOGE | DOWN | 0.70 | 0.83 | 1.05 |
| 12-29 04:33 | +10 stop | XRP | UP | 0.55 | 0.37 | -2.15 |
| 12-29 04:33 | +10 stop | SOL | UP | 0.68 | 0.48 | -2.34 |
| 12-29 04:33 | +20 | SOL | UP | 0.67 | open |  |
| 12-29 04:33 | +15 | SOL | UP | 0.67 | open |  |
| 12-29 04:33 | +10 | SOL | UP | 0.67 | open |  |
| 12-29 04:33 | +5 | SOL | UP | 0.67 | open |  |
| 12-29 04:32 | +10 stop | BTC | UP | 0.63 | 0.46 | -2.05 |
| 12-29 04:32 | +20 | BTC | UP | 0.63 | open |  |
| 12-29 04:32 | +15 | BTC | UP | 0.63 | open |  |
| 12-29 04:32 | +10 | BTC | UP | 0.64 | open |  |
| 12-29 04:32 | +5 | BTC | UP | 0.64 | open |  |
| 12-29 04:32 | +10 stop | XRP | UP | 0.68 | 0.51 | -2.04 |
| 12-29 04:32 | +20 | XRP | UP | 0.68 | open |  |
| 12-29 04:32 | +15 | XRP | UP | 0.68 | open |  |
| 12-29 04:32 | +10 | XRP | UP | 0.68 | open |  |
| 12-29 04:32 | +5 | XRP | UP | 0.68 | open |  |
| 12-29 04:32 | +10 stop | HYPE | UP | 0.57 | 0.41 | -1.95 |
| 12-29 04:32 | +10 stop | DOGE | UP | 0.65 | 0.49 | -1.94 |
