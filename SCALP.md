# Range-Scalp Bot

*Updated Wed Dec 02 04:31 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 77624 | 67693 | 9931 (172) | 1 | $-21180.35 | -4.3% |
| **+10¢** | 57766 | 46151 | 11615 (219) | 1 | $-19934.80 | -5.5% |
| **+15¢** | 48379 | 35874 | 12505 (279) | 2 | $-17946.48 | -5.9% |
| **+20¢** | 43044 | 29885 | 13159 (350) | 2 | $-16279.82 | -6.0% |
| **+10¢ (15¢ stop)** | 94524 | 94295 | 229 (138) | 1 | $-35150.23 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-02 04:31 | +5 | ZEC | DOWN | 0.60 | open |  |
| 12-02 04:31 | +10 stop | BTC | DOWN | 0.46 | 0.64 | 1.45 |
| 12-02 04:31 | +20 | BTC | DOWN | 0.54 | open |  |
| 12-02 04:31 | +15 | BTC | DOWN | 0.53 | open |  |
| 12-02 04:31 | +10 | BTC | DOWN | 0.53 | 0.64 | 0.75 |
| 12-02 04:31 | +5 | BTC | DOWN | 0.53 | 0.64 | 0.75 |
| 12-02 04:30 | +10 stop | ZEC | DOWN | 0.61 | open |  |
| 12-02 04:30 | +20 | ZEC | DOWN | 0.61 | open |  |
| 12-02 04:30 | +15 | ZEC | DOWN | 0.60 | open |  |
| 12-02 04:30 | +10 | ZEC | DOWN | 0.59 | open |  |
| 12-02 04:30 | +5 | ZEC | DOWN | 0.59 | 0.64 | 0.16 |
| 12-02 04:28 | +10 stop | SOL | UP | 0.49 | 0.76 | 2.39 |
| 12-02 04:28 | +5 | SOL | UP | 0.49 | 0.58 | 0.54 |
| 12-02 04:27 | +10 stop | DOGE | DOWN | 0.67 | 0.37 | -3.29 |
| 12-02 04:27 | +10 stop | SOL | DOWN | 0.57 | 0.67 | 0.66 |
| 12-02 04:27 | +5 | SOL | DOWN | 0.57 | 0.67 | 0.66 |
| 12-02 04:27 | +10 stop | XRP | DOWN | 0.45 | 0.55 | 0.64 |
| 12-02 04:27 | +10 stop | ZEC | UP | 0.68 | 0.96 | 2.58 |
| 12-02 04:27 | +20 | ZEC | UP | 0.68 | 0.96 | 2.58 |
| 12-02 04:27 | +15 | ZEC | UP | 0.67 | 0.96 | 2.68 |
| 12-02 04:27 | +10 | ZEC | UP | 0.67 | 0.77 | 0.71 |
| 12-02 04:27 | +5 | ZEC | UP | 0.67 | 0.77 | 0.71 |
| 12-02 04:26 | +10 stop | DOGE | UP | 0.55 | 0.31 | -2.73 |
| 12-02 04:26 | +10 stop | SOL | UP | 0.50 | 0.35 | -1.84 |
| 12-02 04:25 | +10 stop | BNB | UP | 0.61 | 0.78 | 1.40 |
| 12-02 04:25 | +10 stop | XRP | UP | 0.59 | 0.38 | -2.44 |
| 12-02 04:23 | +10 stop | HYPE | UP | 0.61 | 0.45 | -1.95 |
| 12-02 04:23 | +10 stop | XRP | UP | 0.68 | 0.79 | 0.82 |
| 12-02 04:23 | +10 stop | HYPE | DOWN | 0.60 | 0.39 | -2.44 |
| 12-02 04:22 | +10 stop | SOL | UP | 0.70 | 0.84 | 1.15 |
| 12-02 04:22 | +10 stop | DOGE | UP | 0.71 | 0.55 | -1.93 |
| 12-02 04:22 | +10 stop | XRP | UP | 0.57 | 0.69 | 0.87 |
| 12-02 04:21 | +10 stop | HYPE | UP | 0.56 | 0.29 | -3.07 |
| 12-02 04:20 | +10 stop | SOL | UP | 0.60 | 0.84 | 2.13 |
| 12-02 04:20 | +10 stop | HYPE | DOWN | 0.68 | 0.52 | -1.94 |
| 12-02 04:20 | +10 | HYPE | DOWN | 0.69 | 0.80 | 0.83 |
| 12-02 04:20 | +5 | HYPE | DOWN | 0.69 | 0.75 | 0.31 |
| 12-02 04:20 | +10 stop | NEAR | UP | 0.70 | 0.84 | 1.15 |
| 12-02 04:19 | +20 | XRP | DOWN | 0.67 | yes | -6.86 |
| 12-02 04:19 | +15 | XRP | DOWN | 0.67 | yes | -6.86 |
