# Range-Scalp Bot

*Updated Sat Dec 26 06:21 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 101188 | 88305 | 12883 (263) | 2 | $-26973.48 | -4.2% |
| **+10¢** | 74821 | 59722 | 15099 (321) | 3 | $-25739.37 | -5.5% |
| **+15¢** | 62591 | 46363 | 16228 (405) | 5 | $-23015.66 | -5.9% |
| **+20¢** | 55671 | 38587 | 17084 (504) | 9 | $-20782.75 | -6.0% |
| **+10¢ (15¢ stop)** | 121805 | 121445 | 360 (214) | 2 | $-43429.01 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-26 06:20 | +10 stop | SOL | UP | 0.67 | open |  |
| 12-26 06:20 | +10 | SOL | UP | 0.67 | open |  |
| 12-26 06:20 | +5 | SOL | UP | 0.69 | 0.75 | 0.31 |
| 12-26 06:19 | +5 | ZEC | UP | 0.69 | 0.74 | 0.21 |
| 12-26 06:19 | +10 stop | ETH | UP | 0.70 | open |  |
| 12-26 06:18 | +5 | SOL | UP | 0.57 | 0.66 | 0.56 |
| 12-26 06:18 | +10 stop | DOGE | UP | 0.67 | 0.77 | 0.71 |
| 12-26 06:18 | +20 | DOGE | UP | 0.67 | open |  |
| 12-26 06:18 | +15 | DOGE | UP | 0.67 | open |  |
| 12-26 06:18 | +10 | DOGE | UP | 0.67 | 0.77 | 0.71 |
| 12-26 06:18 | +5 | DOGE | UP | 0.67 | 0.74 | 0.40 |
| 12-26 06:18 | +10 stop | SOL | UP | 0.58 | 0.69 | 0.77 |
| 12-26 06:18 | +10 | SOL | UP | 0.58 | 0.69 | 0.77 |
| 12-26 06:18 | +5 | SOL | UP | 0.58 | 0.63 | 0.15 |
| 12-26 06:18 | +10 stop | NEAR | DOWN | 0.56 | 0.73 | 1.38 |
| 12-26 06:17 | +10 stop | BNB | UP | 0.60 | 0.71 | 0.78 |
| 12-26 06:17 | +20 | BNB | UP | 0.60 | open |  |
| 12-26 06:17 | +15 | BNB | UP | 0.60 | 0.76 | 1.30 |
| 12-26 06:17 | +10 | BNB | UP | 0.60 | 0.71 | 0.78 |
| 12-26 06:17 | +5 | BNB | UP | 0.60 | 0.65 | 0.17 |
| 12-26 06:17 | +10 stop | BTC | UP | 0.60 | 0.71 | 0.78 |
| 12-26 06:17 | +20 | BTC | UP | 0.60 | open |  |
| 12-26 06:17 | +15 | BTC | UP | 0.60 | 0.76 | 1.30 |
| 12-26 06:17 | +10 | BTC | UP | 0.60 | 0.71 | 0.78 |
| 12-26 06:17 | +5 | BTC | UP | 0.60 | 0.67 | 0.37 |
| 12-26 06:17 | +10 stop | ZEC | UP | 0.64 | 0.74 | 0.69 |
| 12-26 06:17 | +20 | ZEC | UP | 0.64 | open |  |
| 12-26 06:17 | +15 | ZEC | UP | 0.64 | open |  |
| 12-26 06:17 | +10 | ZEC | UP | 0.64 | 0.74 | 0.69 |
| 12-26 06:17 | +5 | ZEC | UP | 0.64 | 0.69 | 0.18 |
| 12-26 06:16 | +10 stop | XRP | UP | 0.70 | 0.81 | 0.84 |
| 12-26 06:16 | +20 | XRP | UP | 0.70 | open |  |
| 12-26 06:16 | +15 | XRP | UP | 0.70 | 0.87 | 1.47 |
| 12-26 06:16 | +10 | XRP | UP | 0.70 | 0.81 | 0.84 |
| 12-26 06:16 | +5 | XRP | UP | 0.70 | 0.75 | 0.21 |
| 12-26 06:16 | +10 stop | ETH | DOWN | 0.63 | 0.46 | -2.05 |
| 12-26 06:16 | +20 | ETH | DOWN | 0.63 | open |  |
| 12-26 06:16 | +15 | ETH | DOWN | 0.60 | open |  |
| 12-26 06:16 | +10 | ETH | DOWN | 0.60 | open |  |
| 12-26 06:16 | +5 | ETH | DOWN | 0.60 | open |  |
