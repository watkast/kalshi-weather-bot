# Range-Scalp Bot

*Updated Tue Dec 29 04:30 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 105248 | 91823 | 13425 (277) | 0 | $-28244.56 | -4.3% |
| **+10¢** | 77797 | 62063 | 15734 (343) | 0 | $-26951.45 | -5.5% |
| **+15¢** | 65069 | 48161 | 16908 (427) | 0 | $-24133.25 | -5.9% |
| **+20¢** | 57917 | 40131 | 17786 (528) | 0 | $-21699.43 | -6.0% |
| **+10¢ (15¢ stop)** | 126626 | 126252 | 374 (222) | 0 | $-44787.94 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-29 04:27 | +10 stop | HYPE | UP | 0.66 | 0.51 | -1.84 |
| 12-29 04:27 | +10 stop | DOGE | DOWN | 0.19 | 0.66 | 4.43 |
| 12-29 04:27 | +10 stop | NEAR | DOWN | 0.55 | 0.20 | -3.80 |
| 12-29 04:27 | +20 | NEAR | DOWN | 0.55 | yes | -5.68 |
| 12-29 04:27 | +15 | NEAR | DOWN | 0.54 | yes | -5.58 |
| 12-29 04:27 | +10 | NEAR | DOWN | 0.54 | yes | -5.58 |
| 12-29 04:27 | +5 | NEAR | DOWN | 0.54 | 0.63 | 0.55 |
| 12-29 04:26 | +10 stop | XRP | UP | 0.56 | 0.41 | -1.85 |
| 12-29 04:26 | +15 | XRP | UP | 0.56 | 0.74 | 1.48 |
| 12-29 04:26 | +10 | XRP | UP | 0.56 | 0.74 | 1.48 |
| 12-29 04:26 | +5 | XRP | UP | 0.56 | 0.64 | 0.45 |
| 12-29 04:26 | +5 | DOGE | UP | 0.58 | 0.79 | 1.80 |
| 12-29 04:25 | +10 stop | HYPE | DOWN | 0.63 | 0.77 | 1.10 |
| 12-29 04:25 | +10 stop | DOGE | UP | 0.69 | 0.53 | -1.93 |
| 12-29 04:23 | +10 stop | DOGE | DOWN | 0.54 | 0.38 | -1.95 |
| 12-29 04:23 | +5 | XRP | UP | 0.70 | 0.75 | 0.21 |
| 12-29 04:23 | +10 stop | BTC | DOWN | 0.69 | 0.53 | -1.93 |
| 12-29 04:22 | +10 stop | XRP | UP | 0.71 | 0.85 | 1.16 |
| 12-29 04:22 | +20 | XRP | UP | 0.71 | 0.99 | 2.63 |
| 12-29 04:22 | +15 | XRP | UP | 0.70 | 0.85 | 1.26 |
| 12-29 04:22 | +10 | XRP | UP | 0.70 | 0.85 | 1.26 |
| 12-29 04:22 | +5 | XRP | UP | 0.70 | 0.75 | 0.21 |
| 12-29 04:22 | +10 stop | DOGE | DOWN | 0.67 | 0.50 | -2.04 |
| 12-29 04:22 | +10 stop | HYPE | DOWN | 0.62 | 0.74 | 0.89 |
| 12-29 04:22 | +10 stop | BNB | DOWN | 0.54 | 0.36 | -2.15 |
| 12-29 04:21 | +10 stop | NEAR | UP | 0.52 | 0.66 | 1.06 |
| 12-29 04:21 | +20 | NEAR | UP | 0.53 | 0.78 | 2.19 |
| 12-29 04:21 | +15 | NEAR | UP | 0.53 | 0.70 | 1.37 |
| 12-29 04:21 | +10 | NEAR | UP | 0.53 | 0.66 | 0.96 |
| 12-29 04:21 | +5 | NEAR | UP | 0.54 | 0.66 | 0.86 |
| 12-29 04:21 | +10 stop | SOL | DOWN | 0.68 | 0.78 | 0.71 |
| 12-29 04:20 | +10 stop | BTC | UP | 0.51 | 0.31 | -2.33 |
| 12-29 04:20 | +20 | BTC | UP | 0.51 | no | -5.28 |
| 12-29 04:20 | +15 | BTC | UP | 0.51 | no | -5.28 |
| 12-29 04:20 | +10 | BTC | UP | 0.51 | no | -5.28 |
| 12-29 04:20 | +5 | BTC | UP | 0.51 | no | -5.28 |
| 12-29 04:20 | +10 stop | SOL | DOWN | 0.55 | 0.65 | 0.66 |
| 12-29 04:19 | +10 stop | ETH | UP | 0.54 | 0.22 | -3.51 |
| 12-29 04:19 | +10 stop | HYPE | DOWN | 0.53 | 0.69 | 1.27 |
| 12-29 04:19 | +10 stop | ZEC | DOWN | 0.63 | 0.76 | 1.00 |
