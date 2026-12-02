# Range-Scalp Bot

*Updated Wed Dec 02 00:57 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 77376 | 67478 | 9898 (172) | 3 | $-21083.84 | -4.3% |
| **+10¢** | 57582 | 46011 | 11571 (219) | 6 | $-19804.83 | -5.5% |
| **+15¢** | 48223 | 35763 | 12460 (279) | 6 | $-17836.03 | -5.9% |
| **+20¢** | 42908 | 29795 | 13113 (349) | 6 | $-16186.40 | -6.0% |
| **+10¢ (15¢ stop)** | 94224 | 93995 | 229 (138) | 0 | $-35030.38 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-02 00:56 | +5 | ETH | UP | 0.69 | 0.79 | 0.73 |
| 12-02 00:55 | +10 stop | ZEC | UP | 0.71 | 0.82 | 0.84 |
| 12-02 00:55 | +10 | HYPE | UP | 0.54 | 0.64 | 0.65 |
| 12-02 00:55 | +10 stop | BTC | UP | 0.68 | 0.85 | 1.45 |
| 12-02 00:55 | +10 stop | DOGE | UP | 0.70 | 0.84 | 1.15 |
| 12-02 00:55 | +5 | HYPE | UP | 0.63 | 0.92 | 2.72 |
| 12-02 00:55 | +10 stop | BNB | UP | 0.56 | 0.66 | 0.71 |
| 12-02 00:55 | +10 stop | HYPE | UP | 0.57 | 0.92 | 3.31 |
| 12-02 00:54 | +5 | DOGE | UP | 0.68 | 0.84 | 1.34 |
| 12-02 00:54 | +10 stop | XRP | UP | 0.67 | 0.79 | 0.92 |
| 12-02 00:54 | +5 | XRP | UP | 0.66 | 0.72 | 0.29 |
| 12-02 00:54 | +10 stop | ETH | UP | 0.71 | 0.89 | 1.58 |
| 12-02 00:54 | +5 | ETH | UP | 0.71 | 0.77 | 0.32 |
| 12-02 00:54 | +10 stop | BNB | DOWN | 0.58 | 0.43 | -1.86 |
| 12-02 00:54 | +20 | BNB | DOWN | 0.58 | open |  |
| 12-02 00:54 | +15 | BNB | DOWN | 0.58 | open |  |
| 12-02 00:54 | +10 | BNB | DOWN | 0.58 | open |  |
| 12-02 00:54 | +5 | BNB | DOWN | 0.58 | open |  |
| 12-02 00:54 | +10 stop | NEAR | UP | 0.64 | 0.74 | 0.69 |
| 12-02 00:54 | +10 stop | DOGE | DOWN | 0.47 | 0.32 | -1.84 |
| 12-02 00:54 | +20 | DOGE | DOWN | 0.47 | open |  |
| 12-02 00:54 | +15 | DOGE | DOWN | 0.47 | open |  |
| 12-02 00:54 | +10 | DOGE | DOWN | 0.47 | open |  |
| 12-02 00:54 | +5 | DOGE | DOWN | 0.47 | 0.54 | 0.34 |
| 12-02 00:53 | +10 stop | ZEC | DOWN | 0.63 | 0.44 | -2.25 |
| 12-02 00:53 | +10 | ZEC | DOWN | 0.62 | open |  |
| 12-02 00:53 | +5 | ZEC | DOWN | 0.62 | open |  |
| 12-02 00:53 | +10 stop | ETH | DOWN | 0.54 | 0.64 | 0.65 |
| 12-02 00:53 | +20 | ETH | DOWN | 0.54 | open |  |
| 12-02 00:53 | +15 | ETH | DOWN | 0.55 | open |  |
| 12-02 00:53 | +10 | ETH | DOWN | 0.55 | open |  |
| 12-02 00:53 | +5 | ETH | DOWN | 0.54 | 0.64 | 0.65 |
| 12-02 00:53 | +5 | NEAR | UP | 0.69 | 0.74 | 0.25 |
| 12-02 00:53 | +5 | SOL | UP | 0.64 | 0.71 | 0.38 |
| 12-02 00:52 | +10 stop | BTC | DOWN | 0.61 | 0.32 | -3.23 |
| 12-02 00:52 | +10 | BTC | DOWN | 0.61 | open |  |
| 12-02 00:52 | +5 | BTC | DOWN | 0.61 | open |  |
| 12-02 00:51 | +10 stop | SOL | DOWN | 0.50 | 0.28 | -2.55 |
| 12-02 00:51 | +5 | SOL | DOWN | 0.50 | 0.57 | 0.32 |
| 12-02 00:51 | +10 stop | NEAR | UP | 0.55 | 0.68 | 0.96 |
