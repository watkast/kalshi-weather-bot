# Range-Scalp Bot

*Updated Fri Dec 04 15:05 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 78770 | 68714 | 10056 (177) | 0 | $-21328.91 | -4.3% |
| **+10¢** | 58583 | 46817 | 11766 (223) | 0 | $-20109.85 | -5.5% |
| **+15¢** | 49076 | 36408 | 12668 (284) | 1 | $-18078.87 | -5.9% |
| **+20¢** | 43666 | 30334 | 13332 (355) | 5 | $-16408.34 | -6.0% |
| **+10¢ (15¢ stop)** | 95791 | 95555 | 236 (139) | 0 | $-35582.33 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-04 15:03 | +10 stop | ZEC | DOWN | 0.68 | 0.80 | 0.92 |
| 12-04 15:03 | +10 stop | BTC | UP | 0.52 | 0.35 | -2.04 |
| 12-04 15:01 | +10 stop | XRP | DOWN | 0.67 | 0.77 | 0.71 |
| 12-04 15:01 | +20 | XRP | DOWN | 0.67 | 0.88 | 1.86 |
| 12-04 15:01 | +15 | XRP | DOWN | 0.66 | 0.84 | 1.54 |
| 12-04 15:01 | +10 | XRP | DOWN | 0.65 | 0.77 | 0.91 |
| 12-04 15:01 | +5 | XRP | DOWN | 0.65 | 0.77 | 0.91 |
| 12-04 15:01 | +10 stop | BTC | DOWN | 0.60 | 0.44 | -1.95 |
| 12-04 15:01 | +20 | BTC | DOWN | 0.60 | 0.83 | 2.03 |
| 12-04 15:01 | +15 | BTC | DOWN | 0.63 | 0.83 | 1.73 |
| 12-04 15:01 | +10 | BTC | DOWN | 0.63 | 0.83 | 1.73 |
| 12-04 15:01 | +5 | BTC | DOWN | 0.62 | 0.71 | 0.58 |
| 12-04 15:01 | +10 stop | NEAR | DOWN | 0.66 | 0.76 | 0.71 |
| 12-04 15:01 | +20 | NEAR | DOWN | 0.66 | open |  |
| 12-04 15:01 | +15 | NEAR | DOWN | 0.66 | 0.82 | 1.33 |
| 12-04 15:01 | +10 | NEAR | DOWN | 0.66 | 0.76 | 0.71 |
| 12-04 15:01 | +5 | NEAR | DOWN | 0.66 | 0.72 | 0.29 |
| 12-04 15:01 | +10 stop | HYPE | DOWN | 0.66 | 0.81 | 1.23 |
| 12-04 15:01 | +20 | HYPE | DOWN | 0.66 | open |  |
| 12-04 15:01 | +15 | HYPE | DOWN | 0.66 | 0.81 | 1.23 |
| 12-04 15:01 | +10 | HYPE | DOWN | 0.66 | 0.81 | 1.23 |
| 12-04 15:01 | +5 | HYPE | DOWN | 0.67 | 0.72 | 0.19 |
| 12-04 15:01 | +10 stop | SOL | DOWN | 0.69 | 0.82 | 1.04 |
| 12-04 15:01 | +20 | SOL | DOWN | 0.69 | open |  |
| 12-04 15:01 | +15 | SOL | DOWN | 0.70 | open |  |
| 12-04 15:01 | +10 | SOL | DOWN | 0.70 | 0.82 | 0.94 |
| 12-04 15:01 | +5 | SOL | DOWN | 0.70 | 0.82 | 0.94 |
| 12-04 15:01 | +10 stop | ZEC | DOWN | 0.70 | 0.55 | -1.83 |
| 12-04 15:01 | +20 | ZEC | DOWN | 0.70 | open |  |
| 12-04 15:01 | +15 | ZEC | DOWN | 0.69 | 0.84 | 1.25 |
| 12-04 15:01 | +10 | ZEC | DOWN | 0.69 | 0.80 | 0.83 |
| 12-04 15:01 | +5 | ZEC | DOWN | 0.69 | 0.75 | 0.31 |
| 12-04 15:01 | +10 stop | BNB | DOWN | 0.63 | 0.76 | 1.00 |
| 12-04 15:01 | +20 | BNB | DOWN | 0.63 | 0.88 | 2.25 |
| 12-04 15:01 | +15 | BNB | DOWN | 0.63 | 0.80 | 1.41 |
| 12-04 15:01 | +10 | BNB | DOWN | 0.63 | 0.76 | 1.00 |
| 12-04 15:01 | +5 | BNB | DOWN | 0.63 | 0.76 | 1.00 |
| 12-04 15:01 | +10 stop | ETH | DOWN | 0.66 | 0.79 | 1.02 |
| 12-04 15:01 | +20 | ETH | DOWN | 0.67 | open |  |
| 12-04 15:01 | +15 | ETH | DOWN | 0.67 | 0.85 | 1.55 |
