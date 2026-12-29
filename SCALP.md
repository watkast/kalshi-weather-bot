# Range-Scalp Bot

*Updated Tue Dec 29 00:40 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 105147 | 91738 | 13409 (273) | 4 | $-28233.92 | -4.3% |
| **+10¢** | 77721 | 62007 | 15714 (336) | 4 | $-26961.79 | -5.5% |
| **+15¢** | 65004 | 48117 | 16887 (420) | 4 | $-24146.94 | -5.9% |
| **+20¢** | 57859 | 40094 | 17765 (521) | 4 | $-21720.10 | -6.0% |
| **+10¢ (15¢ stop)** | 126504 | 126135 | 369 (221) | 0 | $-44723.35 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-29 00:39 | +10 stop | BNB | UP | 0.71 | 0.85 | 1.16 |
| 12-29 00:37 | +10 stop | BNB | UP | 0.65 | 0.82 | 1.43 |
| 12-29 00:35 | +10 stop | BNB | UP | 0.64 | 0.75 | 0.79 |
| 12-29 00:33 | +10 stop | XRP | UP | 0.69 | 0.82 | 1.04 |
| 12-29 00:33 | +10 stop | BNB | UP | 0.63 | 0.73 | 0.69 |
| 12-29 00:33 | +10 stop | BTC | UP | 0.68 | 0.78 | 0.71 |
| 12-29 00:33 | +20 | BTC | UP | 0.68 | 0.92 | 2.23 |
| 12-29 00:33 | +15 | BTC | UP | 0.68 | 0.86 | 1.55 |
| 12-29 00:33 | +10 | BTC | UP | 0.68 | 0.78 | 0.71 |
| 12-29 00:33 | +5 | BTC | UP | 0.68 | 0.78 | 0.71 |
| 12-29 00:33 | +10 stop | DOGE | UP | 0.65 | 0.75 | 0.70 |
| 12-29 00:33 | +15 | DOGE | UP | 0.65 | 0.82 | 1.43 |
| 12-29 00:33 | +10 | DOGE | UP | 0.65 | 0.75 | 0.70 |
| 12-29 00:33 | +5 | DOGE | UP | 0.65 | 0.73 | 0.50 |
| 12-29 00:33 | +10 stop | ZEC | UP | 0.65 | 0.75 | 0.70 |
| 12-29 00:31 | +10 stop | DOGE | UP | 0.64 | 0.80 | 1.27 |
| 12-29 00:31 | +20 | DOGE | UP | 0.64 | 0.86 | 1.90 |
| 12-29 00:31 | +15 | DOGE | UP | 0.64 | 0.80 | 1.27 |
| 12-29 00:31 | +10 | DOGE | UP | 0.64 | 0.80 | 1.31 |
| 12-29 00:31 | +5 | DOGE | UP | 0.64 | 0.80 | 1.31 |
| 12-29 00:31 | +10 stop | HYPE | UP | 0.57 | 0.69 | 0.87 |
| 12-29 00:31 | +20 | HYPE | UP | 0.57 | 0.79 | 1.90 |
| 12-29 00:31 | +15 | HYPE | UP | 0.57 | 0.72 | 1.17 |
| 12-29 00:31 | +10 | HYPE | UP | 0.57 | 0.69 | 0.87 |
| 12-29 00:31 | +5 | HYPE | UP | 0.57 | 0.63 | 0.25 |
| 12-29 00:30 | +10 stop | NEAR | UP | 0.67 | 0.77 | 0.71 |
| 12-29 00:30 | +20 | NEAR | UP | 0.67 | 0.88 | 1.86 |
| 12-29 00:30 | +15 | NEAR | UP | 0.67 | 0.88 | 1.86 |
| 12-29 00:30 | +10 | NEAR | UP | 0.67 | 0.77 | 0.71 |
| 12-29 00:30 | +5 | NEAR | UP | 0.67 | 0.77 | 0.71 |
| 12-29 00:30 | +10 stop | BNB | DOWN | 0.58 | 0.38 | -2.35 |
| 12-29 00:30 | +20 | BNB | DOWN | 0.58 | open |  |
| 12-29 00:30 | +15 | BNB | DOWN | 0.57 | open |  |
| 12-29 00:30 | +10 | BNB | DOWN | 0.57 | open |  |
| 12-29 00:30 | +5 | BNB | DOWN | 0.57 | open |  |
| 12-29 00:30 | +10 stop | ETH | DOWN | 0.60 | 0.39 | -2.44 |
| 12-29 00:30 | +20 | ETH | DOWN | 0.60 | open |  |
| 12-29 00:30 | +15 | ETH | DOWN | 0.60 | open |  |
| 12-29 00:30 | +10 | ETH | DOWN | 0.60 | open |  |
| 12-29 00:30 | +5 | ETH | DOWN | 0.60 | open |  |
