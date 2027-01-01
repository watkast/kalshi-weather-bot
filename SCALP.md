# Range-Scalp Bot

*Updated Fri Jan 01 17:22 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 109632 | 95642 | 13990 (291) | 2 | $-29437.54 | -4.3% |
| **+10¢** | 81051 | 64653 | 16398 (362) | 2 | $-28048.67 | -5.5% |
| **+15¢** | 67752 | 50124 | 17628 (457) | 3 | $-25195.93 | -5.9% |
| **+20¢** | 60287 | 41760 | 18527 (560) | 6 | $-22549.09 | -6.0% |
| **+10¢ (15¢ stop)** | 131779 | 131383 | 396 (239) | 2 | $-46417.02 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-01 17:21 | +5 | NEAR | UP | 0.65 | open |  |
| 01-01 17:20 | +5 | NEAR | UP | 0.64 | 0.73 | 0.59 |
| 01-01 17:19 | +5 | ETH | DOWN | 0.64 | 0.74 | 0.69 |
| 01-01 17:19 | +10 stop | XRP | DOWN | 0.69 | 0.79 | 0.73 |
| 01-01 17:19 | +10 | XRP | DOWN | 0.70 | 0.83 | 1.05 |
| 01-01 17:19 | +5 | XRP | DOWN | 0.70 | 0.76 | 0.32 |
| 01-01 17:19 | +10 stop | NEAR | UP | 0.70 | open |  |
| 01-01 17:19 | +10 | NEAR | UP | 0.70 | open |  |
| 01-01 17:18 | +10 stop | DOGE | DOWN | 0.70 | 0.80 | 0.73 |
| 01-01 17:18 | +10 | DOGE | DOWN | 0.70 | 0.80 | 0.73 |
| 01-01 17:18 | +5 | DOGE | DOWN | 0.70 | 0.75 | 0.21 |
| 01-01 17:17 | +5 | BNB | DOWN | 0.71 | open |  |
| 01-01 17:16 | +10 stop | BTC | DOWN | 0.65 | 0.75 | 0.70 |
| 01-01 17:16 | +20 | BTC | DOWN | 0.65 | open |  |
| 01-01 17:16 | +15 | BTC | DOWN | 0.65 | open |  |
| 01-01 17:16 | +10 | BTC | DOWN | 0.65 | 0.75 | 0.70 |
| 01-01 17:16 | +5 | BTC | DOWN | 0.65 | 0.75 | 0.70 |
| 01-01 17:16 | +10 stop | HYPE | DOWN | 0.65 | 0.76 | 0.81 |
| 01-01 17:16 | +20 | HYPE | DOWN | 0.65 | 0.86 | 1.85 |
| 01-01 17:16 | +15 | HYPE | DOWN | 0.65 | 0.81 | 1.33 |
| 01-01 17:16 | +10 | HYPE | DOWN | 0.65 | 0.76 | 0.81 |
| 01-01 17:16 | +5 | HYPE | DOWN | 0.65 | 0.70 | 0.19 |
| 01-01 17:16 | +10 stop | BNB | DOWN | 0.63 | open |  |
| 01-01 17:16 | +20 | BNB | DOWN | 0.63 | open |  |
| 01-01 17:16 | +15 | BNB | DOWN | 0.63 | open |  |
| 01-01 17:16 | +10 | BNB | DOWN | 0.63 | open |  |
| 01-01 17:16 | +5 | BNB | DOWN | 0.63 | 0.68 | 0.17 |
| 01-01 17:16 | +10 stop | DOGE | DOWN | 0.67 | 0.78 | 0.81 |
| 01-01 17:16 | +20 | DOGE | DOWN | 0.67 | open |  |
| 01-01 17:16 | +15 | DOGE | DOWN | 0.67 | 0.82 | 1.23 |
| 01-01 17:16 | +10 | DOGE | DOWN | 0.67 | 0.78 | 0.81 |
| 01-01 17:16 | +5 | DOGE | DOWN | 0.67 | 0.72 | 0.19 |
| 01-01 17:16 | +10 stop | ETH | DOWN | 0.68 | 0.78 | 0.71 |
| 01-01 17:16 | +20 | ETH | DOWN | 0.68 | open |  |
| 01-01 17:16 | +15 | ETH | DOWN | 0.68 | 0.83 | 1.24 |
| 01-01 17:16 | +10 | ETH | DOWN | 0.68 | 0.78 | 0.71 |
| 01-01 17:16 | +5 | ETH | DOWN | 0.68 | 0.75 | 0.40 |
| 01-01 17:16 | +10 stop | NEAR | UP | 0.65 | 0.75 | 0.70 |
| 01-01 17:16 | +20 | NEAR | UP | 0.65 | open |  |
| 01-01 17:16 | +15 | NEAR | UP | 0.65 | open |  |
