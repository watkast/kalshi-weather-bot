# Range-Scalp Bot

*Updated Wed Dec 02 04:11 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 77594 | 67672 | 9922 (172) | 5 | $-21134.20 | -4.3% |
| **+10¢** | 57743 | 46138 | 11605 (219) | 6 | $-19881.37 | -5.5% |
| **+15¢** | 48361 | 35866 | 12495 (279) | 7 | $-17897.19 | -5.9% |
| **+20¢** | 43026 | 29877 | 13149 (350) | 7 | $-16238.17 | -6.0% |
| **+10¢ (15¢ stop)** | 94489 | 94260 | 229 (138) | 0 | $-35126.58 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-02 04:10 | +10 stop | HYPE | DOWN | 0.47 | 0.57 | 0.65 |
| 12-02 04:10 | +10 stop | XRP | DOWN | 0.48 | 0.29 | -2.23 |
| 12-02 04:10 | +5 | NEAR | UP | 0.58 | 0.66 | 0.46 |
| 12-02 04:09 | +10 stop | HYPE | UP | 0.62 | 0.43 | -2.29 |
| 12-02 04:09 | +10 stop | XRP | UP | 0.51 | 0.32 | -2.24 |
| 12-02 04:09 | +10 stop | BNB | DOWN | 0.66 | 0.76 | 0.71 |
| 12-02 04:09 | +15 | BNB | DOWN | 0.66 | open |  |
| 12-02 04:09 | +10 | BNB | DOWN | 0.67 | 0.78 | 0.81 |
| 12-02 04:09 | +5 | BNB | DOWN | 0.66 | 0.73 | 0.40 |
| 12-02 04:09 | +10 stop | NEAR | UP | 0.61 | 0.44 | -2.05 |
| 12-02 04:08 | +10 stop | HYPE | DOWN | 0.57 | 0.41 | -1.95 |
| 12-02 04:08 | +10 stop | NEAR | DOWN | 0.43 | 0.56 | 0.91 |
| 12-02 04:08 | +10 stop | XRP | DOWN | 0.58 | 0.40 | -2.15 |
| 12-02 04:06 | +5 | NEAR | UP | 0.58 | 0.65 | 0.36 |
| 12-02 04:06 | +10 stop | XRP | UP | 0.53 | 0.34 | -2.24 |
| 12-02 04:05 | +10 stop | BTC | UP | 0.70 | 0.84 | 1.15 |
| 12-02 04:05 | +5 | NEAR | UP | 0.58 | 0.65 | 0.36 |
| 12-02 04:05 | +10 stop | HYPE | UP | 0.58 | 0.41 | -2.02 |
| 12-02 04:05 | +10 stop | DOGE | UP | 0.63 | 0.76 | 1.00 |
| 12-02 04:05 | +10 stop | BNB | DOWN | 0.70 | 0.80 | 0.73 |
| 12-02 04:05 | +15 | BNB | DOWN | 0.70 | 0.85 | 1.26 |
| 12-02 04:05 | +10 | BNB | DOWN | 0.70 | 0.80 | 0.73 |
| 12-02 04:05 | +5 | BNB | DOWN | 0.70 | 0.80 | 0.73 |
| 12-02 04:05 | +10 stop | NEAR | UP | 0.58 | 0.42 | -1.96 |
| 12-02 04:05 | +5 | NEAR | UP | 0.59 | 0.67 | 0.47 |
| 12-02 04:04 | +10 stop | SOL | UP | 0.70 | 0.81 | 0.84 |
| 12-02 04:04 | +10 stop | ETH | UP | 0.56 | 0.71 | 1.17 |
| 12-02 04:04 | +20 | ETH | UP | 0.56 | 0.76 | 1.69 |
| 12-02 04:04 | +15 | ETH | UP | 0.56 | 0.71 | 1.17 |
| 12-02 04:04 | +10 | ETH | UP | 0.56 | 0.71 | 1.17 |
| 12-02 04:04 | +5 | ETH | UP | 0.56 | 0.65 | 0.56 |
| 12-02 04:03 | +5 | HYPE | DOWN | 0.61 | open |  |
| 12-02 04:03 | +20 | XRP | DOWN | 0.59 | open |  |
| 12-02 04:03 | +5 | NEAR | DOWN | 0.48 | 0.55 | 0.34 |
| 12-02 04:03 | +5 | HYPE | DOWN | 0.62 | 0.67 | 0.19 |
| 12-02 04:02 | +10 stop | DOGE | DOWN | 0.65 | 0.50 | -1.84 |
| 12-02 04:02 | +10 | DOGE | DOWN | 0.65 | open |  |
| 12-02 04:02 | +10 stop | SOL | DOWN | 0.69 | 0.50 | -2.23 |
| 12-02 04:02 | +15 | SOL | DOWN | 0.69 | open |  |
| 12-02 04:02 | +10 | SOL | DOWN | 0.69 | open |  |
