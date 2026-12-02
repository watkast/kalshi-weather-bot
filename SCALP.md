# Range-Scalp Bot

*Updated Wed Dec 02 22:57 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 77693 | 67752 | 9941 (172) | 5 | $-21206.18 | -4.3% |
| **+10¢** | 57815 | 46191 | 11624 (219) | 7 | $-19949.57 | -5.5% |
| **+15¢** | 48421 | 35902 | 12519 (279) | 7 | $-17991.16 | -5.9% |
| **+20¢** | 43082 | 29908 | 13174 (350) | 7 | $-16329.88 | -6.0% |
| **+10¢ (15¢ stop)** | 94614 | 94385 | 229 (138) | 1 | $-35153.96 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-02 22:57 | +10 stop | ETH | DOWN | 0.46 | 0.56 | 0.64 |
| 12-02 22:57 | +5 | NEAR | UP | 0.70 | open |  |
| 12-02 22:56 | +5 | NEAR | UP | 0.54 | 0.68 | 1.06 |
| 12-02 22:56 | +10 stop | SOL | UP | 0.62 | 0.81 | 1.62 |
| 12-02 22:55 | +10 stop | BTC | DOWN | 0.66 | 0.76 | 0.71 |
| 12-02 22:55 | +10 stop | SOL | UP | 0.44 | 0.58 | 1.04 |
| 12-02 22:54 | +5 | NEAR | UP | 0.67 | 0.73 | 0.30 |
| 12-02 22:54 | +10 stop | ZEC | UP | 0.51 | 0.63 | 0.85 |
| 12-02 22:54 | +10 stop | BTC | UP | 0.60 | 0.43 | -2.05 |
| 12-02 22:54 | +10 stop | ZEC | DOWN | 0.39 | 0.54 | 1.15 |
| 12-02 22:52 | +10 stop | ZEC | UP | 0.69 | 0.53 | -1.93 |
| 12-02 22:52 | +15 | ZEC | UP | 0.69 | 0.84 | 1.25 |
| 12-02 22:52 | +10 | ZEC | UP | 0.68 | 0.80 | 0.92 |
| 12-02 22:52 | +5 | ZEC | UP | 0.67 | 0.73 | 0.30 |
| 12-02 22:52 | +20 | NEAR | UP | 0.63 | open |  |
| 12-02 22:52 | +15 | NEAR | UP | 0.63 | open |  |
| 12-02 22:52 | +10 | NEAR | UP | 0.63 | open |  |
| 12-02 22:52 | +5 | NEAR | UP | 0.63 | 0.69 | 0.27 |
| 12-02 22:51 | +10 stop | BTC | UP | 0.65 | 0.48 | -2.04 |
| 12-02 22:51 | +5 | SOL | UP | 0.66 | 0.81 | 1.23 |
| 12-02 22:50 | +10 stop | HYPE | UP | 0.66 | 0.76 | 0.76 |
| 12-02 22:50 | +10 stop | NEAR | UP | 0.69 | open |  |
| 12-02 22:49 | +10 stop | BNB | DOWN | 0.61 | 0.45 | -2.00 |
| 12-02 22:49 | +10 stop | ZEC | UP | 0.53 | 0.71 | 1.47 |
| 12-02 22:49 | +10 stop | DOGE | UP | 0.64 | 0.77 | 1.00 |
| 12-02 22:49 | +10 stop | HYPE | UP | 0.54 | 0.64 | 0.65 |
| 12-02 22:49 | +10 stop | SOL | UP | 0.64 | 0.45 | -2.25 |
| 12-02 22:49 | +5 | SOL | UP | 0.64 | 0.70 | 0.28 |
| 12-02 22:49 | +10 stop | ETH | UP | 0.62 | 0.42 | -2.33 |
| 12-02 22:49 | +10 stop | BTC | UP | 0.53 | 0.65 | 0.86 |
| 12-02 22:49 | +10 stop | NEAR | UP | 0.57 | 0.35 | -2.54 |
| 12-02 22:49 | +20 | NEAR | UP | 0.57 | 0.77 | 1.69 |
| 12-02 22:49 | +15 | NEAR | UP | 0.57 | 0.73 | 1.28 |
| 12-02 22:49 | +10 | NEAR | UP | 0.57 | 0.73 | 1.28 |
| 12-02 22:49 | +5 | NEAR | UP | 0.57 | 0.64 | 0.35 |
| 12-02 22:48 | +5 | ZEC | UP | 0.65 | 0.71 | 0.29 |
| 12-02 22:48 | +10 stop | XRP | UP | 0.60 | 0.74 | 1.09 |
| 12-02 22:48 | +20 | XRP | UP | 0.60 | 0.80 | 1.71 |
| 12-02 22:48 | +15 | XRP | UP | 0.60 | 0.76 | 1.30 |
| 12-02 22:48 | +10 | XRP | UP | 0.60 | 0.74 | 1.09 |
