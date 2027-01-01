# Range-Scalp Bot

*Updated Fri Jan 01 03:35 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 109114 | 95181 | 13933 (291) | 4 | $-29343.36 | -4.3% |
| **+10¢** | 80656 | 64327 | 16329 (362) | 4 | $-27968.47 | -5.5% |
| **+15¢** | 67428 | 49870 | 17558 (457) | 5 | $-25157.19 | -6.0% |
| **+20¢** | 59993 | 41537 | 18456 (560) | 6 | $-22569.46 | -6.0% |
| **+10¢ (15¢ stop)** | 131166 | 130770 | 396 (239) | 3 | $-46359.12 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-01 03:33 | +10 stop | HYPE | DOWN | 0.67 | open |  |
| 01-01 03:33 | +10 stop | DOGE | DOWN | 0.69 | open |  |
| 01-01 03:33 | +10 | DOGE | DOWN | 0.69 | open |  |
| 01-01 03:33 | +10 | HYPE | DOWN | 0.67 | open |  |
| 01-01 03:33 | +5 | HYPE | DOWN | 0.67 | open |  |
| 01-01 03:32 | +10 stop | BNB | DOWN | 0.67 | open |  |
| 01-01 03:32 | +20 | BNB | DOWN | 0.68 | open |  |
| 01-01 03:32 | +15 | BNB | DOWN | 0.68 | open |  |
| 01-01 03:32 | +10 | BNB | DOWN | 0.68 | open |  |
| 01-01 03:32 | +5 | BNB | DOWN | 0.68 | open |  |
| 01-01 03:31 | +5 | DOGE | DOWN | 0.70 | open |  |
| 01-01 03:31 | +10 stop | SOL | DOWN | 0.69 | 0.52 | -2.03 |
| 01-01 03:31 | +20 | SOL | DOWN | 0.69 | open |  |
| 01-01 03:31 | +15 | SOL | DOWN | 0.69 | open |  |
| 01-01 03:31 | +10 | SOL | DOWN | 0.69 | open |  |
| 01-01 03:31 | +5 | SOL | DOWN | 0.69 | open |  |
| 01-01 03:31 | +5 | NEAR | DOWN | 0.66 | 0.71 | 0.19 |
| 01-01 03:31 | +10 stop | BTC | DOWN | 0.62 | 0.73 | 0.79 |
| 01-01 03:31 | +20 | BTC | DOWN | 0.62 | open |  |
| 01-01 03:31 | +15 | BTC | DOWN | 0.62 | 0.77 | 1.20 |
| 01-01 03:31 | +10 | BTC | DOWN | 0.62 | 0.73 | 0.79 |
| 01-01 03:31 | +5 | BTC | DOWN | 0.62 | 0.69 | 0.38 |
| 01-01 03:30 | +10 stop | HYPE | DOWN | 0.62 | 0.72 | 0.68 |
| 01-01 03:30 | +20 | HYPE | DOWN | 0.62 | open |  |
| 01-01 03:30 | +15 | HYPE | DOWN | 0.62 | open |  |
| 01-01 03:30 | +10 | HYPE | DOWN | 0.62 | 0.72 | 0.68 |
| 01-01 03:30 | +5 | HYPE | DOWN | 0.62 | 0.69 | 0.38 |
| 01-01 03:30 | +10 stop | ZEC | DOWN | 0.70 | 0.80 | 0.73 |
| 01-01 03:30 | +20 | ZEC | DOWN | 0.70 | 0.91 | 1.85 |
| 01-01 03:30 | +15 | ZEC | DOWN | 0.71 | 0.86 | 1.26 |
| 01-01 03:30 | +10 | ZEC | DOWN | 0.71 | 0.86 | 1.26 |
| 01-01 03:30 | +5 | ZEC | DOWN | 0.71 | 0.80 | 0.63 |
| 01-01 03:30 | +10 stop | DOGE | DOWN | 0.59 | 0.69 | 0.68 |
| 01-01 03:30 | +20 | DOGE | DOWN | 0.59 | open |  |
| 01-01 03:30 | +15 | DOGE | DOWN | 0.59 | open |  |
| 01-01 03:30 | +10 | DOGE | DOWN | 0.59 | 0.69 | 0.68 |
| 01-01 03:30 | +5 | DOGE | DOWN | 0.59 | 0.64 | 0.16 |
| 01-01 03:30 | +10 stop | ETH | DOWN | 0.58 | 0.73 | 1.18 |
| 01-01 03:30 | +20 | ETH | DOWN | 0.58 | 0.78 | 1.69 |
| 01-01 03:30 | +15 | ETH | DOWN | 0.58 | 0.73 | 1.18 |
