# Range-Scalp Bot

*Updated Thu Dec 31 01:07 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 107558 | 93835 | 13723 (283) | 1 | $-28890.65 | -4.3% |
| **+10¢** | 79514 | 63429 | 16085 (352) | 1 | $-27529.43 | -5.5% |
| **+15¢** | 66501 | 49209 | 17292 (443) | 2 | $-24685.17 | -5.9% |
| **+20¢** | 59179 | 40993 | 18186 (545) | 2 | $-22199.57 | -6.0% |
| **+10¢ (15¢ stop)** | 129349 | 128961 | 388 (233) | 1 | $-45727.97 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 01:06 | +10 stop | ZEC | DOWN | 0.67 | open |  |
| 12-31 01:06 | +5 | NEAR | UP | 0.51 | 0.59 | 0.45 |
| 12-31 01:05 | +10 stop | ZEC | UP | 0.62 | 0.42 | -2.35 |
| 12-31 01:05 | +20 | ZEC | UP | 0.62 | open |  |
| 12-31 01:05 | +15 | ZEC | UP | 0.63 | open |  |
| 12-31 01:05 | +10 | ZEC | UP | 0.63 | open |  |
| 12-31 01:05 | +5 | ZEC | UP | 0.64 | open |  |
| 12-31 01:02 | +15 | NEAR | UP | 0.71 | open |  |
| 12-31 01:02 | +10 | NEAR | UP | 0.71 | 0.82 | 0.84 |
| 12-31 01:02 | +5 | NEAR | UP | 0.71 | 0.76 | 0.22 |
| 12-31 01:01 | +10 stop | NEAR | UP | 0.71 | 0.50 | -2.43 |
| 12-31 01:01 | +20 | NEAR | UP | 0.71 | open |  |
| 12-31 00:55 | +10 stop | XRP | UP | 0.58 | 0.69 | 0.77 |
| 12-31 00:54 | +10 stop | XRP | DOWN | 0.61 | 0.38 | -2.64 |
| 12-31 00:54 | +15 | XRP | DOWN | 0.61 | yes | -6.27 |
| 12-31 00:54 | +10 | XRP | DOWN | 0.61 | yes | -6.27 |
| 12-31 00:54 | +5 | XRP | DOWN | 0.60 | yes | -6.17 |
| 12-31 00:53 | +15 | DOGE | DOWN | 0.58 | yes | -5.98 |
| 12-31 00:52 | +10 stop | ETH | UP | 0.70 | 0.80 | 0.73 |
| 12-31 00:52 | +10 | ETH | UP | 0.70 | 0.80 | 0.73 |
| 12-31 00:52 | +5 | ETH | UP | 0.70 | 0.75 | 0.21 |
| 12-31 00:52 | +10 stop | HYPE | UP | 0.65 | 0.85 | 1.75 |
| 12-31 00:52 | +5 | SOL | DOWN | 0.68 | yes | -6.96 |
| 12-31 00:52 | +10 stop | DOGE | DOWN | 0.61 | 0.22 | -4.20 |
| 12-31 00:52 | +10 | DOGE | DOWN | 0.61 | yes | -6.27 |
| 12-31 00:51 | +5 | DOGE | DOWN | 0.67 | yes | -6.86 |
| 12-31 00:51 | +10 stop | SOL | DOWN | 0.64 | 0.36 | -3.14 |
| 12-31 00:51 | +20 | SOL | DOWN | 0.64 | yes | -6.57 |
| 12-31 00:51 | +15 | SOL | DOWN | 0.64 | yes | -6.57 |
| 12-31 00:51 | +10 | SOL | DOWN | 0.64 | yes | -6.57 |
| 12-31 00:51 | +5 | SOL | DOWN | 0.64 | 0.70 | 0.28 |
| 12-31 00:51 | +10 stop | XRP | DOWN | 0.54 | 0.66 | 0.86 |
| 12-31 00:51 | +15 | XRP | DOWN | 0.54 | 0.72 | 1.47 |
| 12-31 00:51 | +10 | XRP | DOWN | 0.55 | 0.66 | 0.76 |
| 12-31 00:51 | +5 | XRP | DOWN | 0.53 | 0.66 | 0.96 |
| 12-31 00:50 | +10 stop | BTC | DOWN | 0.61 | 0.78 | 1.40 |
| 12-31 00:50 | +10 | BTC | DOWN | 0.59 | 0.78 | 1.60 |
| 12-31 00:50 | +5 | BTC | DOWN | 0.58 | 0.67 | 0.56 |
| 12-31 00:50 | +10 stop | DOGE | DOWN | 0.52 | 0.65 | 0.96 |
| 12-31 00:50 | +20 | DOGE | DOWN | 0.52 | yes | -5.38 |
