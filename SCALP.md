# Range-Scalp Bot

*Updated Sat Dec 19 10:22 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 91460 | 79786 | 11674 (235) | 4 | $-24561.56 | -4.3% |
| **+10¢** | 67809 | 54156 | 13653 (292) | 4 | $-23093.42 | -5.4% |
| **+15¢** | 56765 | 42069 | 14696 (373) | 6 | $-20742.14 | -5.8% |
| **+20¢** | 50506 | 35060 | 15446 (457) | 5 | $-18583.43 | -5.9% |
| **+10¢ (15¢ stop)** | 110591 | 110281 | 310 (188) | 0 | $-40118.82 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 10:21 | +10 stop | BTC | DOWN | 0.71 | 0.87 | 1.37 |
| 12-19 10:21 | +10 stop | DOGE | UP | 0.61 | 0.74 | 0.99 |
| 12-19 10:21 | +20 | DOGE | UP | 0.61 | open |  |
| 12-19 10:21 | +15 | DOGE | UP | 0.61 | open |  |
| 12-19 10:21 | +10 | DOGE | UP | 0.60 | 0.70 | 0.68 |
| 12-19 10:21 | +5 | DOGE | UP | 0.60 | 0.70 | 0.68 |
| 12-19 10:20 | +10 stop | BNB | DOWN | 0.66 | 0.76 | 0.71 |
| 12-19 10:19 | +10 stop | BTC | UP | 0.64 | 0.47 | -2.05 |
| 12-19 10:19 | +20 | BTC | UP | 0.64 | open |  |
| 12-19 10:19 | +15 | BTC | UP | 0.64 | open |  |
| 12-19 10:19 | +10 | BTC | UP | 0.64 | open |  |
| 12-19 10:19 | +5 | BTC | UP | 0.65 | open |  |
| 12-19 10:19 | +5 | BNB | UP | 0.59 | open |  |
| 12-19 10:19 | +5 | SOL | UP | 0.66 | open |  |
| 12-19 10:19 | +5 | ETH | UP | 0.71 | open |  |
| 12-19 10:18 | +15 | HYPE | DOWN | 0.71 | open |  |
| 12-19 10:18 | +10 stop | HYPE | DOWN | 0.65 | 0.77 | 0.91 |
| 12-19 10:18 | +10 | HYPE | DOWN | 0.65 | 0.77 | 0.91 |
| 12-19 10:17 | +10 stop | BTC | UP | 0.60 | 0.71 | 0.78 |
| 12-19 10:17 | +10 | BTC | UP | 0.60 | 0.71 | 0.78 |
| 12-19 10:17 | +5 | HYPE | DOWN | 0.62 | 0.68 | 0.27 |
| 12-19 10:17 | +10 stop | SOL | UP | 0.63 | 0.47 | -1.95 |
| 12-19 10:17 | +10 | SOL | UP | 0.63 | open |  |
| 12-19 10:17 | +5 | SOL | UP | 0.63 | 0.68 | 0.17 |
| 12-19 10:17 | +10 stop | BNB | UP | 0.56 | 0.34 | -2.54 |
| 12-19 10:17 | +20 | BNB | UP | 0.56 | open |  |
| 12-19 10:17 | +15 | BNB | UP | 0.56 | open |  |
| 12-19 10:17 | +10 | BNB | UP | 0.56 | open |  |
| 12-19 10:17 | +5 | BNB | UP | 0.57 | 0.63 | 0.25 |
| 12-19 10:17 | +10 stop | ETH | UP | 0.62 | 0.42 | -2.35 |
| 12-19 10:17 | +20 | ETH | UP | 0.62 | open |  |
| 12-19 10:17 | +15 | ETH | UP | 0.62 | open |  |
| 12-19 10:17 | +10 | ETH | UP | 0.62 | open |  |
| 12-19 10:17 | +5 | ETH | UP | 0.62 | 0.67 | 0.17 |
| 12-19 10:17 | +5 | BTC | UP | 0.58 | 0.69 | 0.77 |
| 12-19 10:16 | +10 stop | HYPE | DOWN | 0.49 | 0.60 | 0.75 |
| 12-19 10:16 | +20 | HYPE | DOWN | 0.49 | 0.73 | 2.08 |
| 12-19 10:16 | +15 | HYPE | DOWN | 0.49 | 0.66 | 1.36 |
| 12-19 10:16 | +10 | HYPE | DOWN | 0.50 | 0.60 | 0.65 |
| 12-19 10:16 | +5 | HYPE | DOWN | 0.50 | 0.56 | 0.24 |
