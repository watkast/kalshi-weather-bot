# Range-Scalp Bot

*Updated Sat Dec 26 08:14 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 101341 | 88446 | 12895 (263) | 3 | $-26962.88 | -4.2% |
| **+10¢** | 74919 | 59804 | 15115 (321) | 5 | $-25736.67 | -5.5% |
| **+15¢** | 62670 | 46424 | 16246 (405) | 5 | $-23013.79 | -5.9% |
| **+20¢** | 55746 | 38642 | 17104 (504) | 5 | $-20772.36 | -5.9% |
| **+10¢ (15¢ stop)** | 121985 | 121625 | 360 (214) | 0 | $-43512.04 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-26 08:11 | +10 stop | ZEC | UP | 0.63 | 0.38 | -2.84 |
| 12-26 08:11 | +20 | ZEC | UP | 0.63 | open |  |
| 12-26 08:11 | +15 | ZEC | UP | 0.63 | open |  |
| 12-26 08:11 | +10 | ZEC | UP | 0.62 | open |  |
| 12-26 08:11 | +5 | ZEC | UP | 0.62 | open |  |
| 12-26 08:10 | +10 stop | XRP | UP | 0.68 | 0.78 | 0.71 |
| 12-26 08:10 | +5 | SOL | UP | 0.64 | 0.69 | 0.18 |
| 12-26 08:09 | +10 stop | ZEC | UP | 0.60 | 0.84 | 2.14 |
| 12-26 08:09 | +10 stop | BTC | UP | 0.71 | 0.82 | 0.84 |
| 12-26 08:09 | +5 | BTC | UP | 0.71 | 0.82 | 0.84 |
| 12-26 08:09 | +10 stop | ETH | UP | 0.67 | 0.86 | 1.65 |
| 12-26 08:08 | +10 stop | SOL | DOWN | 0.53 | 0.32 | -2.44 |
| 12-26 08:08 | +10 | SOL | DOWN | 0.53 | open |  |
| 12-26 08:08 | +5 | SOL | DOWN | 0.53 | 0.59 | 0.25 |
| 12-26 08:08 | +10 stop | XRP | DOWN | 0.65 | 0.50 | -1.84 |
| 12-26 08:08 | +20 | XRP | DOWN | 0.65 | open |  |
| 12-26 08:08 | +15 | XRP | DOWN | 0.65 | open |  |
| 12-26 08:08 | +10 | XRP | DOWN | 0.65 | open |  |
| 12-26 08:08 | +5 | XRP | DOWN | 0.67 | open |  |
| 12-26 08:08 | +10 stop | ZEC | DOWN | 0.61 | 0.44 | -2.05 |
| 12-26 08:07 | +10 stop | ETH | DOWN | 0.65 | 0.37 | -3.13 |
| 12-26 08:07 | +10 stop | BTC | DOWN | 0.65 | 0.49 | -1.94 |
| 12-26 08:07 | +20 | BTC | DOWN | 0.65 | open |  |
| 12-26 08:07 | +15 | BTC | DOWN | 0.65 | open |  |
| 12-26 08:07 | +10 | BTC | DOWN | 0.65 | open |  |
| 12-26 08:07 | +5 | BTC | DOWN | 0.65 | 0.73 | 0.50 |
| 12-26 08:06 | +15 | BNB | UP | 0.69 | 0.91 | 2.01 |
| 12-26 08:06 | +5 | BNB | UP | 0.69 | 0.75 | 0.31 |
| 12-26 08:05 | +10 stop | ETH | DOWN | 0.71 | 0.53 | -2.13 |
| 12-26 08:05 | +20 | ETH | DOWN | 0.71 | open |  |
| 12-26 08:05 | +15 | ETH | DOWN | 0.71 | open |  |
| 12-26 08:05 | +10 | ETH | DOWN | 0.71 | open |  |
| 12-26 08:05 | +5 | ETH | DOWN | 0.71 | open |  |
| 12-26 08:05 | +20 | SOL | DOWN | 0.70 | open |  |
| 12-26 08:05 | +15 | SOL | DOWN | 0.70 | open |  |
| 12-26 08:05 | +10 | SOL | DOWN | 0.70 | 0.80 | 0.73 |
| 12-26 08:05 | +5 | SOL | DOWN | 0.70 | 0.80 | 0.73 |
| 12-26 08:05 | +10 stop | ZEC | DOWN | 0.66 | 0.76 | 0.71 |
| 12-26 08:04 | +5 | BTC | DOWN | 0.68 | 0.77 | 0.61 |
| 12-26 08:04 | +10 stop | DOGE | DOWN | 0.60 | 0.40 | -2.34 |
