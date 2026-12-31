# Range-Scalp Bot

*Updated Thu Dec 31 15:15 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 108367 | 94546 | 13821 (284) | 6 | $-29092.89 | -4.3% |
| **+10¢** | 80106 | 63903 | 16203 (354) | 7 | $-27734.41 | -5.5% |
| **+15¢** | 66984 | 49567 | 17417 (446) | 7 | $-24883.76 | -5.9% |
| **+20¢** | 59599 | 41283 | 18316 (548) | 6 | $-22362.06 | -6.0% |
| **+10¢ (15¢ stop)** | 130265 | 129875 | 390 (235) | 0 | $-45999.27 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 15:12 | +10 stop | XRP | DOWN | 0.52 | 0.76 | 2.09 |
| 12-31 15:12 | +10 stop | XRP | DOWN | 0.40 | 0.62 | 1.86 |
| 12-31 15:11 | +10 stop | ZEC | DOWN | 0.55 | 0.15 | -4.27 |
| 12-31 15:11 | +20 | ZEC | DOWN | 0.58 | open |  |
| 12-31 15:11 | +15 | ZEC | DOWN | 0.58 | open |  |
| 12-31 15:11 | +10 | ZEC | DOWN | 0.58 | open |  |
| 12-31 15:11 | +5 | ZEC | DOWN | 0.58 | open |  |
| 12-31 15:09 | +10 stop | ZEC | DOWN | 0.60 | 0.71 | 0.78 |
| 12-31 15:09 | +10 stop | XRP | DOWN | 0.69 | 0.79 | 0.73 |
| 12-31 15:08 | +10 stop | ETH | DOWN | 0.70 | 0.80 | 0.73 |
| 12-31 15:08 | +20 | ETH | DOWN | 0.70 | 0.94 | 2.25 |
| 12-31 15:08 | +5 | ETH | DOWN | 0.70 | 0.80 | 0.73 |
| 12-31 15:08 | +10 stop | BNB | DOWN | 0.65 | 0.83 | 1.54 |
| 12-31 15:08 | +10 stop | ZEC | UP | 0.66 | 0.47 | -2.24 |
| 12-31 15:08 | +10 stop | DOGE | DOWN | 0.66 | 0.76 | 0.71 |
| 12-31 15:07 | +10 stop | BTC | UP | 0.56 | 0.38 | -2.15 |
| 12-31 15:07 | +15 | BTC | UP | 0.56 | open |  |
| 12-31 15:07 | +10 | BTC | UP | 0.56 | open |  |
| 12-31 15:07 | +5 | BTC | UP | 0.56 | open |  |
| 12-31 15:06 | +10 stop | SOL | DOWN | 0.69 | 0.82 | 1.04 |
| 12-31 15:06 | +10 | SOL | DOWN | 0.69 | 0.82 | 1.04 |
| 12-31 15:06 | +10 stop | BNB | UP | 0.60 | 0.39 | -2.44 |
| 12-31 15:06 | +5 | BNB | UP | 0.60 | open |  |
| 12-31 15:06 | +5 | SOL | DOWN | 0.66 | 0.78 | 0.91 |
| 12-31 15:06 | +10 stop | XRP | UP | 0.63 | 0.45 | -2.15 |
| 12-31 15:06 | +10 stop | NEAR | UP | 0.59 | 0.44 | -1.85 |
| 12-31 15:06 | +10 stop | SOL | DOWN | 0.52 | 0.65 | 0.96 |
| 12-31 15:06 | +10 | SOL | DOWN | 0.52 | 0.65 | 0.96 |
| 12-31 15:06 | +5 | SOL | DOWN | 0.51 | 0.56 | 0.14 |
| 12-31 15:06 | +10 stop | DOGE | UP | 0.64 | 0.49 | -1.85 |
| 12-31 15:06 | +10 | DOGE | UP | 0.64 | open |  |
| 12-31 15:06 | +5 | DOGE | UP | 0.64 | open |  |
| 12-31 15:06 | +5 | NEAR | UP | 0.60 | open |  |
| 12-31 15:05 | +5 | BTC | UP | 0.64 | 0.77 | 1.00 |
| 12-31 15:05 | +10 stop | BNB | UP | 0.53 | 0.66 | 0.96 |
| 12-31 15:05 | +10 stop | NEAR | UP | 0.56 | 0.68 | 0.86 |
| 12-31 15:05 | +10 stop | XRP | UP | 0.58 | 0.69 | 0.77 |
| 12-31 15:04 | +5 | BTC | UP | 0.55 | 0.64 | 0.55 |
| 12-31 15:04 | +10 stop | ZEC | UP | 0.55 | 0.65 | 0.66 |
| 12-31 15:03 | +10 stop | ETH | UP | 0.70 | 0.49 | -2.43 |
