# Range-Scalp Bot

*Updated Sun Dec 13 10:57 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 85703 | 74735 | 10968 (214) | 3 | $-23266.96 | -4.3% |
| **+10¢** | 63633 | 50802 | 12831 (267) | 4 | $-21963.48 | -5.5% |
| **+15¢** | 53258 | 39443 | 13815 (336) | 4 | $-19890.45 | -6.0% |
| **+20¢** | 47388 | 32857 | 14531 (411) | 4 | $-18024.93 | -6.1% |
| **+10¢ (15¢ stop)** | 103971 | 103685 | 286 (174) | 0 | $-38253.83 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-13 10:56 | +10 stop | NEAR | DOWN | 0.68 | 0.50 | -2.14 |
| 12-13 10:55 | +10 stop | ETH | UP | 0.67 | 0.49 | -2.14 |
| 12-13 10:55 | +10 | ETH | UP | 0.66 | open |  |
| 12-13 10:55 | +5 | ETH | UP | 0.66 | open |  |
| 12-13 10:55 | +10 stop | BNB | UP | 0.68 | 0.48 | -2.34 |
| 12-13 10:55 | +5 | SOL | UP | 0.53 | open |  |
| 12-13 10:54 | +10 stop | SOL | DOWN | 0.53 | 0.76 | 1.99 |
| 12-13 10:54 | +10 stop | DOGE | UP | 0.68 | 0.79 | 0.82 |
| 12-13 10:53 | +10 stop | BNB | UP | 0.70 | 0.90 | 1.84 |
| 12-13 10:52 | +10 stop | DOGE | DOWN | 0.67 | 0.52 | -1.84 |
| 12-13 10:52 | +10 stop | SOL | DOWN | 0.68 | 0.52 | -1.94 |
| 12-13 10:52 | +10 stop | NEAR | DOWN | 0.67 | 0.47 | -2.37 |
| 12-13 10:51 | +10 stop | BNB | UP | 0.54 | 0.66 | 0.86 |
| 12-13 10:51 | +10 stop | XRP | UP | 0.60 | 0.70 | 0.68 |
| 12-13 10:50 | +10 stop | SOL | DOWN | 0.70 | 0.54 | -1.93 |
| 12-13 10:50 | +10 stop | ETH | DOWN | 0.60 | 0.26 | -3.71 |
| 12-13 10:48 | +10 stop | NEAR | DOWN | 0.63 | 0.43 | -2.35 |
| 12-13 10:47 | +10 stop | HYPE | DOWN | 0.61 | 0.77 | 1.30 |
| 12-13 10:47 | +20 | HYPE | DOWN | 0.61 | 0.88 | 2.45 |
| 12-13 10:47 | +15 | HYPE | DOWN | 0.61 | 0.77 | 1.30 |
| 12-13 10:47 | +10 | HYPE | DOWN | 0.61 | 0.77 | 1.30 |
| 12-13 10:47 | +5 | HYPE | DOWN | 0.61 | 0.66 | 0.17 |
| 12-13 10:47 | +10 stop | ZEC | DOWN | 0.67 | 0.79 | 0.92 |
| 12-13 10:47 | +10 stop | SOL | UP | 0.54 | 0.38 | -1.95 |
| 12-13 10:47 | +20 | SOL | UP | 0.54 | open |  |
| 12-13 10:47 | +15 | SOL | UP | 0.54 | open |  |
| 12-13 10:47 | +10 | SOL | UP | 0.54 | open |  |
| 12-13 10:47 | +5 | SOL | UP | 0.54 | 0.59 | 0.15 |
| 12-13 10:46 | +10 stop | BNB | UP | 0.60 | 0.45 | -1.85 |
| 12-13 10:46 | +10 stop | ETH | UP | 0.63 | 0.46 | -2.05 |
| 12-13 10:46 | +20 | ETH | UP | 0.63 | open |  |
| 12-13 10:46 | +15 | ETH | UP | 0.63 | open |  |
| 12-13 10:46 | +10 | ETH | UP | 0.63 | 0.73 | 0.69 |
| 12-13 10:46 | +5 | ETH | UP | 0.63 | 0.73 | 0.69 |
| 12-13 10:46 | +10 stop | BTC | UP | 0.71 | 0.56 | -1.83 |
| 12-13 10:46 | +20 | BTC | UP | 0.71 | 0.95 | 2.20 |
| 12-13 10:46 | +15 | BTC | UP | 0.71 | 0.95 | 2.20 |
| 12-13 10:46 | +10 | BTC | UP | 0.71 | 0.83 | 0.95 |
| 12-13 10:46 | +5 | BTC | UP | 0.71 | 0.76 | 0.22 |
| 12-13 10:46 | +10 stop | DOGE | UP | 0.58 | 0.37 | -2.45 |
