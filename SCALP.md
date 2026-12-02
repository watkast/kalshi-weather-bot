# Range-Scalp Bot

*Updated Wed Dec 02 00:26 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 77319 | 67427 | 9892 (172) | 4 | $-21079.72 | -4.3% |
| **+10¢** | 57551 | 45989 | 11562 (219) | 4 | $-19774.04 | -5.5% |
| **+15¢** | 48200 | 35749 | 12451 (279) | 4 | $-17805.40 | -5.9% |
| **+20¢** | 42888 | 29784 | 13104 (349) | 5 | $-16160.71 | -6.0% |
| **+10¢ (15¢ stop)** | 94159 | 93930 | 229 (138) | 0 | $-34993.21 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-02 00:25 | +10 stop | ETH | UP | 0.20 | 0.62 | 3.91 |
| 12-02 00:25 | +5 | ETH | UP | 0.19 | 0.62 | 4.04 |
| 12-02 00:24 | +5 | ETH | UP | 0.50 | 0.62 | 0.85 |
| 12-02 00:24 | +10 stop | SOL | DOWN | 0.68 | 0.88 | 1.76 |
| 12-02 00:23 | +10 stop | DOGE | DOWN | 0.62 | 0.93 | 2.88 |
| 12-02 00:23 | +10 stop | ETH | DOWN | 0.54 | 0.37 | -2.05 |
| 12-02 00:23 | +15 | ETH | DOWN | 0.53 | 0.82 | 2.61 |
| 12-02 00:23 | +10 | ETH | DOWN | 0.52 | 0.82 | 2.71 |
| 12-02 00:23 | +5 | ETH | DOWN | 0.53 | 0.61 | 0.45 |
| 12-02 00:21 | +10 stop | ETH | DOWN | 0.69 | 0.79 | 0.73 |
| 12-02 00:21 | +10 | ETH | DOWN | 0.69 | 0.79 | 0.73 |
| 12-02 00:21 | +5 | ETH | DOWN | 0.69 | 0.79 | 0.73 |
| 12-02 00:20 | +10 stop | SOL | DOWN | 0.63 | 0.77 | 1.10 |
| 12-02 00:20 | +5 | XRP | UP | 0.62 | open |  |
| 12-02 00:20 | +5 | DOGE | UP | 0.60 | open |  |
| 12-02 00:20 | +10 stop | HYPE | DOWN | 0.66 | 0.76 | 0.71 |
| 12-02 00:19 | +5 | XRP | UP | 0.58 | 0.67 | 0.56 |
| 12-02 00:19 | +5 | DOGE | UP | 0.61 | 0.66 | 0.17 |
| 12-02 00:19 | +10 stop | SOL | UP | 0.59 | 0.40 | -2.24 |
| 12-02 00:19 | +5 | NEAR | DOWN | 0.62 | 0.67 | 0.17 |
| 12-02 00:18 | +5 | ETH | DOWN | 0.61 | 0.73 | 0.89 |
| 12-02 00:17 | +10 stop | ETH | DOWN | 0.65 | 0.76 | 0.81 |
| 12-02 00:17 | +20 | ETH | DOWN | 0.66 | open |  |
| 12-02 00:17 | +15 | ETH | DOWN | 0.66 | 0.83 | 1.44 |
| 12-02 00:17 | +10 | ETH | DOWN | 0.66 | 0.76 | 0.71 |
| 12-02 00:17 | +5 | ETH | DOWN | 0.66 | 0.71 | 0.19 |
| 12-02 00:17 | +10 stop | BTC | DOWN | 0.69 | 0.83 | 1.15 |
| 12-02 00:17 | +20 | BTC | DOWN | 0.69 | 0.90 | 1.88 |
| 12-02 00:17 | +15 | BTC | DOWN | 0.69 | 0.85 | 1.36 |
| 12-02 00:17 | +10 | BTC | DOWN | 0.69 | 0.83 | 1.15 |
| 12-02 00:17 | +5 | BTC | DOWN | 0.69 | 0.75 | 0.31 |
| 12-02 00:17 | +10 stop | BNB | DOWN | 0.70 | 0.87 | 1.47 |
| 12-02 00:17 | +20 | BNB | DOWN | 0.70 | 0.90 | 1.78 |
| 12-02 00:17 | +15 | BNB | DOWN | 0.70 | 0.87 | 1.47 |
| 12-02 00:17 | +10 | BNB | DOWN | 0.70 | 0.87 | 1.47 |
| 12-02 00:17 | +5 | BNB | DOWN | 0.70 | 0.77 | 0.42 |
| 12-02 00:17 | +10 stop | SOL | UP | 0.61 | 0.46 | -1.85 |
| 12-02 00:17 | +20 | SOL | UP | 0.61 | open |  |
| 12-02 00:17 | +15 | SOL | UP | 0.61 | open |  |
| 12-02 00:17 | +10 | SOL | UP | 0.61 | open |  |
