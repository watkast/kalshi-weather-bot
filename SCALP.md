# Range-Scalp Bot

*Updated Wed Dec 02 23:58 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 77783 | 67832 | 9951 (173) | 0 | $-21212.51 | -4.3% |
| **+10¢** | 57875 | 46240 | 11635 (220) | 3 | $-19953.64 | -5.5% |
| **+15¢** | 48467 | 35937 | 12530 (280) | 3 | $-17993.20 | -5.9% |
| **+20¢** | 43122 | 29937 | 13185 (350) | 4 | $-16336.35 | -6.0% |
| **+10¢ (15¢ stop)** | 94706 | 94477 | 229 (138) | 0 | $-35201.09 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-02 23:54 | +10 stop | XRP | UP | 0.71 | 0.55 | -1.93 |
| 12-02 23:54 | +5 | DOGE | DOWN | 0.63 | 0.70 | 0.38 |
| 12-02 23:54 | +10 stop | BTC | DOWN | 0.60 | 0.76 | 1.30 |
| 12-02 23:53 | +10 stop | DOGE | DOWN | 0.62 | 0.75 | 0.99 |
| 12-02 23:52 | +10 stop | XRP | UP | 0.70 | 0.54 | -1.93 |
| 12-02 23:52 | +20 | XRP | UP | 0.70 | open |  |
| 12-02 23:52 | +15 | XRP | UP | 0.70 | open |  |
| 12-02 23:52 | +10 | XRP | UP | 0.69 | open |  |
| 12-02 23:52 | +10 stop | BNB | DOWN | 0.65 | 0.76 | 0.81 |
| 12-02 23:52 | +10 stop | BTC | UP | 0.52 | 0.36 | -1.95 |
| 12-02 23:52 | +10 stop | DOGE | UP | 0.65 | 0.37 | -3.13 |
| 12-02 23:51 | +15 | NEAR | DOWN | 0.70 | 0.91 | 1.92 |
| 12-02 23:51 | +5 | NEAR | DOWN | 0.70 | 0.79 | 0.63 |
| 12-02 23:50 | +10 stop | XRP | UP | 0.67 | 0.77 | 0.71 |
| 12-02 23:50 | +10 | XRP | UP | 0.66 | 0.77 | 0.81 |
| 12-02 23:50 | +5 | BNB | DOWN | 0.64 | 0.76 | 0.90 |
| 12-02 23:50 | +5 | BTC | DOWN | 0.62 | 0.76 | 1.10 |
| 12-02 23:49 | +10 stop | ZEC | DOWN | 0.62 | 0.47 | -1.85 |
| 12-02 23:49 | +5 | ZEC | DOWN | 0.62 | 0.80 | 1.51 |
| 12-02 23:49 | +5 | DOGE | DOWN | 0.59 | 0.64 | 0.16 |
| 12-02 23:49 | +10 stop | NEAR | DOWN | 0.67 | 0.79 | 0.92 |
| 12-02 23:49 | +10 | NEAR | DOWN | 0.67 | 0.79 | 0.92 |
| 12-02 23:49 | +5 | NEAR | DOWN | 0.67 | 0.72 | 0.19 |
| 12-02 23:48 | +5 | HYPE | DOWN | 0.71 | 0.86 | 1.26 |
| 12-02 23:48 | +5 | BTC | DOWN | 0.56 | 0.62 | 0.25 |
| 12-02 23:48 | +5 | XRP | DOWN | 0.52 | 0.61 | 0.55 |
| 12-02 23:48 | +5 | DOGE | DOWN | 0.51 | 0.61 | 0.65 |
| 12-02 23:48 | +5 | NEAR | DOWN | 0.58 | 0.65 | 0.36 |
| 12-02 23:48 | +10 stop | DOGE | DOWN | 0.58 | 0.41 | -2.05 |
| 12-02 23:48 | +10 | DOGE | DOWN | 0.58 | 0.70 | 0.87 |
| 12-02 23:48 | +10 stop | SOL | DOWN | 0.62 | 0.74 | 0.89 |
| 12-02 23:48 | +5 | BTC | DOWN | 0.60 | 0.66 | 0.27 |
| 12-02 23:48 | +5 | ZEC | DOWN | 0.56 | 0.61 | 0.15 |
| 12-02 23:48 | +10 stop | ETH | DOWN | 0.68 | 0.81 | 1.03 |
| 12-02 23:48 | +10 | ETH | DOWN | 0.68 | 0.81 | 1.03 |
| 12-02 23:48 | +5 | DOGE | DOWN | 0.56 | 0.65 | 0.56 |
| 12-02 23:48 | +5 | SOL | DOWN | 0.70 | 0.80 | 0.73 |
| 12-02 23:47 | +5 | ETH | DOWN | 0.69 | 0.74 | 0.21 |
| 12-02 23:47 | +10 stop | XRP | UP | 0.51 | 0.62 | 0.75 |
| 12-02 23:47 | +10 | XRP | UP | 0.51 | 0.62 | 0.75 |
