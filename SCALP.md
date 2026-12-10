# Range-Scalp Bot

*Updated Thu Dec 10 11:44 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 83841 | 73125 | 10716 (205) | 3 | $-22702.46 | -4.3% |
| **+10¢** | 62258 | 49713 | 12545 (257) | 4 | $-21486.66 | -5.5% |
| **+15¢** | 52127 | 38618 | 13509 (322) | 5 | $-19452.27 | -5.9% |
| **+20¢** | 46401 | 32193 | 14208 (398) | 5 | $-17563.71 | -6.0% |
| **+10¢ (15¢ stop)** | 101772 | 101496 | 276 (167) | 0 | $-37616.26 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-10 11:43 | +5 | BTC | UP | 0.61 | 0.70 | 0.58 |
| 12-10 11:43 | +10 stop | BTC | UP | 0.51 | 0.70 | 1.57 |
| 12-10 11:43 | +15 | BTC | UP | 0.52 | 0.70 | 1.47 |
| 12-10 11:43 | +10 | BTC | UP | 0.52 | 0.70 | 1.47 |
| 12-10 11:43 | +5 | BTC | UP | 0.52 | 0.59 | 0.35 |
| 12-10 11:43 | +10 stop | DOGE | UP | 0.42 | 0.64 | 1.85 |
| 12-10 11:43 | +20 | DOGE | UP | 0.43 | 0.64 | 1.75 |
| 12-10 11:43 | +15 | DOGE | UP | 0.43 | 0.64 | 1.75 |
| 12-10 11:43 | +10 | DOGE | UP | 0.43 | 0.64 | 1.75 |
| 12-10 11:43 | +5 | DOGE | UP | 0.43 | 0.64 | 1.75 |
| 12-10 11:42 | +10 stop | ETH | DOWN | 0.39 | 0.61 | 1.86 |
| 12-10 11:41 | +10 stop | NEAR | DOWN | 0.65 | 0.46 | -2.24 |
| 12-10 11:41 | +10 | NEAR | DOWN | 0.65 | 0.96 | 2.91 |
| 12-10 11:41 | +5 | NEAR | DOWN | 0.65 | 0.74 | 0.60 |
| 12-10 11:40 | +10 stop | ETH | DOWN | 0.60 | 0.74 | 1.09 |
| 12-10 11:39 | +5 | DOGE | UP | 0.69 | 0.74 | 0.21 |
| 12-10 11:39 | +10 stop | BTC | DOWN | 0.57 | 0.38 | -2.25 |
| 12-10 11:39 | +10 stop | DOGE | UP | 0.66 | 0.91 | 2.29 |
| 12-10 11:39 | +10 stop | SOL | DOWN | 0.65 | 0.49 | -1.94 |
| 12-10 11:39 | +5 | SOL | DOWN | 0.65 | 0.71 | 0.29 |
| 12-10 11:38 | +10 stop | BNB | DOWN | 0.70 | 0.41 | -3.22 |
| 12-10 11:37 | +10 stop | HYPE | DOWN | 0.65 | 0.77 | 0.91 |
| 12-10 11:37 | +10 stop | ETH | DOWN | 0.59 | 0.70 | 0.78 |
| 12-10 11:37 | +5 | NEAR | UP | 0.52 | 0.58 | 0.24 |
| 12-10 11:37 | +5 | NEAR | UP | 0.52 | 0.59 | 0.35 |
| 12-10 11:37 | +5 | DOGE | UP | 0.62 | 0.67 | 0.17 |
| 12-10 11:37 | +10 stop | BTC | UP | 0.60 | 0.43 | -2.05 |
| 12-10 11:37 | +10 stop | SOL | UP | 0.54 | 0.39 | -1.85 |
| 12-10 11:35 | +10 stop | BNB | DOWN | 0.65 | 0.49 | -1.94 |
| 12-10 11:35 | +10 stop | SOL | DOWN | 0.70 | 0.45 | -2.83 |
| 12-10 11:35 | +10 stop | BTC | DOWN | 0.57 | 0.37 | -2.35 |
| 12-10 11:35 | +10 stop | XRP | UP | 0.68 | 0.81 | 1.03 |
| 12-10 11:35 | +15 | XRP | UP | 0.68 | 0.84 | 1.34 |
| 12-10 11:35 | +10 | XRP | UP | 0.68 | 0.81 | 1.03 |
| 12-10 11:35 | +5 | XRP | UP | 0.68 | 0.76 | 0.51 |
| 12-10 11:35 | +5 | NEAR | UP | 0.60 | 0.69 | 0.58 |
| 12-10 11:35 | +5 | DOGE | UP | 0.62 | 0.72 | 0.68 |
| 12-10 11:35 | +5 | SOL | DOWN | 0.65 | 0.73 | 0.50 |
| 12-10 11:34 | +5 | NEAR | UP | 0.64 | 0.69 | 0.18 |
| 12-10 11:33 | +5 | SOL | DOWN | 0.48 | 0.55 | 0.34 |
