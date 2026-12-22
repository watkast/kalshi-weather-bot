# Range-Scalp Bot

*Updated Tue Dec 22 03:04 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 95524 | 83336 | 12188 (250) | 4 | $-25574.62 | -4.3% |
| **+10¢** | 70750 | 56492 | 14258 (306) | 5 | $-24181.24 | -5.4% |
| **+15¢** | 59208 | 43869 | 15339 (390) | 5 | $-21665.53 | -5.8% |
| **+20¢** | 52650 | 36518 | 16132 (480) | 7 | $-19513.32 | -5.9% |
| **+10¢ (15¢ stop)** | 115322 | 114991 | 331 (199) | 5 | $-41646.10 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 03:04 | +10 stop | BTC | UP | 0.71 | open |  |
| 12-22 03:04 | +10 stop | NEAR | UP | 0.59 | open |  |
| 12-22 03:04 | +10 | NEAR | UP | 0.59 | open |  |
| 12-22 03:03 | +10 stop | ZEC | UP | 0.70 | open |  |
| 12-22 03:03 | +20 | ZEC | UP | 0.70 | open |  |
| 12-22 03:03 | +15 | ZEC | UP | 0.70 | open |  |
| 12-22 03:03 | +10 | ZEC | UP | 0.70 | open |  |
| 12-22 03:03 | +5 | ZEC | UP | 0.70 | open |  |
| 12-22 03:03 | +10 stop | XRP | UP | 0.64 | open |  |
| 12-22 03:02 | +5 | NEAR | UP | 0.62 | open |  |
| 12-22 03:02 | +5 | BNB | UP | 0.70 | 0.76 | 0.32 |
| 12-22 03:02 | +5 | SOL | UP | 0.62 | 0.67 | 0.17 |
| 12-22 03:02 | +10 stop | ETH | UP | 0.58 | 0.69 | 0.77 |
| 12-22 03:02 | +20 | ETH | UP | 0.58 | open |  |
| 12-22 03:02 | +15 | ETH | UP | 0.58 | 0.75 | 1.38 |
| 12-22 03:02 | +10 | ETH | UP | 0.58 | 0.69 | 0.77 |
| 12-22 03:02 | +5 | ETH | UP | 0.58 | 0.69 | 0.77 |
| 12-22 03:01 | +10 stop | BTC | DOWN | 0.61 | 0.46 | -1.85 |
| 12-22 03:01 | +20 | BTC | DOWN | 0.61 | open |  |
| 12-22 03:01 | +15 | BTC | DOWN | 0.61 | open |  |
| 12-22 03:01 | +10 | BTC | DOWN | 0.61 | open |  |
| 12-22 03:01 | +5 | BTC | DOWN | 0.61 | open |  |
| 12-22 03:01 | +10 stop | DOGE | UP | 0.60 | 0.70 | 0.68 |
| 12-22 03:01 | +20 | DOGE | UP | 0.60 | open |  |
| 12-22 03:01 | +15 | DOGE | UP | 0.60 | 0.76 | 1.30 |
| 12-22 03:01 | +10 | DOGE | UP | 0.60 | 0.70 | 0.68 |
| 12-22 03:01 | +5 | DOGE | UP | 0.60 | 0.70 | 0.68 |
| 12-22 03:01 | +10 stop | SOL | UP | 0.58 | 0.73 | 1.18 |
| 12-22 03:01 | +20 | SOL | UP | 0.58 | 0.80 | 1.90 |
| 12-22 03:01 | +15 | SOL | UP | 0.58 | 0.73 | 1.18 |
| 12-22 03:01 | +10 | SOL | UP | 0.58 | 0.73 | 1.18 |
| 12-22 03:01 | +5 | SOL | UP | 0.58 | 0.63 | 0.15 |
| 12-22 03:01 | +10 stop | NEAR | UP | 0.55 | 0.66 | 0.76 |
| 12-22 03:01 | +20 | NEAR | UP | 0.55 | open |  |
| 12-22 03:01 | +15 | NEAR | UP | 0.55 | open |  |
| 12-22 03:01 | +10 | NEAR | UP | 0.55 | 0.66 | 0.76 |
| 12-22 03:01 | +5 | NEAR | UP | 0.55 | 0.62 | 0.35 |
| 12-22 03:01 | +10 stop | BNB | UP | 0.59 | 0.70 | 0.78 |
| 12-22 03:01 | +20 | BNB | UP | 0.59 | 0.79 | 1.71 |
| 12-22 03:01 | +15 | BNB | UP | 0.59 | 0.76 | 1.40 |
