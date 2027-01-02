# Range-Scalp Bot

*Updated Sat Jan 02 09:59 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 110619 | 96522 | 14097 (292) | 2 | $-29599.50 | -4.3% |
| **+10¢** | 81771 | 65249 | 16522 (364) | 5 | $-28143.76 | -5.5% |
| **+15¢** | 68355 | 50587 | 17768 (460) | 5 | $-25293.99 | -5.9% |
| **+20¢** | 60841 | 42159 | 18682 (565) | 5 | $-22620.27 | -5.9% |
| **+10¢ (15¢ stop)** | 132840 | 132443 | 397 (240) | 0 | $-46624.00 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-02 09:56 | +10 stop | XRP | UP | 0.52 | 0.63 | 0.75 |
| 01-02 09:56 | +20 | ZEC | DOWN | 0.69 | 0.92 | 2.15 |
| 01-02 09:56 | +15 | ZEC | DOWN | 0.69 | 0.92 | 2.15 |
| 01-02 09:56 | +10 | ZEC | DOWN | 0.68 | 0.78 | 0.71 |
| 01-02 09:54 | +10 stop | ETH | DOWN | 0.65 | 0.78 | 1.01 |
| 01-02 09:53 | +10 stop | BTC | DOWN | 0.61 | 0.72 | 0.78 |
| 01-02 09:53 | +10 stop | BNB | UP | 0.52 | 0.65 | 0.96 |
| 01-02 09:52 | +5 | SOL | DOWN | 0.65 | 0.74 | 0.60 |
| 01-02 09:51 | +10 stop | XRP | UP | 0.67 | 0.78 | 0.81 |
| 01-02 09:50 | +10 stop | SOL | DOWN | 0.68 | 0.95 | 2.49 |
| 01-02 09:49 | +10 stop | HYPE | DOWN | 0.60 | 0.73 | 0.99 |
| 01-02 09:49 | +5 | NEAR | DOWN | 0.63 | 0.71 | 0.48 |
| 01-02 09:48 | +10 | DOGE | UP | 0.46 | open |  |
| 01-02 09:48 | +10 stop | NEAR | DOWN | 0.61 | 0.71 | 0.68 |
| 01-02 09:48 | +10 stop | DOGE | UP | 0.49 | 0.32 | -2.04 |
| 01-02 09:48 | +5 | NEAR | DOWN | 0.56 | 0.61 | 0.15 |
| 01-02 09:48 | +10 stop | XRP | UP | 0.70 | 0.52 | -2.13 |
| 01-02 09:48 | +10 stop | BTC | DOWN | 0.56 | 0.40 | -1.95 |
| 01-02 09:48 | +5 | NEAR | UP | 0.42 | 0.56 | 1.04 |
| 01-02 09:48 | +10 stop | XRP | UP | 0.71 | 0.53 | -2.13 |
| 01-02 09:48 | +10 stop | DOGE | DOWN | 0.44 | 0.65 | 1.76 |
| 01-02 09:48 | +5 | DOGE | DOWN | 0.61 | 0.67 | 0.27 |
| 01-02 09:47 | +10 stop | SOL | DOWN | 0.64 | 0.49 | -1.85 |
| 01-02 09:47 | +10 stop | XRP | DOWN | 0.60 | 0.44 | -1.95 |
| 01-02 09:47 | +20 | XRP | DOWN | 0.60 | 0.89 | 2.66 |
| 01-02 09:47 | +15 | XRP | DOWN | 0.60 | 0.89 | 2.66 |
| 01-02 09:47 | +10 | XRP | DOWN | 0.60 | 0.89 | 2.66 |
| 01-02 09:47 | +5 | XRP | DOWN | 0.60 | 0.89 | 2.66 |
| 01-02 09:47 | +10 stop | ETH | DOWN | 0.66 | 0.48 | -2.14 |
| 01-02 09:46 | +10 stop | BNB | DOWN | 0.66 | 0.49 | -2.04 |
| 01-02 09:46 | +20 | BNB | DOWN | 0.66 | 0.88 | 1.96 |
| 01-02 09:46 | +15 | BNB | DOWN | 0.66 | 0.83 | 1.44 |
| 01-02 09:46 | +10 | BNB | DOWN | 0.66 | 0.83 | 1.44 |
| 01-02 09:46 | +5 | BNB | DOWN | 0.66 | 0.83 | 1.44 |
| 01-02 09:46 | +10 stop | BTC | DOWN | 0.67 | 0.52 | -1.84 |
| 01-02 09:46 | +20 | BTC | DOWN | 0.67 | 0.93 | 2.42 |
| 01-02 09:46 | +15 | BTC | DOWN | 0.67 | 0.82 | 1.23 |
| 01-02 09:46 | +10 | BTC | DOWN | 0.67 | 0.81 | 1.13 |
| 01-02 09:46 | +5 | BTC | DOWN | 0.67 | 0.72 | 0.19 |
| 01-02 09:46 | +5 | SOL | DOWN | 0.65 | 0.76 | 0.81 |
