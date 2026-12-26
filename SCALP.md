# Range-Scalp Bot

*Updated Sat Dec 26 07:12 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 101258 | 88372 | 12886 (263) | 4 | $-26947.41 | -4.2% |
| **+10¢** | 74867 | 59764 | 15103 (321) | 3 | $-25708.91 | -5.5% |
| **+15¢** | 62626 | 46391 | 16235 (405) | 3 | $-23001.41 | -5.9% |
| **+20¢** | 55706 | 38614 | 17092 (504) | 3 | $-20767.18 | -5.9% |
| **+10¢ (15¢ stop)** | 121891 | 121531 | 360 (214) | 1 | $-43454.30 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-26 07:12 | +10 | HYPE | UP | 0.67 | open |  |
| 12-26 07:12 | +5 | HYPE | UP | 0.67 | open |  |
| 12-26 07:12 | +10 stop | HYPE | UP | 0.68 | open |  |
| 12-26 07:07 | +5 | BNB | UP | 0.66 | 0.83 | 1.40 |
| 12-26 07:06 | +10 stop | BNB | UP | 0.63 | 0.83 | 1.73 |
| 12-26 07:06 | +20 | BNB | UP | 0.64 | 0.89 | 2.26 |
| 12-26 07:06 | +15 | BNB | UP | 0.64 | 0.83 | 1.63 |
| 12-26 07:06 | +10 | BNB | UP | 0.64 | 0.83 | 1.63 |
| 12-26 07:06 | +5 | BNB | UP | 0.64 | 0.69 | 0.18 |
| 12-26 07:06 | +10 stop | HYPE | DOWN | 0.69 | 0.80 | 0.83 |
| 12-26 07:06 | +10 stop | ETH | DOWN | 0.65 | 0.48 | -2.04 |
| 12-26 07:06 | +5 | ETH | DOWN | 0.65 | open |  |
| 12-26 07:05 | +5 | SOL | DOWN | 0.65 | 0.75 | 0.70 |
| 12-26 07:05 | +10 | SOL | DOWN | 0.65 | 0.75 | 0.70 |
| 12-26 07:04 | +10 stop | SOL | DOWN | 0.62 | 0.75 | 0.99 |
| 12-26 07:04 | +15 | SOL | DOWN | 0.62 | 0.81 | 1.62 |
| 12-26 07:04 | +5 | SOL | DOWN | 0.62 | 0.68 | 0.27 |
| 12-26 07:04 | +10 stop | ZEC | DOWN | 0.71 | 0.83 | 0.95 |
| 12-26 07:04 | +10 stop | BTC | DOWN | 0.67 | 0.77 | 0.71 |
| 12-26 07:04 | +5 | BTC | DOWN | 0.67 | 0.77 | 0.71 |
| 12-26 07:04 | +10 stop | NEAR | DOWN | 0.70 | 0.81 | 0.84 |
| 12-26 07:03 | +10 stop | HYPE | UP | 0.57 | 0.40 | -2.05 |
| 12-26 07:03 | +10 | HYPE | UP | 0.56 | 0.66 | 0.66 |
| 12-26 07:03 | +5 | HYPE | UP | 0.56 | 0.66 | 0.66 |
| 12-26 07:03 | +5 | BTC | UP | 0.45 | 0.57 | 0.84 |
| 12-26 07:03 | +10 stop | DOGE | DOWN | 0.68 | 0.79 | 0.82 |
| 12-26 07:03 | +10 | DOGE | DOWN | 0.68 | 0.79 | 0.82 |
| 12-26 07:03 | +5 | DOGE | DOWN | 0.68 | 0.77 | 0.61 |
| 12-26 07:03 | +5 | ETH | UP | 0.50 | 0.55 | 0.14 |
| 12-26 07:03 | +10 stop | XRP | DOWN | 0.71 | 0.81 | 0.74 |
| 12-26 07:03 | +20 | XRP | DOWN | 0.71 | 0.93 | 1.95 |
| 12-26 07:03 | +15 | XRP | DOWN | 0.71 | 0.88 | 1.47 |
| 12-26 07:03 | +10 | XRP | DOWN | 0.71 | 0.81 | 0.74 |
| 12-26 07:03 | +5 | XRP | DOWN | 0.70 | 0.77 | 0.42 |
| 12-26 07:03 | +5 | BTC | UP | 0.58 | 0.64 | 0.25 |
| 12-26 07:03 | +10 stop | DOGE | UP | 0.44 | 0.56 | 0.84 |
| 12-26 07:03 | +20 | DOGE | UP | 0.44 | 0.88 | 4.14 |
| 12-26 07:03 | +15 | DOGE | UP | 0.44 | 0.88 | 4.14 |
| 12-26 07:03 | +10 | DOGE | UP | 0.44 | 0.56 | 0.84 |
| 12-26 07:03 | +5 | DOGE | UP | 0.44 | 0.56 | 0.84 |
