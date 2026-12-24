# Range-Scalp Bot

*Updated Thu Dec 24 14:04 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 98814 | 86215 | 12599 (253) | 3 | $-26516.36 | -4.3% |
| **+10¢** | 73122 | 58363 | 14759 (309) | 1 | $-25228.12 | -5.5% |
| **+15¢** | 61211 | 45347 | 15864 (393) | 2 | $-22526.49 | -5.9% |
| **+20¢** | 54426 | 37735 | 16691 (487) | 6 | $-20340.79 | -6.0% |
| **+10¢ (15¢ stop)** | 119140 | 118797 | 343 (203) | 2 | $-42820.96 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-24 14:04 | +5 | NEAR | DOWN | 0.71 | open |  |
| 12-24 14:03 | +10 stop | SOL | DOWN | 0.54 | open |  |
| 12-24 14:03 | +20 | SOL | DOWN | 0.54 | open |  |
| 12-24 14:03 | +15 | SOL | DOWN | 0.55 | open |  |
| 12-24 14:03 | +10 | SOL | DOWN | 0.54 | open |  |
| 12-24 14:03 | +5 | SOL | DOWN | 0.54 | open |  |
| 12-24 14:03 | +5 | HYPE | DOWN | 0.71 | open |  |
| 12-24 14:03 | +10 stop | HYPE | DOWN | 0.71 | open |  |
| 12-24 14:02 | +10 stop | NEAR | DOWN | 0.59 | 0.71 | 0.88 |
| 12-24 14:02 | +20 | NEAR | DOWN | 0.60 | open |  |
| 12-24 14:02 | +15 | NEAR | DOWN | 0.60 | open |  |
| 12-24 14:02 | +10 | NEAR | DOWN | 0.60 | 0.71 | 0.78 |
| 12-24 14:02 | +5 | NEAR | DOWN | 0.60 | 0.65 | 0.17 |
| 12-24 14:01 | +10 stop | BNB | DOWN | 0.61 | 0.71 | 0.68 |
| 12-24 14:01 | +20 | BNB | DOWN | 0.60 | open |  |
| 12-24 14:01 | +15 | BNB | DOWN | 0.61 | 0.76 | 1.20 |
| 12-24 14:01 | +10 | BNB | DOWN | 0.61 | 0.71 | 0.68 |
| 12-24 14:01 | +5 | BNB | DOWN | 0.61 | 0.67 | 0.27 |
| 12-24 14:01 | +10 stop | BTC | DOWN | 0.64 | 0.75 | 0.79 |
| 12-24 14:01 | +20 | BTC | DOWN | 0.64 | 0.85 | 1.84 |
| 12-24 14:01 | +15 | BTC | DOWN | 0.63 | 0.81 | 1.52 |
| 12-24 14:01 | +10 | BTC | DOWN | 0.63 | 0.75 | 0.89 |
| 12-24 14:01 | +5 | BTC | DOWN | 0.64 | 0.72 | 0.48 |
| 12-24 14:01 | +10 stop | DOGE | DOWN | 0.61 | 0.74 | 0.99 |
| 12-24 14:01 | +20 | DOGE | DOWN | 0.61 | open |  |
| 12-24 14:01 | +15 | DOGE | DOWN | 0.61 | 0.77 | 1.30 |
| 12-24 14:01 | +10 | DOGE | DOWN | 0.61 | 0.74 | 0.99 |
| 12-24 14:01 | +5 | DOGE | DOWN | 0.61 | 0.68 | 0.37 |
| 12-24 14:01 | +10 stop | ETH | DOWN | 0.69 | 0.84 | 1.25 |
| 12-24 14:01 | +20 | ETH | DOWN | 0.69 | open |  |
| 12-24 14:01 | +15 | ETH | DOWN | 0.69 | 0.84 | 1.25 |
| 12-24 14:01 | +10 | ETH | DOWN | 0.69 | 0.84 | 1.25 |
| 12-24 14:01 | +5 | ETH | DOWN | 0.69 | 0.74 | 0.21 |
| 12-24 14:01 | +10 stop | HYPE | DOWN | 0.56 | 0.66 | 0.66 |
| 12-24 14:01 | +20 | HYPE | DOWN | 0.57 | open |  |
| 12-24 14:01 | +15 | HYPE | DOWN | 0.57 | 0.73 | 1.28 |
| 12-24 14:01 | +10 | HYPE | DOWN | 0.57 | 0.67 | 0.66 |
| 12-24 14:01 | +5 | HYPE | DOWN | 0.59 | 0.66 | 0.37 |
| 12-24 14:01 | +10 stop | ZEC | DOWN | 0.67 | 0.80 | 1.02 |
| 12-24 14:01 | +20 | ZEC | DOWN | 0.67 | 0.90 | 2.08 |
