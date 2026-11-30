# Range-Scalp Bot

*Updated Mon Nov 30 13:04 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 76435 | 66646 | 9789 (172) | 4 | $-20867.82 | -4.3% |
| **+10¢** | 56918 | 45488 | 11430 (219) | 7 | $-19517.73 | -5.5% |
| **+15¢** | 47667 | 35365 | 12302 (279) | 7 | $-17506.46 | -5.9% |
| **+20¢** | 42416 | 29472 | 12944 (348) | 7 | $-15848.28 | -6.0% |
| **+10¢ (15¢ stop)** | 93090 | 92861 | 229 (138) | 6 | $-34541.18 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-30 13:04 | +5 | BNB | DOWN | 0.55 | open |  |
| 11-30 13:04 | +5 | ETH | DOWN | 0.63 | 0.68 | 0.17 |
| 11-30 13:04 | +5 | NEAR | DOWN | 0.64 | 0.69 | 0.18 |
| 11-30 13:04 | +10 stop | ETH | DOWN | 0.62 | open |  |
| 11-30 13:03 | +5 | ETH | DOWN | 0.56 | 0.62 | 0.25 |
| 11-30 13:03 | +10 stop | ZEC | UP | 0.61 | open |  |
| 11-30 13:03 | +20 | ZEC | UP | 0.61 | open |  |
| 11-30 13:03 | +15 | ZEC | UP | 0.61 | open |  |
| 11-30 13:03 | +10 | ZEC | UP | 0.61 | open |  |
| 11-30 13:03 | +5 | ZEC | UP | 0.61 | open |  |
| 11-30 13:03 | +5 | NEAR | DOWN | 0.55 | 0.65 | 0.66 |
| 11-30 13:03 | +10 stop | BNB | DOWN | 0.55 | open |  |
| 11-30 13:03 | +5 | BNB | DOWN | 0.55 | 0.60 | 0.15 |
| 11-30 13:03 | +5 | XRP | DOWN | 0.59 | 0.64 | 0.16 |
| 11-30 13:02 | +5 | DOGE | DOWN | 0.63 | open |  |
| 11-30 13:02 | +10 stop | BTC | DOWN | 0.68 | 0.50 | -2.14 |
| 11-30 13:02 | +20 | BTC | DOWN | 0.68 | open |  |
| 11-30 13:02 | +15 | BTC | DOWN | 0.68 | open |  |
| 11-30 13:02 | +10 | BTC | DOWN | 0.68 | open |  |
| 11-30 13:02 | +5 | BTC | DOWN | 0.70 | open |  |
| 11-30 13:01 | +10 stop | BNB | DOWN | 0.64 | 0.74 | 0.69 |
| 11-30 13:01 | +20 | BNB | DOWN | 0.64 | open |  |
| 11-30 13:01 | +15 | BNB | DOWN | 0.65 | open |  |
| 11-30 13:01 | +10 | BNB | DOWN | 0.65 | open |  |
| 11-30 13:01 | +5 | BNB | DOWN | 0.65 | 0.74 | 0.60 |
| 11-30 13:01 | +10 stop | XRP | DOWN | 0.64 | open |  |
| 11-30 13:01 | +20 | XRP | DOWN | 0.64 | open |  |
| 11-30 13:01 | +15 | XRP | DOWN | 0.64 | open |  |
| 11-30 13:01 | +10 | XRP | DOWN | 0.64 | open |  |
| 11-30 13:01 | +5 | XRP | DOWN | 0.64 | 0.70 | 0.28 |
| 11-30 13:01 | +10 stop | DOGE | DOWN | 0.61 | open |  |
| 11-30 13:01 | +20 | DOGE | DOWN | 0.61 | open |  |
| 11-30 13:01 | +15 | DOGE | DOWN | 0.61 | open |  |
| 11-30 13:01 | +10 | DOGE | DOWN | 0.61 | open |  |
| 11-30 13:01 | +5 | DOGE | DOWN | 0.60 | 0.66 | 0.27 |
| 11-30 13:01 | +10 stop | ETH | DOWN | 0.67 | 0.52 | -1.84 |
| 11-30 13:01 | +20 | ETH | DOWN | 0.67 | open |  |
| 11-30 13:01 | +15 | ETH | DOWN | 0.67 | open |  |
| 11-30 13:01 | +10 | ETH | DOWN | 0.67 | open |  |
| 11-30 13:01 | +5 | ETH | DOWN | 0.67 | 0.76 | 0.61 |
