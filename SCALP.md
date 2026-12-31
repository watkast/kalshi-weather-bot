# Range-Scalp Bot

*Updated Thu Dec 31 21:12 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 108645 | 94792 | 13853 (284) | 7 | $-29140.81 | -4.3% |
| **+10¢** | 80305 | 64061 | 16244 (355) | 7 | $-27797.86 | -5.5% |
| **+15¢** | 67142 | 49680 | 17462 (447) | 7 | $-24968.13 | -5.9% |
| **+20¢** | 59738 | 41379 | 18359 (550) | 7 | $-22400.78 | -6.0% |
| **+10¢ (15¢ stop)** | 130594 | 130204 | 390 (235) | 2 | $-46184.30 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 21:11 | +10 stop | ZEC | UP | 0.65 | open |  |
| 12-31 21:10 | +10 stop | NEAR | DOWN | 0.68 | open |  |
| 12-31 21:10 | +5 | ETH | UP | 0.59 | open |  |
| 12-31 21:09 | +10 stop | ETH | UP | 0.62 | 0.43 | -2.25 |
| 12-31 21:09 | +20 | ETH | UP | 0.62 | open |  |
| 12-31 21:09 | +15 | ETH | UP | 0.62 | open |  |
| 12-31 21:09 | +10 | ETH | UP | 0.62 | open |  |
| 12-31 21:09 | +5 | ETH | UP | 0.62 | 0.67 | 0.17 |
| 12-31 21:09 | +10 stop | XRP | UP | 0.63 | 0.43 | -2.35 |
| 12-31 21:09 | +5 | XRP | UP | 0.59 | 0.67 | 0.47 |
| 12-31 21:09 | +10 stop | ZEC | UP | 0.60 | 0.45 | -1.85 |
| 12-31 21:09 | +15 | ZEC | UP | 0.60 | open |  |
| 12-31 21:09 | +10 | ZEC | UP | 0.60 | open |  |
| 12-31 21:09 | +5 | ZEC | UP | 0.60 | open |  |
| 12-31 21:08 | +10 stop | BTC | UP | 0.60 | 0.41 | -2.24 |
| 12-31 21:08 | +5 | BTC | UP | 0.60 | open |  |
| 12-31 21:08 | +10 stop | BNB | DOWN | 0.65 | 0.78 | 1.01 |
| 12-31 21:08 | +10 stop | DOGE | DOWN | 0.59 | 0.70 | 0.78 |
| 12-31 21:08 | +10 stop | BTC | UP | 0.58 | 0.69 | 0.77 |
| 12-31 21:08 | +5 | BTC | UP | 0.58 | 0.69 | 0.77 |
| 12-31 21:08 | +10 stop | XRP | UP | 0.62 | 0.75 | 0.99 |
| 12-31 21:08 | +20 | XRP | UP | 0.68 | open |  |
| 12-31 21:08 | +15 | XRP | UP | 0.69 | open |  |
| 12-31 21:08 | +10 | XRP | UP | 0.68 | open |  |
| 12-31 21:08 | +5 | XRP | UP | 0.68 | 0.75 | 0.40 |
| 12-31 21:07 | +10 stop | NEAR | DOWN | 0.70 | 0.89 | 1.68 |
| 12-31 21:06 | +10 stop | BNB | DOWN | 0.57 | 0.75 | 1.48 |
| 12-31 21:06 | +10 stop | HYPE | DOWN | 0.66 | 0.79 | 1.02 |
| 12-31 21:06 | +10 | HYPE | DOWN | 0.66 | 0.79 | 1.02 |
| 12-31 21:06 | +10 stop | ZEC | UP | 0.69 | 0.82 | 1.04 |
| 12-31 21:06 | +10 | ZEC | UP | 0.69 | 0.82 | 1.04 |
| 12-31 21:06 | +5 | ZEC | UP | 0.68 | 0.73 | 0.22 |
| 12-31 21:06 | +10 stop | DOGE | DOWN | 0.64 | 0.38 | -2.94 |
| 12-31 21:05 | +10 stop | NEAR | UP | 0.58 | 0.43 | -1.86 |
| 12-31 21:05 | +10 | NEAR | UP | 0.58 | open |  |
| 12-31 21:05 | +5 | NEAR | UP | 0.58 | open |  |
| 12-31 21:05 | +5 | BTC | UP | 0.60 | 0.73 | 0.99 |
| 12-31 21:04 | +5 | HYPE | UP | 0.55 | open |  |
| 12-31 21:04 | +10 stop | BNB | UP | 0.68 | 0.51 | -2.01 |
| 12-31 21:04 | +10 stop | DOGE | UP | 0.59 | 0.44 | -1.85 |
