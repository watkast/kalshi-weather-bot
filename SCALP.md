# Range-Scalp Bot

*Updated Sat Jan 02 11:00 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 110690 | 96587 | 14103 (292) | 1 | $-29595.77 | -4.3% |
| **+10¢** | 81826 | 65293 | 16533 (364) | 1 | $-28151.82 | -5.5% |
| **+15¢** | 68401 | 50622 | 17779 (460) | 1 | $-25297.32 | -5.9% |
| **+20¢** | 60882 | 42189 | 18693 (565) | 1 | $-22618.14 | -5.9% |
| **+10¢ (15¢ stop)** | 132920 | 132523 | 397 (240) | 0 | $-46598.88 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-02 10:56 | +10 stop | BTC | UP | 0.57 | 0.85 | 2.53 |
| 01-02 10:53 | +10 stop | BTC | UP | 0.61 | 0.72 | 0.78 |
| 01-02 10:51 | +10 stop | BTC | DOWN | 0.69 | 0.52 | -2.03 |
| 01-02 10:51 | +15 | BTC | DOWN | 0.69 | open |  |
| 01-02 10:51 | +10 | BTC | DOWN | 0.69 | open |  |
| 01-02 10:51 | +5 | BTC | DOWN | 0.69 | open |  |
| 01-02 10:51 | +10 stop | XRP | DOWN | 0.68 | 0.83 | 1.24 |
| 01-02 10:51 | +15 | XRP | DOWN | 0.68 | 0.83 | 1.24 |
| 01-02 10:51 | +10 | XRP | DOWN | 0.68 | 0.83 | 1.24 |
| 01-02 10:49 | +10 stop | DOGE | DOWN | 0.64 | 0.75 | 0.79 |
| 01-02 10:49 | +5 | DOGE | DOWN | 0.64 | 0.75 | 0.79 |
| 01-02 10:49 | +15 | ETH | DOWN | 0.68 | 0.85 | 1.45 |
| 01-02 10:49 | +10 stop | XRP | DOWN | 0.58 | 0.70 | 0.87 |
| 01-02 10:49 | +10 | XRP | DOWN | 0.58 | 0.70 | 0.87 |
| 01-02 10:49 | +5 | BNB | DOWN | 0.63 | 0.82 | 1.62 |
| 01-02 10:49 | +10 stop | BNB | DOWN | 0.60 | 0.82 | 1.92 |
| 01-02 10:49 | +15 | BNB | DOWN | 0.60 | 0.82 | 1.92 |
| 01-02 10:49 | +10 | BNB | DOWN | 0.60 | 0.82 | 1.92 |
| 01-02 10:49 | +5 | BNB | DOWN | 0.60 | 0.65 | 0.17 |
| 01-02 10:49 | +10 stop | ETH | DOWN | 0.60 | 0.85 | 2.24 |
| 01-02 10:49 | +10 | ETH | DOWN | 0.60 | 0.85 | 2.24 |
| 01-02 10:48 | +5 | ZEC | DOWN | 0.58 | 0.77 | 1.59 |
| 01-02 10:48 | +10 stop | DOGE | DOWN | 0.49 | 0.61 | 0.85 |
| 01-02 10:48 | +15 | DOGE | DOWN | 0.51 | 0.75 | 2.08 |
| 01-02 10:48 | +10 | DOGE | DOWN | 0.52 | 0.65 | 0.96 |
| 01-02 10:48 | +5 | DOGE | DOWN | 0.53 | 0.61 | 0.45 |
| 01-02 10:48 | +10 stop | SOL | DOWN | 0.58 | 0.86 | 2.53 |
| 01-02 10:48 | +10 | SOL | DOWN | 0.58 | 0.86 | 2.53 |
| 01-02 10:48 | +10 stop | XRP | DOWN | 0.47 | 0.57 | 0.64 |
| 01-02 10:48 | +10 | XRP | DOWN | 0.45 | 0.56 | 0.74 |
| 01-02 10:48 | +5 | ZEC | DOWN | 0.56 | 0.66 | 0.66 |
| 01-02 10:47 | +5 | ETH | DOWN | 0.68 | 0.85 | 1.45 |
| 01-02 10:47 | +5 | SOL | DOWN | 0.71 | 0.86 | 1.26 |
| 01-02 10:47 | +5 | XRP | DOWN | 0.66 | 0.72 | 0.29 |
| 01-02 10:47 | +10 stop | NEAR | DOWN | 0.70 | 0.82 | 0.94 |
| 01-02 10:47 | +10 | NEAR | DOWN | 0.70 | 0.82 | 0.94 |
| 01-02 10:47 | +5 | NEAR | DOWN | 0.70 | 0.76 | 0.32 |
| 01-02 10:47 | +5 | SOL | DOWN | 0.55 | 0.65 | 0.66 |
| 01-02 10:47 | +5 | DOGE | DOWN | 0.56 | 0.68 | 0.86 |
| 01-02 10:47 | +5 | ETH | DOWN | 0.53 | 0.60 | 0.35 |
