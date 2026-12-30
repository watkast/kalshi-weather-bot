# Range-Scalp Bot

*Updated Wed Dec 30 20:10 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 107225 | 93556 | 13669 (282) | 6 | $-28733.51 | -4.3% |
| **+10¢** | 79255 | 63228 | 16027 (351) | 7 | $-27396.00 | -5.5% |
| **+15¢** | 66280 | 49052 | 17228 (441) | 7 | $-24561.43 | -5.9% |
| **+20¢** | 58985 | 40870 | 18115 (543) | 7 | $-22044.47 | -6.0% |
| **+10¢ (15¢ stop)** | 128958 | 128570 | 388 (233) | 4 | $-45632.17 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-30 20:10 | +10 stop | BTC | UP | 0.51 | open |  |
| 12-30 20:10 | +5 | BTC | UP | 0.51 | open |  |
| 12-30 20:10 | +10 stop | DOGE | UP | 0.59 | open |  |
| 12-30 20:10 | +10 stop | ZEC | DOWN | 0.65 | open |  |
| 12-30 20:10 | +20 | ZEC | DOWN | 0.65 | open |  |
| 12-30 20:10 | +15 | ZEC | DOWN | 0.65 | open |  |
| 12-30 20:10 | +10 | ZEC | DOWN | 0.65 | open |  |
| 12-30 20:10 | +5 | ZEC | DOWN | 0.65 | open |  |
| 12-30 20:09 | +10 stop | ETH | DOWN | 0.70 | 0.53 | -2.03 |
| 12-30 20:09 | +10 stop | HYPE | UP | 0.69 | open |  |
| 12-30 20:09 | +5 | HYPE | UP | 0.69 | open |  |
| 12-30 20:09 | +10 stop | BTC | DOWN | 0.69 | 0.40 | -3.22 |
| 12-30 20:07 | +10 stop | HYPE | UP | 0.58 | 0.68 | 0.66 |
| 12-30 20:07 | +5 | HYPE | UP | 0.58 | 0.68 | 0.66 |
| 12-30 20:07 | +10 stop | BTC | UP | 0.55 | 0.38 | -2.05 |
| 12-30 20:07 | +10 stop | ZEC | DOWN | 0.68 | 0.81 | 1.03 |
| 12-30 20:07 | +5 | ZEC | DOWN | 0.68 | 0.81 | 1.03 |
| 12-30 20:06 | +10 stop | BNB | DOWN | 0.59 | 0.71 | 0.88 |
| 12-30 20:06 | +10 stop | DOGE | DOWN | 0.68 | 0.82 | 1.13 |
| 12-30 20:06 | +10 stop | HYPE | UP | 0.62 | 0.72 | 0.68 |
| 12-30 20:06 | +5 | HYPE | UP | 0.62 | 0.72 | 0.68 |
| 12-30 20:06 | +10 stop | SOL | UP | 0.66 | 0.77 | 0.81 |
| 12-30 20:06 | +10 | SOL | UP | 0.66 | 0.77 | 0.81 |
| 12-30 20:06 | +5 | SOL | UP | 0.67 | 0.77 | 0.66 |
| 12-30 20:06 | +5 | ZEC | DOWN | 0.69 | 0.74 | 0.21 |
| 12-30 20:05 | +10 stop | BNB | DOWN | 0.47 | 0.58 | 0.74 |
| 12-30 20:05 | +10 stop | BTC | DOWN | 0.47 | 0.59 | 0.85 |
| 12-30 20:05 | +10 stop | XRP | DOWN | 0.66 | 0.79 | 1.02 |
| 12-30 20:05 | +10 stop | NEAR | DOWN | 0.57 | 0.70 | 0.97 |
| 12-30 20:04 | +5 | SOL | UP | 0.62 | 0.71 | 0.59 |
| 12-30 20:04 | +5 | HYPE | UP | 0.71 | 0.77 | 0.32 |
| 12-30 20:04 | +10 stop | ETH | UP | 0.56 | 0.37 | -2.25 |
| 12-30 20:04 | +10 stop | HYPE | UP | 0.64 | 0.77 | 1.00 |
| 12-30 20:03 | +5 | HYPE | UP | 0.63 | 0.69 | 0.28 |
| 12-30 20:03 | +10 stop | BNB | DOWN | 0.59 | 0.39 | -2.34 |
| 12-30 20:03 | +10 stop | BTC | DOWN | 0.64 | 0.43 | -2.45 |
| 12-30 20:03 | +5 | ETH | DOWN | 0.62 | open |  |
| 12-30 20:03 | +10 stop | XRP | DOWN | 0.64 | 0.47 | -2.05 |
| 12-30 20:02 | +10 stop | ETH | DOWN | 0.58 | 0.40 | -2.15 |
| 12-30 20:02 | +20 | ETH | DOWN | 0.57 | open |  |
