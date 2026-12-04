# Range-Scalp Bot

*Updated Fri Dec 04 00:37 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 78269 | 68261 | 10008 (176) | 4 | $-21290.21 | -4.3% |
| **+10¢** | 58216 | 46512 | 11704 (223) | 7 | $-20049.50 | -5.5% |
| **+15¢** | 48761 | 36157 | 12604 (284) | 9 | $-18061.65 | -5.9% |
| **+20¢** | 43391 | 30125 | 13266 (355) | 9 | $-16401.96 | -6.0% |
| **+10¢ (15¢ stop)** | 95276 | 95043 | 233 (138) | 4 | $-35474.60 | -6.0% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-04 00:36 | +10 stop | BNB | DOWN | 0.66 | open |  |
| 12-04 00:36 | +15 | BNB | DOWN | 0.67 | open |  |
| 12-04 00:36 | +10 | BNB | DOWN | 0.67 | open |  |
| 12-04 00:36 | +5 | BNB | DOWN | 0.66 | 0.72 | 0.29 |
| 12-04 00:36 | +5 | DOGE | DOWN | 0.55 | 0.60 | 0.15 |
| 12-04 00:35 | +5 | DOGE | DOWN | 0.59 | 0.64 | 0.16 |
| 12-04 00:35 | +10 stop | XRP | DOWN | 0.55 | open |  |
| 12-04 00:35 | +5 | SOL | UP | 0.58 | 0.63 | 0.15 |
| 12-04 00:34 | +10 stop | SOL | UP | 0.63 | 0.73 | 0.69 |
| 12-04 00:34 | +5 | SOL | UP | 0.63 | 0.68 | 0.17 |
| 12-04 00:34 | +10 stop | BTC | DOWN | 0.64 | 0.79 | 1.21 |
| 12-04 00:34 | +10 | BTC | DOWN | 0.64 | 0.79 | 1.21 |
| 12-04 00:34 | +5 | BTC | DOWN | 0.64 | 0.70 | 0.28 |
| 12-04 00:34 | +10 stop | ETH | DOWN | 0.64 | 0.77 | 1.00 |
| 12-04 00:34 | +10 | ETH | DOWN | 0.64 | 0.77 | 1.00 |
| 12-04 00:34 | +5 | ETH | DOWN | 0.64 | 0.77 | 1.00 |
| 12-04 00:34 | +10 stop | SOL | UP | 0.53 | 0.65 | 0.86 |
| 12-04 00:33 | +5 | SOL | UP | 0.51 | 0.59 | 0.45 |
| 12-04 00:33 | +10 stop | DOGE | DOWN | 0.58 | open |  |
| 12-04 00:33 | +20 | DOGE | DOWN | 0.57 | open |  |
| 12-04 00:33 | +15 | DOGE | DOWN | 0.57 | open |  |
| 12-04 00:33 | +10 | DOGE | DOWN | 0.58 | open |  |
| 12-04 00:33 | +5 | DOGE | DOWN | 0.57 | 0.62 | 0.15 |
| 12-04 00:33 | +10 stop | BNB | DOWN | 0.64 | 0.80 | 1.31 |
| 12-04 00:33 | +20 | BNB | DOWN | 0.64 | open |  |
| 12-04 00:33 | +15 | BNB | DOWN | 0.64 | 0.80 | 1.31 |
| 12-04 00:33 | +10 | BNB | DOWN | 0.65 | 0.80 | 1.22 |
| 12-04 00:33 | +5 | BNB | DOWN | 0.65 | 0.80 | 1.22 |
| 12-04 00:33 | +10 stop | HYPE | UP | 0.71 | open |  |
| 12-04 00:33 | +5 | SOL | DOWN | 0.53 | 0.64 | 0.75 |
| 12-04 00:32 | +10 stop | NEAR | UP | 0.61 | 0.79 | 1.51 |
| 12-04 00:32 | +10 stop | ZEC | UP | 0.61 | 0.71 | 0.68 |
| 12-04 00:31 | +10 stop | HYPE | DOWN | 0.64 | 0.34 | -3.33 |
| 12-04 00:31 | +10 | HYPE | DOWN | 0.64 | open |  |
| 12-04 00:31 | +5 | HYPE | DOWN | 0.63 | open |  |
| 12-04 00:31 | +10 stop | NEAR | DOWN | 0.68 | 0.53 | -1.84 |
| 12-04 00:31 | +20 | NEAR | DOWN | 0.68 | open |  |
| 12-04 00:31 | +15 | NEAR | DOWN | 0.69 | open |  |
| 12-04 00:31 | +10 | NEAR | DOWN | 0.66 | open |  |
| 12-04 00:31 | +5 | NEAR | DOWN | 0.66 | open |  |
