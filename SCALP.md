# Range-Scalp Bot

*Updated Wed Dec 30 12:45 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 106810 | 93190 | 13620 (282) | 6 | $-28618.06 | -4.3% |
| **+10¢** | 78966 | 62998 | 15968 (351) | 7 | $-27275.62 | -5.5% |
| **+15¢** | 66035 | 48871 | 17164 (441) | 8 | $-24456.32 | -5.9% |
| **+20¢** | 58765 | 40712 | 18053 (543) | 8 | $-22003.62 | -6.0% |
| **+10¢ (15¢ stop)** | 128472 | 128085 | 387 (232) | 0 | $-45382.07 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-30 12:42 | +10 stop | XRP | UP | 0.48 | 0.69 | 1.77 |
| 12-30 12:42 | +20 | XRP | UP | 0.50 | 0.72 | 1.87 |
| 12-30 12:42 | +15 | XRP | UP | 0.50 | 0.69 | 1.57 |
| 12-30 12:42 | +10 | XRP | UP | 0.50 | 0.69 | 1.57 |
| 12-30 12:42 | +5 | XRP | UP | 0.50 | 0.69 | 1.57 |
| 12-30 12:42 | +10 stop | XRP | DOWN | 0.33 | 0.64 | 2.77 |
| 12-30 12:42 | +20 | XRP | DOWN | 0.34 | 0.64 | 2.67 |
| 12-30 12:42 | +15 | XRP | DOWN | 0.31 | 0.64 | 2.98 |
| 12-30 12:42 | +10 | XRP | DOWN | 0.28 | 0.64 | 3.28 |
| 12-30 12:42 | +5 | XRP | DOWN | 0.28 | 0.64 | 3.28 |
| 12-30 12:41 | +10 stop | ETH | UP | 0.56 | 0.88 | 2.94 |
| 12-30 12:41 | +10 stop | SOL | DOWN | 0.45 | 0.17 | -3.08 |
| 12-30 12:41 | +15 | SOL | DOWN | 0.45 | open |  |
| 12-30 12:41 | +10 | SOL | DOWN | 0.45 | open |  |
| 12-30 12:41 | +5 | BTC | DOWN | 0.40 | 0.45 | 0.15 |
| 12-30 12:41 | +5 | SOL | DOWN | 0.71 | open |  |
| 12-30 12:41 | +5 | DOGE | DOWN | 0.70 | open |  |
| 12-30 12:40 | +10 stop | HYPE | UP | 0.68 | 0.78 | 0.72 |
| 12-30 12:39 | +10 stop | DOGE | DOWN | 0.57 | 0.72 | 1.17 |
| 12-30 12:39 | +10 | DOGE | DOWN | 0.55 | 0.65 | 0.66 |
| 12-30 12:39 | +5 | DOGE | DOWN | 0.52 | 0.59 | 0.35 |
| 12-30 12:39 | +10 stop | BTC | DOWN | 0.61 | 0.45 | -1.95 |
| 12-30 12:39 | +10 stop | ETH | UP | 0.61 | 0.46 | -1.85 |
| 12-30 12:39 | +5 | BTC | DOWN | 0.62 | 0.67 | 0.17 |
| 12-30 12:39 | +5 | ETH | UP | 0.61 | 0.88 | 2.45 |
| 12-30 12:39 | +10 stop | SOL | DOWN | 0.52 | 0.63 | 0.75 |
| 12-30 12:39 | +15 | SOL | DOWN | 0.54 | 0.72 | 1.47 |
| 12-30 12:39 | +10 | SOL | DOWN | 0.53 | 0.63 | 0.65 |
| 12-30 12:39 | +5 | SOL | DOWN | 0.52 | 0.58 | 0.24 |
| 12-30 12:39 | +5 | ETH | DOWN | 0.41 | 0.57 | 1.25 |
| 12-30 12:37 | +10 stop | ETH | DOWN | 0.67 | 0.40 | -3.03 |
| 12-30 12:37 | +20 | ETH | DOWN | 0.67 | open |  |
| 12-30 12:37 | +15 | ETH | DOWN | 0.67 | open |  |
| 12-30 12:37 | +10 | ETH | DOWN | 0.67 | open |  |
| 12-30 12:37 | +5 | ETH | DOWN | 0.67 | 0.72 | 0.19 |
| 12-30 12:37 | +5 | DOGE | DOWN | 0.69 | 0.75 | 0.31 |
| 12-30 12:36 | +10 stop | BNB | DOWN | 0.71 | 0.56 | -1.83 |
| 12-30 12:36 | +10 | BNB | DOWN | 0.71 | open |  |
| 12-30 12:36 | +5 | BNB | DOWN | 0.71 | open |  |
| 12-30 12:36 | +10 stop | DOGE | DOWN | 0.68 | 0.79 | 0.82 |
