# Range-Scalp Bot

*Updated Wed Dec 30 14:58 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 106961 | 93324 | 13637 (282) | 5 | $-28654.16 | -4.3% |
| **+10¢** | 79074 | 63084 | 15990 (351) | 6 | $-27331.27 | -5.5% |
| **+15¢** | 66126 | 48937 | 17189 (441) | 6 | $-24512.66 | -5.9% |
| **+20¢** | 58845 | 40767 | 18078 (543) | 7 | $-22049.39 | -6.0% |
| **+10¢ (15¢ stop)** | 128636 | 128249 | 387 (232) | 1 | $-45435.33 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-30 14:57 | +5 | HYPE | DOWN | 0.61 | open |  |
| 12-30 14:56 | +10 stop | HYPE | DOWN | 0.65 | open |  |
| 12-30 14:56 | +10 stop | ZEC | UP | 0.65 | 0.46 | -2.24 |
| 12-30 14:56 | +10 stop | HYPE | UP | 0.43 | 0.60 | 1.35 |
| 12-30 14:54 | +10 stop | HYPE | UP | 0.60 | 0.45 | -1.85 |
| 12-30 14:53 | +10 stop | XRP | UP | 0.69 | 0.54 | -1.83 |
| 12-30 14:53 | +10 stop | ZEC | UP | 0.58 | 0.69 | 0.81 |
| 12-30 14:53 | +10 stop | HYPE | DOWN | 0.61 | 0.41 | -2.34 |
| 12-30 14:53 | +15 | HYPE | DOWN | 0.61 | open |  |
| 12-30 14:53 | +10 | HYPE | DOWN | 0.61 | open |  |
| 12-30 14:53 | +5 | HYPE | DOWN | 0.61 | 0.70 | 0.58 |
| 12-30 14:52 | +10 stop | BNB | UP | 0.59 | 0.80 | 1.82 |
| 12-30 14:52 | +10 stop | DOGE | UP | 0.62 | 0.75 | 0.99 |
| 12-30 14:52 | +20 | DOGE | UP | 0.62 | 0.83 | 1.83 |
| 12-30 14:52 | +5 | DOGE | UP | 0.63 | 0.75 | 0.89 |
| 12-30 14:51 | +10 stop | NEAR | UP | 0.69 | 0.50 | -2.22 |
| 12-30 14:51 | +15 | DOGE | UP | 0.65 | 0.83 | 1.54 |
| 12-30 14:51 | +5 | BNB | UP | 0.60 | 0.80 | 1.72 |
| 12-30 14:50 | +10 | DOGE | UP | 0.61 | 0.75 | 1.09 |
| 12-30 14:50 | +5 | DOGE | UP | 0.62 | 0.67 | 0.18 |
| 12-30 14:49 | +10 stop | DOGE | UP | 0.53 | 0.67 | 1.06 |
| 12-30 14:49 | +5 | DOGE | UP | 0.53 | 0.58 | 0.14 |
| 12-30 14:49 | +5 | BTC | DOWN | 0.64 | open |  |
| 12-30 14:49 | +10 stop | NEAR | UP | 0.54 | 0.64 | 0.65 |
| 12-30 14:48 | +10 stop | XRP | DOWN | 0.67 | 0.33 | -3.72 |
| 12-30 14:48 | +5 | ETH | DOWN | 0.63 | open |  |
| 12-30 14:48 | +10 stop | ETH | DOWN | 0.64 | 0.48 | -1.95 |
| 12-30 14:48 | +10 | ETH | DOWN | 0.64 | open |  |
| 12-30 14:48 | +10 stop | BNB | DOWN | 0.54 | 0.36 | -2.15 |
| 12-30 14:48 | +10 | BNB | DOWN | 0.54 | open |  |
| 12-30 14:48 | +5 | BNB | DOWN | 0.54 | 0.60 | 0.25 |
| 12-30 14:48 | +10 stop | ZEC | DOWN | 0.53 | 0.34 | -2.24 |
| 12-30 14:48 | +5 | ETH | DOWN | 0.58 | 0.65 | 0.36 |
| 12-30 14:48 | +10 stop | SOL | DOWN | 0.54 | 0.26 | -3.12 |
| 12-30 14:47 | +10 stop | DOGE | UP | 0.43 | 0.55 | 0.84 |
| 12-30 14:47 | +20 | DOGE | UP | 0.43 | 0.67 | 2.06 |
| 12-30 14:47 | +15 | DOGE | UP | 0.45 | 0.61 | 1.25 |
| 12-30 14:47 | +10 | DOGE | UP | 0.47 | 0.58 | 0.74 |
| 12-30 14:47 | +5 | DOGE | UP | 0.47 | 0.55 | 0.44 |
| 12-30 14:47 | +10 stop | BTC | DOWN | 0.63 | 0.47 | -1.95 |
