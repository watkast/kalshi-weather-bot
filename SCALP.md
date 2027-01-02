# Range-Scalp Bot

*Updated Sat Jan 02 17:28 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 110921 | 96793 | 14128 (297) | 2 | $-29592.47 | -4.2% |
| **+10¢** | 81994 | 65428 | 16566 (369) | 5 | $-28177.47 | -5.5% |
| **+15¢** | 68542 | 50730 | 17812 (465) | 7 | $-25287.48 | -5.9% |
| **+20¢** | 61008 | 42282 | 18726 (570) | 7 | $-22580.38 | -5.9% |
| **+10¢ (15¢ stop)** | 133180 | 132776 | 404 (245) | 1 | $-46710.14 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-02 17:28 | +10 stop | BTC | UP | 0.54 | open |  |
| 01-02 17:28 | +20 | BTC | UP | 0.51 | open |  |
| 01-02 17:28 | +15 | BTC | UP | 0.51 | open |  |
| 01-02 17:28 | +10 | BTC | UP | 0.50 | 0.62 | 0.85 |
| 01-02 17:28 | +5 | BTC | UP | 0.50 | 0.62 | 0.85 |
| 01-02 17:28 | +10 stop | DOGE | UP | 0.38 | 0.59 | 1.76 |
| 01-02 17:27 | +10 stop | HYPE | UP | 0.66 | 0.76 | 0.71 |
| 01-02 17:27 | +20 | HYPE | UP | 0.66 | open |  |
| 01-02 17:27 | +15 | HYPE | UP | 0.65 | open |  |
| 01-02 17:27 | +10 | HYPE | UP | 0.66 | 0.76 | 0.71 |
| 01-02 17:27 | +5 | HYPE | UP | 0.69 | 0.76 | 0.42 |
| 01-02 17:27 | +10 stop | DOGE | UP | 0.57 | 0.68 | 0.76 |
| 01-02 17:25 | +10 stop | DOGE | DOWN | 0.67 | 0.45 | -2.54 |
| 01-02 17:22 | +5 | HYPE | UP | 0.65 | 0.71 | 0.29 |
| 01-02 17:22 | +10 stop | DOGE | UP | 0.64 | 0.43 | -2.45 |
| 01-02 17:22 | +5 | HYPE | UP | 0.61 | 0.66 | 0.17 |
| 01-02 17:21 | +5 | BTC | UP | 0.66 | 0.73 | 0.40 |
| 01-02 17:21 | +10 | DOGE | DOWN | 0.60 | open |  |
| 01-02 17:21 | +5 | DOGE | DOWN | 0.60 | open |  |
| 01-02 17:21 | +10 stop | BNB | UP | 0.64 | 0.74 | 0.69 |
| 01-02 17:21 | +10 | BNB | UP | 0.64 | 0.74 | 0.69 |
| 01-02 17:21 | +5 | BNB | UP | 0.64 | 0.74 | 0.69 |
| 01-02 17:21 | +10 stop | DOGE | DOWN | 0.68 | 0.52 | -1.94 |
| 01-02 17:21 | +10 stop | ETH | UP | 0.58 | 0.70 | 0.87 |
| 01-02 17:21 | +10 stop | HYPE | UP | 0.62 | 0.81 | 1.62 |
| 01-02 17:21 | +20 | HYPE | UP | 0.62 | 0.87 | 2.25 |
| 01-02 17:21 | +15 | HYPE | UP | 0.62 | 0.81 | 1.62 |
| 01-02 17:21 | +10 | HYPE | UP | 0.62 | 0.81 | 1.62 |
| 01-02 17:21 | +5 | HYPE | UP | 0.62 | 0.67 | 0.17 |
| 01-02 17:21 | +10 stop | XRP | UP | 0.64 | 0.75 | 0.81 |
| 01-02 17:21 | +5 | XRP | UP | 0.64 | 0.75 | 0.81 |
| 01-02 17:20 | +10 stop | BNB | UP | 0.55 | 0.65 | 0.66 |
| 01-02 17:20 | +20 | BNB | UP | 0.55 | 0.76 | 1.79 |
| 01-02 17:20 | +15 | BNB | UP | 0.55 | 0.74 | 1.58 |
| 01-02 17:20 | +10 | BNB | UP | 0.55 | 0.65 | 0.66 |
| 01-02 17:20 | +5 | BNB | UP | 0.55 | 0.65 | 0.66 |
| 01-02 17:20 | +10 stop | BTC | UP | 0.61 | 0.73 | 0.89 |
| 01-02 17:20 | +10 | BTC | UP | 0.60 | 0.70 | 0.68 |
| 01-02 17:20 | +5 | BTC | UP | 0.60 | 0.67 | 0.37 |
| 01-02 17:18 | +10 stop | DOGE | UP | 0.56 | 0.40 | -1.95 |
