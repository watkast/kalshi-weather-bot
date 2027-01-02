# Range-Scalp Bot

*Updated Sat Jan 02 03:43 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 110282 | 96230 | 14052 (292) | 2 | $-29488.02 | -4.3% |
| **+10¢** | 81526 | 65055 | 16471 (364) | 4 | $-28040.34 | -5.5% |
| **+15¢** | 68158 | 50443 | 17715 (459) | 5 | $-25200.44 | -5.9% |
| **+20¢** | 60657 | 42034 | 18623 (563) | 6 | $-22534.69 | -5.9% |
| **+10¢ (15¢ stop)** | 132444 | 132047 | 397 (240) | 0 | $-46481.32 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-02 03:42 | +10 stop | HYPE | UP | 0.65 | 0.79 | 1.12 |
| 01-02 03:42 | +10 stop | ETH | DOWN | 0.67 | 0.81 | 1.14 |
| 01-02 03:42 | +5 | ETH | DOWN | 0.66 | 0.75 | 0.60 |
| 01-02 03:42 | +10 stop | BNB | UP | 0.63 | 0.78 | 1.20 |
| 01-02 03:42 | +10 | BNB | UP | 0.62 | 0.78 | 1.31 |
| 01-02 03:42 | +5 | BNB | UP | 0.61 | 0.66 | 0.17 |
| 01-02 03:41 | +10 stop | XRP | UP | 0.68 | 0.50 | -2.14 |
| 01-02 03:41 | +5 | XRP | UP | 0.53 | 0.61 | 0.45 |
| 01-02 03:41 | +10 stop | ETH | UP | 0.53 | 0.34 | -2.24 |
| 01-02 03:39 | +10 stop | ETH | UP | 0.56 | 0.39 | -2.05 |
| 01-02 03:39 | +10 stop | HYPE | UP | 0.60 | 0.74 | 1.09 |
| 01-02 03:38 | +10 stop | BTC | UP | 0.69 | 0.83 | 1.15 |
| 01-02 03:38 | +10 stop | DOGE | UP | 0.66 | 0.82 | 1.33 |
| 01-02 03:38 | +5 | DOGE | UP | 0.66 | 0.82 | 1.33 |
| 01-02 03:38 | +10 stop | ETH | DOWN | 0.57 | 0.35 | -2.54 |
| 01-02 03:38 | +20 | ETH | DOWN | 0.57 | 0.81 | 2.11 |
| 01-02 03:38 | +15 | ETH | DOWN | 0.59 | 0.75 | 1.29 |
| 01-02 03:38 | +10 | ETH | DOWN | 0.59 | 0.75 | 1.29 |
| 01-02 03:38 | +5 | ETH | DOWN | 0.58 | 0.65 | 0.36 |
| 01-02 03:38 | +5 | XRP | UP | 0.64 | 0.70 | 0.28 |
| 01-02 03:37 | +10 stop | BTC | UP | 0.53 | 0.65 | 0.86 |
| 01-02 03:37 | +10 stop | NEAR | UP | 0.71 | 0.87 | 1.37 |
| 01-02 03:37 | +10 | NEAR | UP | 0.71 | 0.87 | 1.37 |
| 01-02 03:37 | +5 | NEAR | UP | 0.71 | 0.87 | 1.37 |
| 01-02 03:37 | +10 stop | XRP | UP | 0.69 | 0.79 | 0.73 |
| 01-02 03:37 | +5 | SOL | UP | 0.70 | 0.85 | 1.26 |
| 01-02 03:37 | +10 stop | SOL | UP | 0.59 | 0.72 | 0.98 |
| 01-02 03:36 | +10 stop | HYPE | UP | 0.62 | 0.47 | -1.85 |
| 01-02 03:36 | +10 stop | XRP | DOWN | 0.55 | 0.66 | 0.76 |
| 01-02 03:36 | +20 | XRP | DOWN | 0.55 | open |  |
| 01-02 03:36 | +15 | XRP | DOWN | 0.56 | open |  |
| 01-02 03:36 | +10 | XRP | DOWN | 0.58 | open |  |
| 01-02 03:35 | +5 | BTC | DOWN | 0.66 | open |  |
| 01-02 03:35 | +10 stop | SOL | DOWN | 0.70 | 0.54 | -1.93 |
| 01-02 03:35 | +20 | SOL | DOWN | 0.70 | open |  |
| 01-02 03:35 | +15 | SOL | DOWN | 0.70 | open |  |
| 01-02 03:35 | +10 | SOL | DOWN | 0.70 | open |  |
| 01-02 03:34 | +20 | BNB | DOWN | 0.62 | open |  |
| 01-02 03:34 | +10 stop | BTC | DOWN | 0.59 | 0.36 | -2.64 |
| 01-02 03:34 | +10 | BTC | DOWN | 0.59 | open |  |
