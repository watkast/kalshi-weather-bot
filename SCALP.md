# Range-Scalp Bot

*Updated Fri Jan 01 18:54 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 109738 | 95733 | 14005 (291) | 3 | $-29490.63 | -4.3% |
| **+10¢** | 81131 | 64718 | 16413 (362) | 3 | $-28071.78 | -5.5% |
| **+15¢** | 67829 | 50184 | 17645 (457) | 3 | $-25210.76 | -5.9% |
| **+20¢** | 60357 | 41813 | 18544 (560) | 4 | $-22549.99 | -6.0% |
| **+10¢ (15¢ stop)** | 131890 | 131494 | 396 (239) | 0 | $-46420.42 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-01 18:52 | +10 stop | DOGE | UP | 0.69 | 0.46 | -2.63 |
| 01-01 18:51 | +5 | BNB | UP | 0.63 | 0.76 | 1.00 |
| 01-01 18:51 | +10 stop | BTC | UP | 0.63 | 0.75 | 0.89 |
| 01-01 18:51 | +20 | BTC | UP | 0.63 | open |  |
| 01-01 18:51 | +15 | BTC | UP | 0.63 | 0.80 | 1.41 |
| 01-01 18:51 | +10 | BTC | UP | 0.63 | 0.75 | 0.89 |
| 01-01 18:51 | +5 | BTC | UP | 0.63 | 0.75 | 0.89 |
| 01-01 18:50 | +10 stop | XRP | UP | 0.71 | 0.82 | 0.84 |
| 01-01 18:50 | +20 | XRP | UP | 0.71 | 0.95 | 2.26 |
| 01-01 18:50 | +15 | XRP | UP | 0.71 | 0.88 | 1.47 |
| 01-01 18:50 | +10 | XRP | UP | 0.71 | 0.82 | 0.84 |
| 01-01 18:50 | +5 | XRP | UP | 0.71 | 0.78 | 0.42 |
| 01-01 18:50 | +5 | ETH | DOWN | 0.60 | open |  |
| 01-01 18:49 | +10 stop | BNB | UP | 0.58 | 0.76 | 1.49 |
| 01-01 18:49 | +20 | BNB | UP | 0.58 | 0.81 | 2.01 |
| 01-01 18:49 | +15 | BNB | UP | 0.58 | 0.76 | 1.49 |
| 01-01 18:49 | +10 | BNB | UP | 0.58 | 0.76 | 1.49 |
| 01-01 18:49 | +5 | BNB | UP | 0.59 | 0.65 | 0.27 |
| 01-01 18:49 | +5 | ETH | DOWN | 0.58 | 0.63 | 0.15 |
| 01-01 18:48 | +5 | DOGE | DOWN | 0.67 | open |  |
| 01-01 18:48 | +5 | HYPE | DOWN | 0.69 | 0.77 | 0.52 |
| 01-01 18:47 | +10 stop | ETH | DOWN | 0.55 | 0.38 | -2.05 |
| 01-01 18:47 | +20 | ETH | DOWN | 0.55 | open |  |
| 01-01 18:47 | +15 | ETH | DOWN | 0.55 | open |  |
| 01-01 18:47 | +10 | ETH | DOWN | 0.55 | open |  |
| 01-01 18:47 | +5 | ETH | DOWN | 0.55 | 0.62 | 0.35 |
| 01-01 18:46 | +10 stop | SOL | DOWN | 0.52 | 0.25 | -3.02 |
| 01-01 18:46 | +20 | SOL | DOWN | 0.52 | open |  |
| 01-01 18:46 | +15 | SOL | DOWN | 0.52 | open |  |
| 01-01 18:46 | +10 | SOL | DOWN | 0.52 | open |  |
| 01-01 18:46 | +5 | SOL | DOWN | 0.52 | open |  |
| 01-01 18:46 | +10 stop | DOGE | DOWN | 0.60 | 0.43 | -2.05 |
| 01-01 18:46 | +20 | DOGE | DOWN | 0.60 | open |  |
| 01-01 18:46 | +15 | DOGE | DOWN | 0.60 | open |  |
| 01-01 18:46 | +10 | DOGE | DOWN | 0.60 | open |  |
| 01-01 18:46 | +5 | DOGE | DOWN | 0.60 | 0.65 | 0.17 |
| 01-01 18:45 | +10 stop | HYPE | DOWN | 0.68 | 0.47 | -2.44 |
| 01-01 18:45 | +20 | HYPE | DOWN | 0.68 | 0.88 | 1.76 |
| 01-01 18:45 | +15 | HYPE | DOWN | 0.68 | 0.84 | 1.34 |
| 01-01 18:45 | +10 | HYPE | DOWN | 0.68 | 0.78 | 0.71 |
