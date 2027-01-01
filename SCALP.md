# Range-Scalp Bot

*Updated Fri Jan 01 12:00 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 109524 | 95541 | 13983 (291) | 6 | $-29448.43 | -4.3% |
| **+10¢** | 80967 | 64580 | 16387 (362) | 7 | $-28058.62 | -5.5% |
| **+15¢** | 67679 | 50060 | 17619 (457) | 7 | $-25239.77 | -5.9% |
| **+20¢** | 60220 | 41702 | 18518 (560) | 7 | $-22611.65 | -6.0% |
| **+10¢ (15¢ stop)** | 131685 | 131289 | 396 (239) | 0 | $-46465.41 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-01 11:55 | +10 stop | NEAR | DOWN | 0.71 | 0.94 | 2.15 |
| 01-01 11:54 | +5 | NEAR | UP | 0.54 | open |  |
| 01-01 11:52 | +10 stop | DOGE | DOWN | 0.63 | 0.76 | 1.00 |
| 01-01 11:52 | +10 stop | NEAR | UP | 0.62 | 0.44 | -2.15 |
| 01-01 11:52 | +10 | NEAR | UP | 0.63 | open |  |
| 01-01 11:52 | +5 | NEAR | UP | 0.62 | 0.67 | 0.17 |
| 01-01 11:51 | +5 | ETH | DOWN | 0.61 | 0.70 | 0.58 |
| 01-01 11:50 | +10 stop | HYPE | UP | 0.69 | 0.80 | 0.83 |
| 01-01 11:50 | +10 | HYPE | UP | 0.69 | 0.80 | 0.83 |
| 01-01 11:50 | +5 | HYPE | UP | 0.69 | 0.78 | 0.62 |
| 01-01 11:50 | +10 stop | DOGE | DOWN | 0.58 | 0.69 | 0.77 |
| 01-01 11:50 | +10 stop | BNB | DOWN | 0.61 | 0.72 | 0.78 |
| 01-01 11:49 | +10 stop | BTC | DOWN | 0.66 | 0.79 | 1.02 |
| 01-01 11:49 | +10 stop | ETH | UP | 0.54 | 0.36 | -2.15 |
| 01-01 11:49 | +20 | ETH | UP | 0.54 | open |  |
| 01-01 11:49 | +15 | ETH | UP | 0.56 | open |  |
| 01-01 11:49 | +10 | ETH | UP | 0.56 | open |  |
| 01-01 11:49 | +5 | ETH | UP | 0.56 | 0.61 | 0.15 |
| 01-01 11:48 | +10 stop | DOGE | DOWN | 0.51 | 0.64 | 0.95 |
| 01-01 11:48 | +10 stop | XRP | DOWN | 0.63 | 0.76 | 1.00 |
| 01-01 11:48 | +10 stop | DOGE | DOWN | 0.45 | 0.58 | 0.94 |
| 01-01 11:48 | +10 stop | SOL | DOWN | 0.47 | 0.70 | 1.97 |
| 01-01 11:48 | +10 stop | XRP | DOWN | 0.52 | 0.68 | 1.26 |
| 01-01 11:47 | +10 stop | BNB | UP | 0.70 | 0.49 | -2.43 |
| 01-01 11:47 | +20 | BNB | UP | 0.70 | open |  |
| 01-01 11:47 | +15 | BNB | UP | 0.70 | open |  |
| 01-01 11:47 | +10 | BNB | UP | 0.70 | open |  |
| 01-01 11:47 | +5 | BNB | UP | 0.70 | open |  |
| 01-01 11:47 | +10 stop | HYPE | UP | 0.65 | 0.76 | 0.81 |
| 01-01 11:47 | +20 | HYPE | UP | 0.66 | 0.88 | 1.97 |
| 01-01 11:47 | +15 | HYPE | UP | 0.65 | 0.80 | 1.22 |
| 01-01 11:47 | +10 | HYPE | UP | 0.65 | 0.76 | 0.81 |
| 01-01 11:47 | +5 | HYPE | UP | 0.65 | 0.71 | 0.29 |
| 01-01 11:46 | +5 | DOGE | UP | 0.61 | open |  |
| 01-01 11:46 | +10 stop | NEAR | UP | 0.61 | 0.71 | 0.68 |
| 01-01 11:46 | +20 | NEAR | UP | 0.61 | open |  |
| 01-01 11:46 | +15 | NEAR | UP | 0.61 | open |  |
| 01-01 11:46 | +10 | NEAR | UP | 0.61 | 0.71 | 0.68 |
| 01-01 11:46 | +5 | NEAR | UP | 0.61 | 0.71 | 0.68 |
| 01-01 11:46 | +10 stop | SOL | UP | 0.58 | 0.41 | -2.05 |
