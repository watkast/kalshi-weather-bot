# Range-Scalp Bot

*Updated Wed Dec 30 15:39 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 107023 | 93380 | 13643 (282) | 3 | $-28658.11 | -4.3% |
| **+10¢** | 79119 | 63120 | 15999 (351) | 2 | $-27340.73 | -5.5% |
| **+15¢** | 66164 | 48966 | 17198 (441) | 2 | $-24517.86 | -5.9% |
| **+20¢** | 58880 | 40795 | 18085 (543) | 2 | $-22021.54 | -6.0% |
| **+10¢ (15¢ stop)** | 128704 | 128317 | 387 (232) | 0 | $-45476.43 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-30 15:34 | +10 stop | NEAR | DOWN | 0.64 | 0.82 | 1.52 |
| 12-30 15:34 | +20 | NEAR | DOWN | 0.64 | 0.87 | 2.05 |
| 12-30 15:34 | +15 | NEAR | DOWN | 0.64 | 0.82 | 1.52 |
| 12-30 15:34 | +10 | NEAR | DOWN | 0.63 | 0.73 | 0.71 |
| 12-30 15:34 | +5 | NEAR | DOWN | 0.63 | 0.73 | 0.71 |
| 12-30 15:34 | +10 stop | ZEC | DOWN | 0.71 | 0.82 | 0.84 |
| 12-30 15:33 | +10 stop | ETH | DOWN | 0.60 | 0.93 | 3.12 |
| 12-30 15:33 | +10 stop | HYPE | DOWN | 0.61 | 0.73 | 0.89 |
| 12-30 15:33 | +5 | ETH | DOWN | 0.66 | 0.93 | 2.53 |
| 12-30 15:33 | +10 stop | BNB | DOWN | 0.66 | 0.78 | 0.91 |
| 12-30 15:33 | +20 | BNB | DOWN | 0.67 | 0.91 | 2.20 |
| 12-30 15:33 | +15 | BNB | DOWN | 0.67 | 0.83 | 1.34 |
| 12-30 15:33 | +10 | BNB | DOWN | 0.67 | 0.78 | 0.81 |
| 12-30 15:33 | +5 | BNB | DOWN | 0.67 | 0.78 | 0.81 |
| 12-30 15:33 | +10 stop | DOGE | DOWN | 0.65 | 0.82 | 1.43 |
| 12-30 15:33 | +20 | DOGE | DOWN | 0.65 | 0.90 | 2.27 |
| 12-30 15:33 | +15 | DOGE | DOWN | 0.65 | 0.82 | 1.43 |
| 12-30 15:33 | +10 | DOGE | DOWN | 0.65 | 0.82 | 1.43 |
| 12-30 15:33 | +5 | DOGE | DOWN | 0.65 | 0.82 | 1.43 |
| 12-30 15:33 | +10 stop | SOL | DOWN | 0.62 | 0.75 | 0.99 |
| 12-30 15:32 | +5 | BTC | UP | 0.66 | open |  |
| 12-30 15:32 | +10 stop | ZEC | UP | 0.60 | 0.41 | -2.20 |
| 12-30 15:32 | +20 | ZEC | UP | 0.60 | open |  |
| 12-30 15:32 | +15 | ZEC | UP | 0.60 | open |  |
| 12-30 15:32 | +10 | ZEC | UP | 0.60 | open |  |
| 12-30 15:32 | +5 | ZEC | UP | 0.59 | open |  |
| 12-30 15:31 | +5 | HYPE | UP | 0.65 | open |  |
| 12-30 15:31 | +10 stop | HYPE | UP | 0.54 | 0.36 | -2.15 |
| 12-30 15:31 | +20 | HYPE | UP | 0.54 | open |  |
| 12-30 15:31 | +15 | HYPE | UP | 0.54 | open |  |
| 12-30 15:31 | +10 | HYPE | UP | 0.54 | open |  |
| 12-30 15:31 | +5 | HYPE | UP | 0.54 | 0.63 | 0.55 |
| 12-30 15:31 | +10 stop | BTC | DOWN | 0.46 | 0.56 | 0.64 |
| 12-30 15:31 | +20 | BTC | DOWN | 0.48 | 0.87 | 3.64 |
| 12-30 15:31 | +15 | BTC | DOWN | 0.48 | 0.87 | 3.64 |
| 12-30 15:31 | +10 | BTC | DOWN | 0.48 | 0.87 | 3.64 |
| 12-30 15:31 | +5 | BTC | DOWN | 0.49 | 0.54 | 0.14 |
| 12-30 15:31 | +10 stop | ETH | DOWN | 0.54 | 0.65 | 0.76 |
| 12-30 15:31 | +20 | ETH | DOWN | 0.54 | 0.93 | 3.71 |
| 12-30 15:31 | +15 | ETH | DOWN | 0.54 | 0.69 | 1.17 |
