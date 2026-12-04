# Range-Scalp Bot

*Updated Fri Dec 04 22:17 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 78962 | 68883 | 10079 (177) | 2 | $-21370.97 | -4.3% |
| **+10¢** | 58725 | 46929 | 11796 (223) | 4 | $-20184.24 | -5.5% |
| **+15¢** | 49191 | 36493 | 12698 (284) | 4 | $-18130.69 | -5.9% |
| **+20¢** | 43776 | 30410 | 13366 (357) | 6 | $-16441.57 | -6.0% |
| **+10¢ (15¢ stop)** | 96048 | 95812 | 236 (139) | 3 | $-35665.88 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-04 22:17 | +10 stop | ZEC | DOWN | 0.50 | open |  |
| 12-04 22:17 | +20 | ZEC | DOWN | 0.50 | open |  |
| 12-04 22:17 | +15 | ZEC | DOWN | 0.51 | open |  |
| 12-04 22:17 | +10 | ZEC | DOWN | 0.51 | open |  |
| 12-04 22:17 | +5 | ZEC | DOWN | 0.51 | open |  |
| 12-04 22:17 | +10 stop | ETH | DOWN | 0.59 | open |  |
| 12-04 22:17 | +20 | ETH | DOWN | 0.58 | open |  |
| 12-04 22:17 | +15 | ETH | DOWN | 0.58 | open |  |
| 12-04 22:17 | +10 | ETH | DOWN | 0.58 | open |  |
| 12-04 22:17 | +5 | ETH | DOWN | 0.58 | 0.66 | 0.46 |
| 12-04 22:16 | +10 stop | HYPE | DOWN | 0.57 | open |  |
| 12-04 22:16 | +20 | HYPE | DOWN | 0.58 | open |  |
| 12-04 22:16 | +15 | HYPE | DOWN | 0.58 | open |  |
| 12-04 22:16 | +10 | HYPE | DOWN | 0.58 | open |  |
| 12-04 22:16 | +5 | HYPE | DOWN | 0.58 | 0.64 | 0.25 |
| 12-04 22:16 | +10 stop | BNB | DOWN | 0.57 | 0.70 | 0.97 |
| 12-04 22:16 | +20 | BNB | DOWN | 0.57 | 0.81 | 2.11 |
| 12-04 22:16 | +15 | BNB | DOWN | 0.57 | 0.81 | 2.11 |
| 12-04 22:16 | +10 | BNB | DOWN | 0.57 | 0.70 | 0.97 |
| 12-04 22:16 | +5 | BNB | DOWN | 0.57 | 0.70 | 0.97 |
| 12-04 22:16 | +10 stop | NEAR | UP | 0.57 | 0.34 | -2.64 |
| 12-04 22:16 | +20 | NEAR | UP | 0.57 | open |  |
| 12-04 22:16 | +15 | NEAR | UP | 0.57 | open |  |
| 12-04 22:16 | +10 | NEAR | UP | 0.56 | open |  |
| 12-04 22:16 | +5 | NEAR | UP | 0.57 | open |  |
| 12-04 22:16 | +10 stop | XRP | DOWN | 0.59 | 0.75 | 1.29 |
| 12-04 22:16 | +20 | XRP | DOWN | 0.60 | open |  |
| 12-04 22:16 | +15 | XRP | DOWN | 0.59 | 0.75 | 1.29 |
| 12-04 22:16 | +10 | XRP | DOWN | 0.59 | 0.75 | 1.29 |
| 12-04 22:16 | +5 | XRP | DOWN | 0.59 | 0.75 | 1.29 |
| 12-04 22:16 | +5 | BTC | DOWN | 0.68 | 0.79 | 0.82 |
| 12-04 22:16 | +5 | DOGE | DOWN | 0.66 | 0.82 | 1.33 |
| 12-04 22:15 | +10 stop | DOGE | DOWN | 0.56 | 0.70 | 1.07 |
| 12-04 22:15 | +20 | DOGE | DOWN | 0.56 | 0.82 | 2.31 |
| 12-04 22:15 | +15 | DOGE | DOWN | 0.56 | 0.82 | 2.31 |
| 12-04 22:15 | +10 | DOGE | DOWN | 0.56 | 0.70 | 1.07 |
| 12-04 22:15 | +5 | DOGE | DOWN | 0.56 | 0.63 | 0.35 |
| 12-04 22:15 | +10 stop | BTC | DOWN | 0.62 | 0.79 | 1.41 |
| 12-04 22:15 | +20 | BTC | DOWN | 0.62 | open |  |
| 12-04 22:15 | +15 | BTC | DOWN | 0.62 | 0.79 | 1.41 |
