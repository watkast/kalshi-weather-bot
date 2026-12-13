# Range-Scalp Bot

*Updated Sun Dec 13 09:56 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 85656 | 74701 | 10955 (214) | 4 | $-23208.84 | -4.3% |
| **+10¢** | 63595 | 50779 | 12816 (267) | 5 | $-21896.98 | -5.5% |
| **+15¢** | 53222 | 39422 | 13800 (336) | 5 | $-19832.14 | -5.9% |
| **+20¢** | 47352 | 32836 | 14516 (411) | 6 | $-17973.10 | -6.1% |
| **+10¢ (15¢ stop)** | 103901 | 103615 | 286 (174) | 1 | $-38208.81 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-13 09:55 | +10 stop | BTC | UP | 0.47 | open |  |
| 12-13 09:55 | +10 stop | SOL | DOWN | 0.69 | 0.81 | 0.94 |
| 12-13 09:55 | +15 | BTC | UP | 0.50 | open |  |
| 12-13 09:55 | +10 | BTC | UP | 0.50 | open |  |
| 12-13 09:55 | +5 | BTC | UP | 0.50 | open |  |
| 12-13 09:55 | +10 stop | BNB | DOWN | 0.57 | 0.69 | 0.87 |
| 12-13 09:55 | +5 | BNB | DOWN | 0.57 | 0.69 | 0.87 |
| 12-13 09:54 | +10 stop | HYPE | UP | 0.69 | 0.52 | -2.08 |
| 12-13 09:53 | +10 stop | HYPE | UP | 0.53 | 0.65 | 0.86 |
| 12-13 09:53 | +10 stop | SOL | UP | 0.54 | 0.32 | -2.54 |
| 12-13 09:53 | +10 stop | BTC | UP | 0.69 | 0.54 | -1.83 |
| 12-13 09:53 | +5 | BTC | UP | 0.69 | 0.77 | 0.52 |
| 12-13 09:52 | +10 stop | BNB | UP | 0.63 | 0.76 | 1.00 |
| 12-13 09:52 | +10 stop | ETH | DOWN | 0.68 | 0.84 | 1.34 |
| 12-13 09:52 | +5 | ETH | DOWN | 0.68 | 0.74 | 0.30 |
| 12-13 09:51 | +10 stop | BNB | DOWN | 0.65 | 0.45 | -2.34 |
| 12-13 09:51 | +10 stop | BTC | UP | 0.48 | 0.68 | 1.66 |
| 12-13 09:50 | +5 | SOL | DOWN | 0.70 | 0.81 | 0.84 |
| 12-13 09:50 | +10 stop | XRP | DOWN | 0.67 | 0.79 | 0.92 |
| 12-13 09:50 | +10 stop | HYPE | DOWN | 0.61 | 0.45 | -1.95 |
| 12-13 09:49 | +10 stop | NEAR | DOWN | 0.56 | 0.25 | -3.42 |
| 12-13 09:49 | +10 stop | SOL | DOWN | 0.64 | 0.49 | -1.85 |
| 12-13 09:49 | +10 stop | ETH | DOWN | 0.60 | 0.71 | 0.78 |
| 12-13 09:47 | +10 stop | XRP | UP | 0.59 | 0.39 | -2.34 |
| 12-13 09:47 | +20 | XRP | UP | 0.59 | open |  |
| 12-13 09:47 | +15 | XRP | UP | 0.59 | open |  |
| 12-13 09:47 | +10 | XRP | UP | 0.59 | open |  |
| 12-13 09:47 | +5 | XRP | UP | 0.59 | open |  |
| 12-13 09:47 | +10 stop | BTC | UP | 0.62 | 0.45 | -2.05 |
| 12-13 09:47 | +10 stop | BNB | UP | 0.68 | 0.49 | -2.24 |
| 12-13 09:47 | +20 | BNB | UP | 0.68 | open |  |
| 12-13 09:47 | +15 | BNB | UP | 0.68 | open |  |
| 12-13 09:47 | +10 | BNB | UP | 0.68 | open |  |
| 12-13 09:47 | +5 | BNB | UP | 0.68 | 0.76 | 0.51 |
| 12-13 09:46 | +10 stop | HYPE | DOWN | 0.70 | 0.49 | -2.45 |
| 12-13 09:46 | +20 | HYPE | DOWN | 0.70 | open |  |
| 12-13 09:46 | +15 | HYPE | DOWN | 0.70 | open |  |
| 12-13 09:46 | +10 | HYPE | DOWN | 0.70 | open |  |
| 12-13 09:46 | +5 | HYPE | DOWN | 0.70 | open |  |
| 12-13 09:46 | +10 stop | SOL | DOWN | 0.65 | 0.49 | -1.94 |
