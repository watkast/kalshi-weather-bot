# Range-Scalp Bot

*Updated Fri Dec 18 10:14 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 89801 | 78316 | 11485 (230) | 0 | $-24262.39 | -4.3% |
| **+10¢** | 66616 | 53191 | 13425 (286) | 0 | $-22799.22 | -5.4% |
| **+15¢** | 55770 | 41328 | 14442 (363) | 0 | $-20458.86 | -5.8% |
| **+20¢** | 49625 | 34441 | 15184 (446) | 1 | $-18377.99 | -5.9% |
| **+10¢ (15¢ stop)** | 108654 | 108349 | 305 (185) | 0 | $-39466.04 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-18 10:11 | +10 stop | HYPE | DOWN | 0.44 | 0.63 | 1.55 |
| 12-18 10:11 | +20 | HYPE | DOWN | 0.44 | open |  |
| 12-18 10:11 | +15 | HYPE | DOWN | 0.44 | 0.63 | 1.55 |
| 12-18 10:11 | +10 | HYPE | DOWN | 0.44 | 0.63 | 1.55 |
| 12-18 10:11 | +5 | HYPE | DOWN | 0.44 | 0.63 | 1.55 |
| 12-18 10:10 | +10 stop | ZEC | DOWN | 0.71 | 0.87 | 1.37 |
| 12-18 10:10 | +15 | ZEC | DOWN | 0.71 | 0.87 | 1.37 |
| 12-18 10:10 | +10 | ZEC | DOWN | 0.71 | 0.87 | 1.37 |
| 12-18 10:10 | +5 | ZEC | DOWN | 0.71 | 0.77 | 0.32 |
| 12-18 10:07 | +10 stop | NEAR | DOWN | 0.61 | 0.76 | 1.20 |
| 12-18 10:07 | +20 | NEAR | DOWN | 0.61 | 0.88 | 2.45 |
| 12-18 10:07 | +15 | NEAR | DOWN | 0.61 | 0.76 | 1.20 |
| 12-18 10:07 | +10 | NEAR | DOWN | 0.61 | 0.76 | 1.20 |
| 12-18 10:07 | +5 | NEAR | DOWN | 0.61 | 0.70 | 0.58 |
| 12-18 10:06 | +5 | HYPE | UP | 0.67 | 0.77 | 0.71 |
| 12-18 10:06 | +5 | HYPE | UP | 0.60 | 0.66 | 0.26 |
| 12-18 10:04 | +10 stop | HYPE | UP | 0.70 | 0.84 | 1.16 |
| 12-18 10:04 | +10 | HYPE | UP | 0.70 | 0.84 | 1.16 |
| 12-18 10:04 | +5 | HYPE | UP | 0.70 | 0.77 | 0.43 |
| 12-18 10:03 | +10 stop | BTC | DOWN | 0.69 | 0.82 | 1.04 |
| 12-18 10:03 | +20 | BTC | DOWN | 0.69 | 0.89 | 1.78 |
| 12-18 10:03 | +15 | BTC | DOWN | 0.69 | 0.86 | 1.46 |
| 12-18 10:03 | +10 | BTC | DOWN | 0.69 | 0.82 | 1.04 |
| 12-18 10:03 | +5 | BTC | DOWN | 0.69 | 0.82 | 1.04 |
| 12-18 10:02 | +10 stop | ETH | DOWN | 0.69 | 0.84 | 1.25 |
| 12-18 10:02 | +20 | ETH | DOWN | 0.69 | 0.89 | 1.78 |
| 12-18 10:02 | +15 | ETH | DOWN | 0.69 | 0.84 | 1.25 |
| 12-18 10:02 | +10 | ETH | DOWN | 0.69 | 0.84 | 1.25 |
| 12-18 10:02 | +5 | ETH | DOWN | 0.69 | 0.74 | 0.21 |
| 12-18 10:02 | +10 stop | SOL | DOWN | 0.63 | 0.76 | 1.00 |
| 12-18 10:02 | +20 | SOL | DOWN | 0.63 | 0.84 | 1.83 |
| 12-18 10:02 | +15 | SOL | DOWN | 0.63 | 0.79 | 1.31 |
| 12-18 10:02 | +10 | SOL | DOWN | 0.63 | 0.76 | 1.00 |
| 12-18 10:02 | +5 | SOL | DOWN | 0.63 | 0.76 | 1.00 |
| 12-18 10:02 | +10 stop | DOGE | DOWN | 0.63 | 0.77 | 1.10 |
| 12-18 10:02 | +20 | DOGE | DOWN | 0.63 | 0.85 | 1.94 |
| 12-18 10:02 | +15 | DOGE | DOWN | 0.63 | 0.82 | 1.62 |
| 12-18 10:02 | +10 | DOGE | DOWN | 0.63 | 0.77 | 1.10 |
| 12-18 10:02 | +5 | DOGE | DOWN | 0.65 | 0.77 | 0.91 |
| 12-18 10:02 | +10 stop | HYPE | UP | 0.68 | 0.79 | 0.83 |
