# Range-Scalp Bot

*Updated Fri Jan 01 05:18 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 109235 | 95281 | 13954 (291) | 1 | $-29424.20 | -4.3% |
| **+10¢** | 80749 | 64396 | 16353 (362) | 2 | $-28053.38 | -5.5% |
| **+15¢** | 67503 | 49917 | 17586 (457) | 4 | $-25264.93 | -6.0% |
| **+20¢** | 60063 | 41579 | 18484 (560) | 5 | $-22662.40 | -6.0% |
| **+10¢ (15¢ stop)** | 131322 | 130926 | 396 (239) | 2 | $-46415.33 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-01 05:16 | +15 | DOGE | DOWN | 0.68 | open |  |
| 01-01 05:16 | +10 | DOGE | DOWN | 0.68 | 0.78 | 0.71 |
| 01-01 05:16 | +5 | DOGE | DOWN | 0.68 | 0.77 | 0.61 |
| 01-01 05:16 | +10 stop | BNB | DOWN | 0.70 | open |  |
| 01-01 05:16 | +20 | BNB | DOWN | 0.70 | open |  |
| 01-01 05:16 | +15 | BNB | DOWN | 0.69 | open |  |
| 01-01 05:16 | +10 | BNB | DOWN | 0.69 | open |  |
| 01-01 05:16 | +5 | BNB | DOWN | 0.69 | 0.74 | 0.21 |
| 01-01 05:16 | +10 stop | BTC | DOWN | 0.69 | 0.80 | 0.83 |
| 01-01 05:16 | +20 | BTC | DOWN | 0.69 | open |  |
| 01-01 05:16 | +15 | BTC | DOWN | 0.69 | 0.84 | 1.25 |
| 01-01 05:16 | +10 | BTC | DOWN | 0.69 | 0.80 | 0.83 |
| 01-01 05:16 | +5 | BTC | DOWN | 0.69 | 0.78 | 0.62 |
| 01-01 05:16 | +10 stop | DOGE | DOWN | 0.71 | 0.82 | 0.84 |
| 01-01 05:16 | +20 | DOGE | DOWN | 0.71 | open |  |
| 01-01 05:16 | +10 stop | ETH | DOWN | 0.66 | 0.76 | 0.71 |
| 01-01 05:16 | +20 | ETH | DOWN | 0.66 | open |  |
| 01-01 05:16 | +15 | ETH | DOWN | 0.66 | open |  |
| 01-01 05:16 | +10 | ETH | DOWN | 0.66 | 0.76 | 0.71 |
| 01-01 05:16 | +5 | ETH | DOWN | 0.66 | 0.75 | 0.60 |
| 01-01 05:16 | +10 stop | NEAR | DOWN | 0.65 | open |  |
| 01-01 05:16 | +20 | NEAR | DOWN | 0.65 | open |  |
| 01-01 05:16 | +15 | NEAR | DOWN | 0.65 | open |  |
| 01-01 05:16 | +10 | NEAR | DOWN | 0.65 | open |  |
| 01-01 05:16 | +5 | NEAR | DOWN | 0.65 | open |  |
| 01-01 05:10 | +10 stop | ZEC | DOWN | 0.61 | 0.42 | -2.25 |
| 01-01 05:10 | +10 stop | NEAR | UP | 0.40 | 0.54 | 1.05 |
| 01-01 05:10 | +10 stop | SOL | UP | 0.69 | 0.87 | 1.57 |
| 01-01 05:09 | +10 stop | NEAR | UP | 0.52 | 0.68 | 1.26 |
| 01-01 05:09 | +10 stop | ZEC | DOWN | 0.68 | 0.52 | -1.92 |
| 01-01 05:09 | +10 stop | HYPE | DOWN | 0.59 | 0.43 | -1.95 |
| 01-01 05:09 | +10 stop | BTC | UP | 0.60 | 0.75 | 1.19 |
| 01-01 05:06 | +10 stop | BTC | UP | 0.68 | 0.82 | 1.13 |
| 01-01 05:06 | +10 stop | HYPE | UP | 0.56 | 0.39 | -2.05 |
| 01-01 05:06 | +10 stop | ZEC | UP | 0.65 | 0.42 | -2.64 |
| 01-01 05:05 | +10 stop | DOGE | UP | 0.71 | 0.81 | 0.74 |
| 01-01 05:05 | +10 stop | NEAR | UP | 0.59 | 0.70 | 0.78 |
| 01-01 05:05 | +10 stop | HYPE | DOWN | 0.59 | 0.28 | -3.42 |
| 01-01 05:04 | +10 stop | ZEC | UP | 0.53 | 0.66 | 0.97 |
| 01-01 05:04 | +5 | XRP | UP | 0.62 | 0.74 | 0.89 |
