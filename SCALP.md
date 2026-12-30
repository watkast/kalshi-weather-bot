# Range-Scalp Bot

*Updated Wed Dec 30 17:22 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 107162 | 93504 | 13658 (282) | 7 | $-28694.35 | -4.3% |
| **+10¢** | 79215 | 63201 | 16014 (351) | 8 | $-27345.17 | -5.5% |
| **+15¢** | 66246 | 49032 | 17214 (441) | 8 | $-24509.83 | -5.9% |
| **+20¢** | 58953 | 40852 | 18101 (543) | 8 | $-21994.90 | -6.0% |
| **+10¢ (15¢ stop)** | 128870 | 128483 | 387 (232) | 3 | $-45595.29 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-30 17:21 | +5 | HYPE | UP | 0.63 | 0.68 | 0.17 |
| 12-30 17:18 | +10 stop | DOGE | DOWN | 0.70 | open |  |
| 12-30 17:18 | +5 | NEAR | DOWN | 0.59 | open |  |
| 12-30 17:18 | +10 stop | SOL | DOWN | 0.65 | 0.79 | 1.12 |
| 12-30 17:18 | +10 stop | XRP | DOWN | 0.65 | 0.79 | 1.12 |
| 12-30 17:18 | +10 stop | BTC | DOWN | 0.63 | 0.73 | 0.69 |
| 12-30 17:18 | +5 | HYPE | UP | 0.59 | 0.69 | 0.68 |
| 12-30 17:18 | +10 stop | ETH | DOWN | 0.69 | 0.83 | 1.15 |
| 12-30 17:18 | +5 | HYPE | UP | 0.58 | 0.65 | 0.36 |
| 12-30 17:17 | +10 stop | ZEC | UP | 0.55 | open |  |
| 12-30 17:17 | +5 | NEAR | DOWN | 0.49 | 0.60 | 0.75 |
| 12-30 17:16 | +10 stop | BNB | DOWN | 0.52 | 0.62 | 0.65 |
| 12-30 17:16 | +20 | BNB | DOWN | 0.52 | 0.74 | 1.88 |
| 12-30 17:16 | +15 | BNB | DOWN | 0.52 | 0.74 | 1.88 |
| 12-30 17:16 | +10 | BNB | DOWN | 0.52 | 0.62 | 0.65 |
| 12-30 17:16 | +5 | BNB | DOWN | 0.52 | 0.58 | 0.24 |
| 12-30 17:16 | +10 stop | HYPE | UP | 0.65 | open |  |
| 12-30 17:16 | +20 | HYPE | UP | 0.65 | open |  |
| 12-30 17:16 | +15 | HYPE | UP | 0.65 | open |  |
| 12-30 17:16 | +10 | HYPE | UP | 0.65 | open |  |
| 12-30 17:16 | +5 | HYPE | UP | 0.65 | 0.72 | 0.39 |
| 12-30 17:15 | +10 stop | BTC | UP | 0.64 | 0.49 | -1.85 |
| 12-30 17:15 | +20 | BTC | UP | 0.64 | open |  |
| 12-30 17:15 | +15 | BTC | UP | 0.64 | open |  |
| 12-30 17:15 | +10 | BTC | UP | 0.64 | open |  |
| 12-30 17:15 | +5 | BTC | UP | 0.64 | open |  |
| 12-30 17:15 | +10 stop | DOGE | UP | 0.60 | 0.35 | -2.83 |
| 12-30 17:15 | +20 | DOGE | UP | 0.60 | open |  |
| 12-30 17:15 | +15 | DOGE | UP | 0.60 | open |  |
| 12-30 17:15 | +10 | DOGE | UP | 0.60 | open |  |
| 12-30 17:15 | +5 | DOGE | UP | 0.60 | open |  |
| 12-30 17:15 | +10 stop | ETH | UP | 0.64 | 0.44 | -2.35 |
| 12-30 17:15 | +20 | ETH | UP | 0.64 | open |  |
| 12-30 17:15 | +15 | ETH | UP | 0.64 | open |  |
| 12-30 17:15 | +10 | ETH | UP | 0.64 | open |  |
| 12-30 17:15 | +5 | ETH | UP | 0.64 | open |  |
| 12-30 17:15 | +10 stop | NEAR | DOWN | 0.59 | 0.41 | -2.14 |
| 12-30 17:15 | +20 | NEAR | DOWN | 0.59 | open |  |
| 12-30 17:15 | +15 | NEAR | DOWN | 0.59 | open |  |
| 12-30 17:15 | +10 | NEAR | DOWN | 0.59 | open |  |
