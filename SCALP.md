# Range-Scalp Bot

*Updated Tue Dec 22 04:26 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 95603 | 83399 | 12204 (250) | 2 | $-25647.16 | -4.3% |
| **+10¢** | 70811 | 56536 | 14275 (306) | 3 | $-24244.64 | -5.4% |
| **+15¢** | 59259 | 43903 | 15356 (390) | 3 | $-21721.69 | -5.8% |
| **+20¢** | 52697 | 36547 | 16150 (480) | 4 | $-19564.08 | -5.9% |
| **+10¢ (15¢ stop)** | 115431 | 115100 | 331 (199) | 1 | $-41695.88 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 04:24 | +10 stop | XRP | DOWN | 0.67 | 0.78 | 0.81 |
| 12-22 04:23 | +10 stop | XRP | DOWN | 0.60 | 0.74 | 1.09 |
| 12-22 04:21 | +10 stop | HYPE | UP | 0.64 | open |  |
| 12-22 04:21 | +10 stop | DOGE | UP | 0.61 | 0.42 | -2.23 |
| 12-22 04:21 | +10 stop | XRP | UP | 0.56 | 0.37 | -2.25 |
| 12-22 04:17 | +10 stop | XRP | DOWN | 0.66 | 0.50 | -1.94 |
| 12-22 04:17 | +10 stop | DOGE | DOWN | 0.57 | 0.42 | -1.86 |
| 12-22 04:17 | +20 | DOGE | DOWN | 0.57 | open |  |
| 12-22 04:17 | +15 | DOGE | DOWN | 0.57 | 0.73 | 1.28 |
| 12-22 04:17 | +10 | DOGE | DOWN | 0.57 | 0.70 | 0.97 |
| 12-22 04:17 | +5 | DOGE | DOWN | 0.57 | 0.70 | 0.97 |
| 12-22 04:16 | +5 | BTC | DOWN | 0.71 | 0.77 | 0.32 |
| 12-22 04:16 | +10 stop | HYPE | DOWN | 0.68 | 0.45 | -2.64 |
| 12-22 04:16 | +20 | HYPE | DOWN | 0.68 | open |  |
| 12-22 04:16 | +15 | HYPE | DOWN | 0.68 | open |  |
| 12-22 04:16 | +10 | HYPE | DOWN | 0.68 | open |  |
| 12-22 04:16 | +5 | HYPE | DOWN | 0.68 | open |  |
| 12-22 04:16 | +10 stop | ETH | DOWN | 0.68 | 0.82 | 1.13 |
| 12-22 04:16 | +20 | ETH | DOWN | 0.68 | 0.88 | 1.76 |
| 12-22 04:16 | +15 | ETH | DOWN | 0.68 | 0.83 | 1.24 |
| 12-22 04:16 | +10 | ETH | DOWN | 0.68 | 0.82 | 1.13 |
| 12-22 04:16 | +5 | ETH | DOWN | 0.68 | 0.74 | 0.30 |
| 12-22 04:16 | +10 stop | SOL | DOWN | 0.67 | 0.77 | 0.71 |
| 12-22 04:16 | +20 | SOL | DOWN | 0.67 | 0.88 | 1.86 |
| 12-22 04:16 | +15 | SOL | DOWN | 0.67 | 0.88 | 1.86 |
| 12-22 04:16 | +10 | SOL | DOWN | 0.67 | 0.77 | 0.71 |
| 12-22 04:16 | +5 | SOL | DOWN | 0.67 | 0.73 | 0.30 |
| 12-22 04:16 | +5 | BNB | DOWN | 0.68 | 0.81 | 1.03 |
| 12-22 04:16 | +20 | ZEC | DOWN | 0.71 | 0.94 | 2.09 |
| 12-22 04:16 | +15 | ZEC | DOWN | 0.71 | 0.89 | 1.58 |
| 12-22 04:16 | +10 | ZEC | DOWN | 0.71 | 0.84 | 1.05 |
| 12-22 04:16 | +5 | ZEC | DOWN | 0.71 | 0.77 | 0.32 |
| 12-22 04:15 | +5 | XRP | UP | 0.65 | open |  |
| 12-22 04:15 | +10 stop | BTC | DOWN | 0.58 | 0.69 | 0.77 |
| 12-22 04:15 | +20 | BTC | DOWN | 0.58 | 0.84 | 2.32 |
| 12-22 04:15 | +15 | BTC | DOWN | 0.58 | 0.77 | 1.59 |
| 12-22 04:15 | +10 | BTC | DOWN | 0.58 | 0.69 | 0.77 |
| 12-22 04:15 | +5 | BTC | DOWN | 0.58 | 0.66 | 0.46 |
| 12-22 04:15 | +10 stop | XRP | UP | 0.58 | 0.39 | -2.25 |
| 12-22 04:15 | +20 | XRP | UP | 0.58 | open |  |
