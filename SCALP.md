# Range-Scalp Bot

*Updated Fri Dec 18 07:41 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 89596 | 78139 | 11457 (230) | 6 | $-24184.19 | -4.3% |
| **+10¢** | 66467 | 53072 | 13395 (286) | 6 | $-22738.87 | -5.4% |
| **+15¢** | 55645 | 41235 | 14410 (363) | 6 | $-20406.36 | -5.8% |
| **+20¢** | 49514 | 34364 | 15150 (445) | 7 | $-18336.05 | -5.9% |
| **+10¢ (15¢ stop)** | 108424 | 108119 | 305 (185) | 0 | $-39382.55 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-18 07:40 | +10 stop | SOL | UP | 0.68 | 0.88 | 1.76 |
| 12-18 07:40 | +10 stop | BTC | UP | 0.66 | 0.78 | 0.91 |
| 12-18 07:39 | +10 stop | SOL | UP | 0.70 | 0.54 | -1.93 |
| 12-18 07:38 | +10 stop | ETH | UP | 0.70 | 0.82 | 0.94 |
| 12-18 07:38 | +10 stop | XRP | UP | 0.67 | 0.78 | 0.81 |
| 12-18 07:38 | +10 stop | SOL | DOWN | 0.54 | 0.35 | -2.24 |
| 12-18 07:37 | +10 stop | BNB | UP | 0.66 | 0.77 | 0.81 |
| 12-18 07:36 | +10 stop | NEAR | UP | 0.69 | 0.82 | 1.04 |
| 12-18 07:36 | +5 | NEAR | UP | 0.69 | 0.76 | 0.42 |
| 12-18 07:36 | +10 stop | ZEC | DOWN | 0.70 | 0.82 | 0.94 |
| 12-18 07:35 | +10 stop | XRP | UP | 0.67 | 0.52 | -1.84 |
| 12-18 07:35 | +10 stop | SOL | UP | 0.57 | 0.42 | -1.86 |
| 12-18 07:34 | +10 stop | NEAR | UP | 0.65 | 0.78 | 1.02 |
| 12-18 07:34 | +10 stop | ZEC | DOWN | 0.64 | 0.49 | -1.85 |
| 12-18 07:34 | +10 stop | DOGE | UP | 0.66 | 0.78 | 0.91 |
| 12-18 07:34 | +10 | DOGE | UP | 0.66 | 0.78 | 0.91 |
| 12-18 07:33 | +10 stop | ETH | UP | 0.63 | 0.76 | 1.00 |
| 12-18 07:33 | +10 stop | XRP | UP | 0.62 | 0.75 | 0.99 |
| 12-18 07:33 | +10 stop | BTC | UP | 0.59 | 0.77 | 1.50 |
| 12-18 07:33 | +10 stop | BNB | UP | 0.63 | 0.79 | 1.31 |
| 12-18 07:33 | +5 | DOGE | UP | 0.71 | 0.78 | 0.42 |
| 12-18 07:32 | +5 | ZEC | UP | 0.61 | open |  |
| 12-18 07:32 | +10 stop | DOGE | UP | 0.59 | 0.69 | 0.68 |
| 12-18 07:32 | +20 | DOGE | UP | 0.59 | 0.85 | 2.34 |
| 12-18 07:32 | +15 | DOGE | UP | 0.59 | 0.78 | 1.60 |
| 12-18 07:32 | +10 | DOGE | UP | 0.59 | 0.69 | 0.68 |
| 12-18 07:32 | +5 | DOGE | UP | 0.59 | 0.65 | 0.27 |
| 12-18 07:31 | +10 stop | NEAR | UP | 0.71 | 0.54 | -2.03 |
| 12-18 07:31 | +20 | NEAR | UP | 0.71 | open |  |
| 12-18 07:31 | +15 | NEAR | UP | 0.71 | 0.88 | 1.47 |
| 12-18 07:31 | +10 | NEAR | UP | 0.71 | 0.82 | 0.84 |
| 12-18 07:31 | +5 | NEAR | UP | 0.71 | 0.78 | 0.42 |
| 12-18 07:31 | +10 stop | ZEC | UP | 0.64 | 0.45 | -2.25 |
| 12-18 07:31 | +20 | ZEC | UP | 0.64 | open |  |
| 12-18 07:31 | +15 | ZEC | UP | 0.64 | open |  |
| 12-18 07:31 | +10 | ZEC | UP | 0.64 | open |  |
| 12-18 07:31 | +5 | ZEC | UP | 0.64 | 0.69 | 0.18 |
| 12-18 07:31 | +10 stop | ETH | DOWN | 0.55 | 0.36 | -2.25 |
| 12-18 07:31 | +20 | ETH | DOWN | 0.55 | open |  |
| 12-18 07:31 | +15 | ETH | DOWN | 0.55 | open |  |
