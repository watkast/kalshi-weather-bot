# Range-Scalp Bot

*Updated Wed Dec 02 00:06 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 77295 | 67404 | 9891 (172) | 5 | $-21089.36 | -4.3% |
| **+10¢** | 57537 | 45976 | 11561 (219) | 5 | $-19782.29 | -5.5% |
| **+15¢** | 48187 | 35737 | 12450 (279) | 5 | $-17819.13 | -5.9% |
| **+20¢** | 42877 | 29775 | 13102 (349) | 5 | $-16167.74 | -6.0% |
| **+10¢ (15¢ stop)** | 94129 | 93900 | 229 (138) | 1 | $-34975.01 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-02 00:05 | +10 stop | ETH | UP | 0.59 | open |  |
| 12-02 00:05 | +10 | ETH | UP | 0.59 | open |  |
| 12-02 00:05 | +5 | ETH | UP | 0.59 | open |  |
| 12-02 00:04 | +10 stop | ZEC | DOWN | 0.53 | 0.64 | 0.78 |
| 12-02 00:03 | +10 stop | XRP | UP | 0.57 | 0.31 | -2.93 |
| 12-02 00:02 | +10 stop | NEAR | DOWN | 0.54 | 0.75 | 1.78 |
| 12-02 00:02 | +10 stop | NEAR | DOWN | 0.70 | 0.55 | -1.83 |
| 12-02 00:01 | +10 stop | ZEC | UP | 0.61 | 0.46 | -1.85 |
| 12-02 00:01 | +20 | ZEC | UP | 0.63 | open |  |
| 12-02 00:01 | +15 | ZEC | UP | 0.63 | open |  |
| 12-02 00:01 | +10 | ZEC | UP | 0.63 | open |  |
| 12-02 00:01 | +5 | ZEC | UP | 0.63 | open |  |
| 12-02 00:01 | +10 stop | XRP | UP | 0.67 | 0.51 | -1.94 |
| 12-02 00:01 | +20 | XRP | UP | 0.65 | open |  |
| 12-02 00:01 | +15 | XRP | UP | 0.65 | open |  |
| 12-02 00:01 | +10 | XRP | UP | 0.69 | open |  |
| 12-02 00:01 | +5 | XRP | UP | 0.69 | open |  |
| 12-02 00:01 | +10 stop | ETH | UP | 0.67 | 0.77 | 0.71 |
| 12-02 00:01 | +20 | ETH | UP | 0.67 | open |  |
| 12-02 00:01 | +15 | ETH | UP | 0.67 | open |  |
| 12-02 00:01 | +10 | ETH | UP | 0.67 | 0.77 | 0.71 |
| 12-02 00:01 | +5 | ETH | UP | 0.68 | 0.77 | 0.61 |
| 12-02 00:01 | +10 stop | NEAR | UP | 0.64 | 0.41 | -2.64 |
| 12-02 00:01 | +20 | NEAR | UP | 0.64 | open |  |
| 12-02 00:01 | +15 | NEAR | UP | 0.64 | open |  |
| 12-02 00:01 | +10 | NEAR | UP | 0.64 | open |  |
| 12-02 00:01 | +5 | NEAR | UP | 0.64 | open |  |
| 12-02 00:01 | +5 | BTC | UP | 0.69 | 0.78 | 0.62 |
| 12-02 00:01 | +10 stop | DOGE | UP | 0.69 | 0.54 | -1.83 |
| 12-02 00:01 | +20 | DOGE | UP | 0.67 | open |  |
| 12-02 00:01 | +15 | DOGE | UP | 0.67 | open |  |
| 12-02 00:01 | +10 | DOGE | UP | 0.67 | open |  |
| 12-02 00:01 | +5 | DOGE | UP | 0.67 | open |  |
| 12-01 23:57 | +10 stop | DOGE | DOWN | 0.60 | 0.78 | 1.50 |
| 12-01 23:57 | +10 | DOGE | DOWN | 0.60 | 0.78 | 1.50 |
| 12-01 23:57 | +5 | DOGE | DOWN | 0.60 | 0.69 | 0.58 |
| 12-01 23:50 | +10 stop | ETH | UP | 0.67 | 0.78 | 0.81 |
| 12-01 23:50 | +10 | ETH | UP | 0.67 | 0.78 | 0.81 |
| 12-01 23:50 | +10 stop | BTC | UP | 0.66 | 0.76 | 0.71 |
| 12-01 23:50 | +10 | BTC | UP | 0.66 | 0.76 | 0.71 |
