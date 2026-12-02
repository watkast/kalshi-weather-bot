# Range-Scalp Bot

*Updated Wed Dec 02 23:38 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 77743 | 67794 | 9949 (172) | 4 | $-21233.11 | -4.3% |
| **+10¢** | 57853 | 46220 | 11633 (219) | 4 | $-19971.80 | -5.5% |
| **+15¢** | 48452 | 35924 | 12528 (279) | 4 | $-18010.10 | -5.9% |
| **+20¢** | 43109 | 29926 | 13183 (350) | 5 | $-16345.89 | -6.0% |
| **+10¢ (15¢ stop)** | 94670 | 94441 | 229 (138) | 2 | $-35182.86 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-02 23:38 | +10 stop | SOL | UP | 0.60 | open |  |
| 12-02 23:37 | +5 | ETH | DOWN | 0.69 | open |  |
| 12-02 23:37 | +10 stop | SOL | DOWN | 0.58 | 0.42 | -1.96 |
| 12-02 23:37 | +10 | SOL | DOWN | 0.58 | open |  |
| 12-02 23:37 | +5 | SOL | DOWN | 0.58 | open |  |
| 12-02 23:37 | +10 stop | DOGE | DOWN | 0.70 | open |  |
| 12-02 23:36 | +10 stop | ETH | DOWN | 0.70 | 0.52 | -2.13 |
| 12-02 23:36 | +20 | ETH | DOWN | 0.70 | open |  |
| 12-02 23:36 | +15 | ETH | DOWN | 0.70 | open |  |
| 12-02 23:36 | +10 | ETH | DOWN | 0.70 | open |  |
| 12-02 23:36 | +5 | ETH | DOWN | 0.71 | 0.76 | 0.22 |
| 12-02 23:34 | +10 stop | ZEC | DOWN | 0.67 | 0.80 | 1.02 |
| 12-02 23:34 | +10 | ZEC | DOWN | 0.67 | 0.80 | 1.02 |
| 12-02 23:34 | +5 | ZEC | DOWN | 0.67 | 0.80 | 1.02 |
| 12-02 23:34 | +10 stop | NEAR | DOWN | 0.70 | 0.84 | 1.15 |
| 12-02 23:34 | +20 | NEAR | DOWN | 0.71 | open |  |
| 12-02 23:34 | +15 | NEAR | DOWN | 0.71 | 0.86 | 1.26 |
| 12-02 23:34 | +10 | NEAR | DOWN | 0.71 | 0.84 | 1.05 |
| 12-02 23:34 | +5 | NEAR | DOWN | 0.71 | 0.79 | 0.53 |
| 12-02 23:34 | +10 stop | DOGE | UP | 0.55 | 0.34 | -2.44 |
| 12-02 23:33 | +10 stop | XRP | DOWN | 0.59 | 0.75 | 1.29 |
| 12-02 23:33 | +10 | XRP | DOWN | 0.59 | 0.75 | 1.29 |
| 12-02 23:33 | +5 | XRP | DOWN | 0.59 | 0.66 | 0.37 |
| 12-02 23:33 | +5 | HYPE | DOWN | 0.69 | 0.76 | 0.42 |
| 12-02 23:32 | +5 | XRP | DOWN | 0.63 | 0.68 | 0.17 |
| 12-02 23:32 | +10 stop | DOGE | UP | 0.56 | 0.39 | -2.05 |
| 12-02 23:32 | +20 | DOGE | UP | 0.54 | open |  |
| 12-02 23:32 | +15 | DOGE | UP | 0.54 | open |  |
| 12-02 23:32 | +10 | DOGE | UP | 0.54 | open |  |
| 12-02 23:32 | +5 | DOGE | UP | 0.54 | open |  |
| 12-02 23:32 | +5 | BNB | UP | 0.55 | open |  |
| 12-02 23:31 | +5 | NEAR | DOWN | 0.60 | 0.68 | 0.47 |
| 12-02 23:31 | +10 stop | ZEC | DOWN | 0.65 | 0.75 | 0.70 |
| 12-02 23:31 | +20 | ZEC | DOWN | 0.65 | 0.91 | 2.39 |
| 12-02 23:31 | +15 | ZEC | DOWN | 0.65 | 0.80 | 1.22 |
| 12-02 23:31 | +10 | ZEC | DOWN | 0.65 | 0.75 | 0.70 |
| 12-02 23:31 | +5 | ZEC | DOWN | 0.65 | 0.70 | 0.19 |
| 12-02 23:31 | +10 stop | XRP | DOWN | 0.56 | 0.68 | 0.86 |
| 12-02 23:31 | +20 | XRP | DOWN | 0.56 | 0.87 | 2.84 |
| 12-02 23:31 | +15 | XRP | DOWN | 0.56 | 0.75 | 1.58 |
