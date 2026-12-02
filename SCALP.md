# Range-Scalp Bot

*Updated Wed Dec 02 01:58 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 77450 | 67542 | 9908 (172) | 0 | $-21121.76 | -4.3% |
| **+10¢** | 57631 | 46045 | 11586 (219) | 1 | $-19863.98 | -5.5% |
| **+15¢** | 48268 | 35793 | 12475 (279) | 1 | $-17889.16 | -5.9% |
| **+20¢** | 42953 | 29825 | 13128 (349) | 0 | $-16223.43 | -6.0% |
| **+10¢ (15¢ stop)** | 94308 | 94079 | 229 (138) | 0 | $-35087.16 | -6.0% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-02 01:52 | +10 stop | XRP | DOWN | 0.62 | 0.72 | 0.68 |
| 12-02 01:52 | +5 | XRP | DOWN | 0.62 | 0.72 | 0.68 |
| 12-02 01:52 | +10 stop | ZEC | DOWN | 0.59 | 0.71 | 0.88 |
| 12-02 01:52 | +20 | ZEC | DOWN | 0.59 | 0.79 | 1.71 |
| 12-02 01:52 | +15 | ZEC | DOWN | 0.59 | 0.74 | 1.19 |
| 12-02 01:52 | +10 | ZEC | DOWN | 0.59 | 0.71 | 0.88 |
| 12-02 01:52 | +5 | ZEC | DOWN | 0.59 | 0.71 | 0.88 |
| 12-02 01:52 | +10 stop | ETH | UP | 0.51 | 0.26 | -2.82 |
| 12-02 01:51 | +10 stop | DOGE | DOWN | 0.60 | 0.76 | 1.30 |
| 12-02 01:51 | +10 stop | SOL | DOWN | 0.69 | 0.81 | 0.94 |
| 12-02 01:51 | +5 | SOL | DOWN | 0.69 | 0.77 | 0.52 |
| 12-02 01:51 | +10 stop | NEAR | DOWN | 0.68 | 0.50 | -2.14 |
| 12-02 01:51 | +20 | NEAR | DOWN | 0.68 | 0.88 | 1.76 |
| 12-02 01:51 | +5 | NEAR | DOWN | 0.68 | 0.84 | 1.34 |
| 12-02 01:51 | +10 stop | BTC | DOWN | 0.62 | 0.77 | 1.20 |
| 12-02 01:50 | +10 stop | BTC | UP | 0.64 | 0.38 | -2.94 |
| 12-02 01:49 | +10 stop | BNB | UP | 0.63 | 0.42 | -2.45 |
| 12-02 01:49 | +10 stop | ETH | UP | 0.67 | 0.39 | -3.13 |
| 12-02 01:49 | +10 stop | XRP | UP | 0.68 | 0.48 | -2.34 |
| 12-02 01:49 | +10 stop | SOL | UP | 0.62 | 0.32 | -3.33 |
| 12-02 01:49 | +10 stop | NEAR | UP | 0.70 | 0.52 | -2.13 |
| 12-02 01:49 | +15 | NEAR | UP | 0.70 | open |  |
| 12-02 01:49 | +10 | NEAR | UP | 0.70 | open |  |
| 12-02 01:49 | +10 stop | DOGE | UP | 0.65 | 0.41 | -2.71 |
| 12-02 01:49 | +5 | NEAR | UP | 0.68 | 0.74 | 0.34 |
| 12-02 01:48 | +10 stop | ZEC | UP | 0.59 | 0.69 | 0.68 |
| 12-02 01:48 | +20 | ZEC | UP | 0.59 | 0.81 | 1.92 |
| 12-02 01:48 | +15 | ZEC | UP | 0.59 | 0.78 | 1.60 |
| 12-02 01:48 | +10 | ZEC | UP | 0.59 | 0.69 | 0.68 |
| 12-02 01:48 | +5 | ZEC | UP | 0.60 | 0.69 | 0.58 |
| 12-02 01:48 | +10 stop | NEAR | UP | 0.51 | 0.67 | 1.26 |
| 12-02 01:48 | +20 | NEAR | UP | 0.51 | 0.74 | 1.98 |
| 12-02 01:48 | +15 | NEAR | UP | 0.51 | 0.67 | 1.26 |
| 12-02 01:48 | +10 | NEAR | UP | 0.51 | 0.67 | 1.26 |
| 12-02 01:48 | +5 | NEAR | UP | 0.51 | 0.58 | 0.34 |
| 12-02 01:47 | +5 | BNB | DOWN | 0.61 | 0.75 | 1.09 |
| 12-02 01:47 | +5 | BNB | DOWN | 0.58 | 0.65 | 0.36 |
| 12-02 01:47 | +5 | XRP | DOWN | 0.63 | 0.70 | 0.38 |
| 12-02 01:46 | +10 stop | DOGE | DOWN | 0.65 | 0.48 | -2.04 |
| 12-02 01:46 | +20 | DOGE | DOWN | 0.65 | 0.85 | 1.75 |
