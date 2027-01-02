# Range-Scalp Bot

*Updated Sat Jan 02 04:44 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 110340 | 96279 | 14061 (292) | 0 | $-29516.27 | -4.3% |
| **+10¢** | 81579 | 65096 | 16483 (364) | 0 | $-28073.28 | -5.5% |
| **+15¢** | 68197 | 50468 | 17729 (460) | 0 | $-25238.66 | -5.9% |
| **+20¢** | 60697 | 42059 | 18638 (564) | 0 | $-22568.88 | -5.9% |
| **+10¢ (15¢ stop)** | 132520 | 132123 | 397 (240) | 0 | $-46490.96 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-02 04:32 | +10 stop | SOL | DOWN | 0.68 | 0.78 | 0.71 |
| 01-02 04:32 | +10 | SOL | DOWN | 0.68 | 0.78 | 0.71 |
| 01-02 04:32 | +5 | SOL | DOWN | 0.68 | 0.74 | 0.30 |
| 01-02 04:31 | +10 stop | DOGE | DOWN | 0.65 | 0.79 | 1.12 |
| 01-02 04:31 | +20 | DOGE | DOWN | 0.65 | 0.86 | 1.85 |
| 01-02 04:31 | +15 | DOGE | DOWN | 0.65 | 0.83 | 1.54 |
| 01-02 04:31 | +10 | DOGE | DOWN | 0.65 | 0.79 | 1.12 |
| 01-02 04:31 | +5 | DOGE | DOWN | 0.65 | 0.73 | 0.50 |
| 01-02 04:31 | +10 stop | SOL | DOWN | 0.61 | 0.74 | 0.99 |
| 01-02 04:31 | +20 | SOL | DOWN | 0.60 | 0.83 | 2.03 |
| 01-02 04:31 | +15 | SOL | DOWN | 0.60 | 0.76 | 1.30 |
| 01-02 04:31 | +10 | SOL | DOWN | 0.60 | 0.74 | 1.09 |
| 01-02 04:31 | +5 | SOL | DOWN | 0.60 | 0.65 | 0.17 |
| 01-02 04:30 | +10 stop | BNB | DOWN | 0.63 | 0.73 | 0.69 |
| 01-02 04:30 | +20 | BNB | DOWN | 0.63 | 0.83 | 1.73 |
| 01-02 04:30 | +15 | BNB | DOWN | 0.63 | 0.78 | 1.20 |
| 01-02 04:30 | +10 | BNB | DOWN | 0.63 | 0.73 | 0.69 |
| 01-02 04:30 | +5 | BNB | DOWN | 0.63 | 0.70 | 0.38 |
| 01-02 04:30 | +10 stop | BTC | DOWN | 0.64 | 0.76 | 0.90 |
| 01-02 04:30 | +20 | BTC | DOWN | 0.64 | 0.87 | 2.05 |
| 01-02 04:30 | +15 | BTC | DOWN | 0.64 | 0.79 | 1.21 |
| 01-02 04:30 | +10 | BTC | DOWN | 0.63 | 0.76 | 1.00 |
| 01-02 04:30 | +5 | BTC | DOWN | 0.64 | 0.70 | 0.28 |
| 01-02 04:30 | +10 stop | ETH | DOWN | 0.60 | 0.80 | 1.71 |
| 01-02 04:30 | +20 | ETH | DOWN | 0.60 | 0.80 | 1.71 |
| 01-02 04:30 | +15 | ETH | DOWN | 0.60 | 0.80 | 1.71 |
| 01-02 04:30 | +10 | ETH | DOWN | 0.60 | 0.80 | 1.71 |
| 01-02 04:30 | +5 | ETH | DOWN | 0.60 | 0.69 | 0.58 |
| 01-02 04:30 | +10 stop | ZEC | DOWN | 0.58 | 0.70 | 0.87 |
| 01-02 04:30 | +20 | ZEC | DOWN | 0.58 | 0.84 | 2.32 |
| 01-02 04:30 | +15 | ZEC | DOWN | 0.58 | 0.84 | 2.32 |
| 01-02 04:30 | +10 | ZEC | DOWN | 0.59 | 0.70 | 0.78 |
| 01-02 04:30 | +5 | ZEC | DOWN | 0.59 | 0.64 | 0.16 |
| 01-02 04:27 | +10 stop | SOL | DOWN | 0.65 | 0.84 | 1.64 |
| 01-02 04:26 | +10 stop | SOL | DOWN | 0.50 | 0.67 | 1.36 |
| 01-02 04:24 | +10 stop | XRP | UP | 0.68 | 0.79 | 0.82 |
| 01-02 04:24 | +20 | XRP | UP | 0.65 | 0.85 | 1.75 |
| 01-02 04:24 | +15 | XRP | UP | 0.65 | 0.85 | 1.75 |
| 01-02 04:24 | +10 | XRP | UP | 0.65 | 0.75 | 0.70 |
| 01-02 04:24 | +5 | XRP | UP | 0.64 | 0.75 | 0.79 |
