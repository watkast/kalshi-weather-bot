# Range-Scalp Bot

*Updated Sat Jan 02 08:58 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 110546 | 96462 | 14084 (292) | 7 | $-29564.20 | -4.3% |
| **+10¢** | 81720 | 65212 | 16508 (364) | 7 | $-28105.12 | -5.5% |
| **+15¢** | 68312 | 50558 | 17754 (460) | 7 | $-25257.69 | -5.9% |
| **+20¢** | 60799 | 42131 | 18668 (565) | 7 | $-22594.85 | -5.9% |
| **+10¢ (15¢ stop)** | 132756 | 132359 | 397 (240) | 0 | $-46594.38 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-02 08:55 | +10 stop | BNB | UP | 0.69 | 0.81 | 0.94 |
| 01-02 08:53 | +10 stop | BTC | DOWN | 0.52 | 0.22 | -3.31 |
| 01-02 08:53 | +10 stop | XRP | UP | 0.70 | 0.80 | 0.73 |
| 01-02 08:52 | +10 stop | NEAR | UP | 0.63 | 0.76 | 1.00 |
| 01-02 08:52 | +10 stop | SOL | UP | 0.58 | 0.77 | 1.59 |
| 01-02 08:52 | +10 stop | BNB | DOWN | 0.60 | 0.37 | -2.63 |
| 01-02 08:52 | +15 | BNB | DOWN | 0.58 | open |  |
| 01-02 08:52 | +10 | BNB | DOWN | 0.58 | open |  |
| 01-02 08:52 | +5 | BNB | DOWN | 0.60 | open |  |
| 01-02 08:52 | +10 stop | BTC | DOWN | 0.63 | 0.46 | -2.05 |
| 01-02 08:52 | +10 | BTC | DOWN | 0.63 | open |  |
| 01-02 08:52 | +5 | BTC | DOWN | 0.63 | open |  |
| 01-02 08:51 | +10 stop | ZEC | DOWN | 0.56 | 0.32 | -2.74 |
| 01-02 08:51 | +10 | ZEC | DOWN | 0.56 | open |  |
| 01-02 08:51 | +5 | ZEC | DOWN | 0.56 | open |  |
| 01-02 08:51 | +5 | NEAR | DOWN | 0.64 | open |  |
| 01-02 08:51 | +10 stop | XRP | DOWN | 0.63 | 0.47 | -1.95 |
| 01-02 08:50 | +5 | HYPE | UP | 0.67 | 0.81 | 1.13 |
| 01-02 08:50 | +10 stop | BTC | DOWN | 0.60 | 0.73 | 0.99 |
| 01-02 08:50 | +10 stop | HYPE | UP | 0.61 | 0.81 | 1.72 |
| 01-02 08:50 | +10 stop | NEAR | DOWN | 0.56 | 0.35 | -2.44 |
| 01-02 08:50 | +20 | NEAR | DOWN | 0.56 | open |  |
| 01-02 08:50 | +15 | NEAR | DOWN | 0.54 | open |  |
| 01-02 08:50 | +10 | NEAR | DOWN | 0.54 | open |  |
| 01-02 08:50 | +5 | NEAR | DOWN | 0.54 | 0.63 | 0.55 |
| 01-02 08:49 | +10 stop | HYPE | DOWN | 0.60 | 0.45 | -1.85 |
| 01-02 08:49 | +10 stop | BNB | DOWN | 0.56 | 0.68 | 0.86 |
| 01-02 08:49 | +10 stop | BTC | DOWN | 0.52 | 0.66 | 1.06 |
| 01-02 08:48 | +5 | SOL | DOWN | 0.71 | open |  |
| 01-02 08:48 | +10 stop | XRP | DOWN | 0.64 | 0.49 | -1.85 |
| 01-02 08:47 | +10 stop | ZEC | UP | 0.58 | 0.35 | -2.64 |
| 01-02 08:47 | +10 | ETH | DOWN | 0.62 | 0.74 | 0.89 |
| 01-02 08:47 | +5 | ETH | DOWN | 0.62 | 0.68 | 0.27 |
| 01-02 08:47 | +5 | SOL | DOWN | 0.60 | 0.66 | 0.27 |
| 01-02 08:46 | +10 stop | BNB | DOWN | 0.61 | 0.45 | -1.95 |
| 01-02 08:46 | +20 | BNB | DOWN | 0.61 | open |  |
| 01-02 08:46 | +15 | BNB | DOWN | 0.61 | 0.79 | 1.51 |
| 01-02 08:46 | +10 | BNB | DOWN | 0.62 | 0.79 | 1.41 |
| 01-02 08:46 | +5 | BNB | DOWN | 0.62 | 0.68 | 0.27 |
| 01-02 08:46 | +10 stop | BTC | DOWN | 0.69 | 0.52 | -2.03 |
