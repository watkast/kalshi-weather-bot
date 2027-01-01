# Range-Scalp Bot

*Updated Fri Jan 01 18:13 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 109678 | 95677 | 14001 (291) | 2 | $-29494.48 | -4.3% |
| **+10¢** | 81089 | 64680 | 16409 (362) | 2 | $-28092.50 | -5.5% |
| **+15¢** | 67789 | 50148 | 17641 (457) | 2 | $-25240.59 | -5.9% |
| **+20¢** | 60324 | 41784 | 18540 (560) | 2 | $-22583.56 | -6.0% |
| **+10¢ (15¢ stop)** | 131841 | 131445 | 396 (239) | 0 | $-46432.55 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-01 18:12 | +10 stop | ZEC | UP | 0.67 | 0.47 | -2.34 |
| 01-01 18:12 | +20 | ZEC | UP | 0.66 | open |  |
| 01-01 18:12 | +15 | ZEC | UP | 0.66 | open |  |
| 01-01 18:12 | +10 | ZEC | UP | 0.65 | open |  |
| 01-01 18:12 | +5 | ZEC | UP | 0.64 | open |  |
| 01-01 18:09 | +10 stop | ETH | DOWN | 0.65 | 0.77 | 0.91 |
| 01-01 18:09 | +15 | ETH | DOWN | 0.65 | 0.83 | 1.54 |
| 01-01 18:09 | +10 | ETH | DOWN | 0.65 | 0.77 | 0.91 |
| 01-01 18:09 | +5 | ETH | DOWN | 0.65 | 0.77 | 0.91 |
| 01-01 18:08 | +10 stop | XRP | DOWN | 0.53 | 0.71 | 1.47 |
| 01-01 18:06 | +10 stop | NEAR | UP | 0.59 | 0.42 | -2.05 |
| 01-01 18:06 | +10 stop | XRP | DOWN | 0.58 | 0.73 | 1.18 |
| 01-01 18:05 | +10 stop | DOGE | DOWN | 0.64 | 0.79 | 1.21 |
| 01-01 18:05 | +20 | DOGE | DOWN | 0.64 | 0.89 | 2.26 |
| 01-01 18:05 | +15 | DOGE | DOWN | 0.63 | 0.79 | 1.31 |
| 01-01 18:05 | +10 | DOGE | DOWN | 0.63 | 0.79 | 1.31 |
| 01-01 18:05 | +5 | DOGE | DOWN | 0.63 | 0.68 | 0.17 |
| 01-01 18:05 | +5 | ETH | DOWN | 0.67 | 0.72 | 0.19 |
| 01-01 18:05 | +10 stop | NEAR | UP | 0.69 | 0.53 | -1.93 |
| 01-01 18:05 | +20 | NEAR | UP | 0.69 | open |  |
| 01-01 18:05 | +15 | NEAR | UP | 0.69 | open |  |
| 01-01 18:05 | +10 | NEAR | UP | 0.69 | open |  |
| 01-01 18:05 | +5 | NEAR | UP | 0.69 | open |  |
| 01-01 18:05 | +10 stop | SOL | DOWN | 0.64 | 0.74 | 0.69 |
| 01-01 18:05 | +20 | SOL | DOWN | 0.64 | 0.87 | 2.05 |
| 01-01 18:05 | +15 | SOL | DOWN | 0.64 | 0.87 | 2.05 |
| 01-01 18:05 | +10 | SOL | DOWN | 0.64 | 0.74 | 0.69 |
| 01-01 18:05 | +5 | SOL | DOWN | 0.64 | 0.69 | 0.18 |
| 01-01 18:05 | +10 stop | BNB | DOWN | 0.66 | 0.85 | 1.65 |
| 01-01 18:05 | +5 | BNB | DOWN | 0.66 | 0.71 | 0.19 |
| 01-01 18:04 | +5 | BTC | DOWN | 0.63 | 0.70 | 0.38 |
| 01-01 18:04 | +10 stop | XRP | DOWN | 0.71 | 0.52 | -2.23 |
| 01-01 18:04 | +20 | XRP | DOWN | 0.71 | 0.94 | 2.12 |
| 01-01 18:04 | +15 | XRP | DOWN | 0.71 | 0.94 | 2.12 |
| 01-01 18:04 | +10 | XRP | DOWN | 0.71 | 0.94 | 2.12 |
| 01-01 18:04 | +5 | XRP | DOWN | 0.71 | 0.76 | 0.22 |
| 01-01 18:03 | +5 | SOL | DOWN | 0.62 | 0.67 | 0.17 |
| 01-01 18:02 | +5 | DOGE | DOWN | 0.58 | 0.65 | 0.36 |
| 01-01 18:02 | +5 | HYPE | UP | 0.57 | 0.64 | 0.35 |
| 01-01 18:02 | +10 stop | BNB | UP | 0.54 | 0.30 | -2.73 |
