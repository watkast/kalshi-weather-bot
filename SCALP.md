# Range-Scalp Bot

*Updated Sat Jan 02 17:08 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 110896 | 96769 | 14127 (297) | 2 | $-29597.79 | -4.2% |
| **+10¢** | 81979 | 65415 | 16564 (369) | 3 | $-28177.38 | -5.5% |
| **+15¢** | 68532 | 50722 | 17810 (465) | 3 | $-25288.16 | -5.9% |
| **+20¢** | 60998 | 42274 | 18724 (570) | 4 | $-22584.22 | -5.9% |
| **+10¢ (15¢ stop)** | 133155 | 132751 | 404 (245) | 1 | $-46702.59 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-02 17:08 | +10 stop | ZEC | DOWN | 0.56 | open |  |
| 01-02 17:07 | +10 stop | NEAR | UP | 0.65 | 0.78 | 1.01 |
| 01-02 17:05 | +10 stop | ETH | DOWN | 0.57 | 0.41 | -1.93 |
| 01-02 17:05 | +15 | ETH | DOWN | 0.57 | open |  |
| 01-02 17:05 | +10 | ETH | DOWN | 0.57 | open |  |
| 01-02 17:04 | +5 | ETH | DOWN | 0.71 | open |  |
| 01-02 17:04 | +10 | BNB | DOWN | 0.68 | open |  |
| 01-02 17:04 | +10 stop | SOL | DOWN | 0.58 | 0.25 | -3.62 |
| 01-02 17:04 | +10 stop | NEAR | DOWN | 0.48 | 0.32 | -1.94 |
| 01-02 17:04 | +10 stop | BTC | UP | 0.68 | 0.79 | 0.82 |
| 01-02 17:04 | +20 | BTC | UP | 0.68 | 0.91 | 2.06 |
| 01-02 17:04 | +15 | BTC | UP | 0.68 | 0.85 | 1.45 |
| 01-02 17:04 | +10 | BTC | UP | 0.68 | 0.79 | 0.82 |
| 01-02 17:04 | +5 | BTC | UP | 0.68 | 0.74 | 0.30 |
| 01-02 17:03 | +5 | HYPE | UP | 0.65 | 0.79 | 1.12 |
| 01-02 17:03 | +10 stop | BNB | DOWN | 0.58 | 0.31 | -3.03 |
| 01-02 17:03 | +10 stop | HYPE | UP | 0.58 | 0.43 | -1.86 |
| 01-02 17:03 | +20 | HYPE | UP | 0.58 | 0.79 | 1.80 |
| 01-02 17:03 | +15 | HYPE | UP | 0.58 | 0.79 | 1.80 |
| 01-02 17:03 | +10 | HYPE | UP | 0.58 | 0.79 | 1.80 |
| 01-02 17:03 | +5 | HYPE | UP | 0.58 | 0.65 | 0.36 |
| 01-02 17:03 | +10 stop | ETH | DOWN | 0.56 | 0.67 | 0.76 |
| 01-02 17:03 | +10 stop | NEAR | UP | 0.64 | 0.43 | -2.45 |
| 01-02 17:03 | +20 | NEAR | UP | 0.64 | open |  |
| 01-02 17:03 | +15 | NEAR | UP | 0.64 | 0.79 | 1.21 |
| 01-02 17:03 | +10 | NEAR | UP | 0.64 | 0.78 | 1.10 |
| 01-02 17:03 | +5 | NEAR | UP | 0.64 | 0.78 | 1.10 |
| 01-02 17:02 | +10 stop | DOGE | UP | 0.56 | 0.82 | 2.31 |
| 01-02 17:02 | +5 | DOGE | UP | 0.56 | 0.82 | 2.31 |
| 01-02 17:02 | +10 stop | ZEC | DOWN | 0.59 | 0.81 | 1.92 |
| 01-02 17:02 | +10 stop | DOGE | UP | 0.56 | 0.66 | 0.66 |
| 01-02 17:02 | +20 | DOGE | UP | 0.56 | 0.82 | 2.31 |
| 01-02 17:02 | +15 | DOGE | UP | 0.58 | 0.82 | 2.11 |
| 01-02 17:02 | +10 | DOGE | UP | 0.58 | 0.82 | 2.11 |
| 01-02 17:02 | +5 | DOGE | UP | 0.58 | 0.66 | 0.46 |
| 01-02 17:02 | +10 stop | SOL | UP | 0.67 | 0.45 | -2.54 |
| 01-02 17:02 | +20 | SOL | UP | 0.67 | 0.88 | 1.86 |
| 01-02 17:02 | +15 | SOL | UP | 0.66 | 0.81 | 1.23 |
| 01-02 17:02 | +10 | SOL | UP | 0.66 | 0.80 | 1.12 |
| 01-02 17:02 | +5 | SOL | UP | 0.66 | 0.74 | 0.50 |
