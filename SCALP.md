# Range-Scalp Bot

*Updated Thu Dec 17 21:21 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 88907 | 77534 | 11373 (229) | 2 | $-24019.67 | -4.3% |
| **+10¢** | 65957 | 52659 | 13298 (285) | 4 | $-22601.04 | -5.5% |
| **+15¢** | 55213 | 40906 | 14307 (362) | 6 | $-20302.53 | -5.9% |
| **+20¢** | 49136 | 34091 | 15045 (443) | 7 | $-18281.51 | -5.9% |
| **+10¢ (15¢ stop)** | 107626 | 107322 | 304 (185) | 4 | $-39178.76 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 21:20 | +10 stop | BNB | DOWN | 0.61 | open |  |
| 12-17 21:20 | +10 | BNB | DOWN | 0.61 | open |  |
| 12-17 21:20 | +5 | BNB | DOWN | 0.61 | 0.69 | 0.48 |
| 12-17 21:19 | +5 | ZEC | DOWN | 0.66 | 0.72 | 0.29 |
| 12-17 21:19 | +5 | SOL | DOWN | 0.65 | open |  |
| 12-17 21:18 | +10 stop | BNB | DOWN | 0.69 | 0.79 | 0.73 |
| 12-17 21:18 | +20 | BNB | DOWN | 0.69 | open |  |
| 12-17 21:18 | +15 | BNB | DOWN | 0.69 | open |  |
| 12-17 21:18 | +10 | BNB | DOWN | 0.69 | 0.79 | 0.73 |
| 12-17 21:18 | +5 | BNB | DOWN | 0.69 | 0.75 | 0.31 |
| 12-17 21:17 | +10 stop | ETH | DOWN | 0.66 | 0.76 | 0.71 |
| 12-17 21:17 | +20 | ETH | DOWN | 0.66 | open |  |
| 12-17 21:17 | +15 | ETH | DOWN | 0.66 | open |  |
| 12-17 21:17 | +10 | ETH | DOWN | 0.66 | 0.76 | 0.71 |
| 12-17 21:17 | +5 | ETH | DOWN | 0.66 | 0.76 | 0.71 |
| 12-17 21:17 | +10 stop | BTC | DOWN | 0.65 | 0.75 | 0.70 |
| 12-17 21:17 | +20 | BTC | DOWN | 0.65 | open |  |
| 12-17 21:17 | +15 | BTC | DOWN | 0.65 | open |  |
| 12-17 21:17 | +10 | BTC | DOWN | 0.65 | 0.75 | 0.70 |
| 12-17 21:17 | +5 | BTC | DOWN | 0.65 | 0.74 | 0.60 |
| 12-17 21:17 | +10 stop | DOGE | DOWN | 0.67 | open |  |
| 12-17 21:17 | +10 stop | SOL | DOWN | 0.68 | open |  |
| 12-17 21:17 | +20 | SOL | DOWN | 0.68 | open |  |
| 12-17 21:17 | +15 | SOL | DOWN | 0.68 | open |  |
| 12-17 21:17 | +10 | SOL | DOWN | 0.68 | open |  |
| 12-17 21:17 | +5 | SOL | DOWN | 0.68 | 0.74 | 0.30 |
| 12-17 21:16 | +10 stop | NEAR | DOWN | 0.69 | 0.84 | 1.25 |
| 12-17 21:16 | +20 | NEAR | DOWN | 0.69 | open |  |
| 12-17 21:16 | +15 | NEAR | DOWN | 0.69 | 0.84 | 1.25 |
| 12-17 21:16 | +10 | NEAR | DOWN | 0.69 | 0.84 | 1.25 |
| 12-17 21:16 | +5 | NEAR | DOWN | 0.69 | 0.84 | 1.25 |
| 12-17 21:16 | +10 stop | HYPE | DOWN | 0.67 | 0.86 | 1.65 |
| 12-17 21:16 | +20 | HYPE | DOWN | 0.66 | 0.86 | 1.75 |
| 12-17 21:16 | +15 | HYPE | DOWN | 0.66 | 0.86 | 1.75 |
| 12-17 21:16 | +10 | HYPE | DOWN | 0.66 | 0.86 | 1.75 |
| 12-17 21:16 | +5 | HYPE | DOWN | 0.66 | 0.73 | 0.40 |
| 12-17 21:16 | +10 stop | ZEC | DOWN | 0.70 | open |  |
| 12-17 21:16 | +20 | ZEC | DOWN | 0.70 | open |  |
| 12-17 21:16 | +15 | ZEC | DOWN | 0.70 | open |  |
| 12-17 21:16 | +10 | ZEC | DOWN | 0.70 | open |  |
