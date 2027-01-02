# Range-Scalp Bot

*Updated Sat Jan 02 11:41 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 110729 | 96625 | 14104 (292) | 3 | $-29578.20 | -4.2% |
| **+10¢** | 81853 | 65319 | 16534 (364) | 5 | $-28131.40 | -5.5% |
| **+15¢** | 68421 | 50640 | 17781 (460) | 6 | $-25282.06 | -5.9% |
| **+20¢** | 60901 | 42206 | 18695 (565) | 5 | $-22593.66 | -5.9% |
| **+10¢ (15¢ stop)** | 132964 | 132567 | 397 (240) | 0 | $-46613.21 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-02 11:40 | +10 stop | ZEC | UP | 0.60 | 0.40 | -2.35 |
| 01-02 11:39 | +10 stop | ZEC | DOWN | 0.63 | 0.42 | -2.45 |
| 01-02 11:39 | +10 stop | HYPE | UP | 0.54 | 0.39 | -1.85 |
| 01-02 11:37 | +10 stop | NEAR | DOWN | 0.62 | 0.23 | -4.20 |
| 01-02 11:37 | +15 | NEAR | DOWN | 0.62 | open |  |
| 01-02 11:37 | +10 | NEAR | DOWN | 0.62 | open |  |
| 01-02 11:37 | +5 | NEAR | DOWN | 0.62 | open |  |
| 01-02 11:35 | +10 stop | NEAR | UP | 0.58 | 0.76 | 1.49 |
| 01-02 11:35 | +20 | NEAR | UP | 0.58 | 0.83 | 2.22 |
| 01-02 11:35 | +15 | NEAR | UP | 0.58 | 0.76 | 1.49 |
| 01-02 11:35 | +10 | NEAR | UP | 0.58 | 0.76 | 1.49 |
| 01-02 11:35 | +5 | NEAR | UP | 0.58 | 0.63 | 0.15 |
| 01-02 11:34 | +10 stop | HYPE | DOWN | 0.69 | 0.46 | -2.63 |
| 01-02 11:34 | +10 stop | ZEC | DOWN | 0.70 | 0.53 | -2.03 |
| 01-02 11:34 | +20 | ZEC | DOWN | 0.70 | open |  |
| 01-02 11:34 | +15 | ZEC | DOWN | 0.70 | open |  |
| 01-02 11:34 | +10 | ZEC | DOWN | 0.70 | open |  |
| 01-02 11:34 | +5 | ZEC | DOWN | 0.70 | open |  |
| 01-02 11:33 | +10 stop | HYPE | UP | 0.50 | 0.61 | 0.75 |
| 01-02 11:33 | +10 stop | BTC | DOWN | 0.58 | 0.74 | 1.28 |
| 01-02 11:33 | +10 stop | DOGE | DOWN | 0.65 | 0.76 | 0.81 |
| 01-02 11:33 | +5 | DOGE | DOWN | 0.65 | 0.76 | 0.81 |
| 01-02 11:32 | +10 stop | XRP | DOWN | 0.64 | 0.79 | 1.21 |
| 01-02 11:32 | +10 | XRP | DOWN | 0.64 | 0.79 | 1.21 |
| 01-02 11:32 | +5 | XRP | DOWN | 0.64 | 0.79 | 1.21 |
| 01-02 11:32 | +5 | BTC | DOWN | 0.59 | 0.64 | 0.16 |
| 01-02 11:31 | +5 | DOGE | DOWN | 0.58 | 0.68 | 0.66 |
| 01-02 11:31 | +10 | HYPE | UP | 0.65 | open |  |
| 01-02 11:31 | +10 stop | BNB | DOWN | 0.67 | 0.78 | 0.81 |
| 01-02 11:31 | +20 | BNB | DOWN | 0.67 | 0.88 | 1.86 |
| 01-02 11:31 | +15 | BNB | DOWN | 0.67 | 0.82 | 1.23 |
| 01-02 11:31 | +10 | BNB | DOWN | 0.67 | 0.78 | 0.81 |
| 01-02 11:31 | +5 | BNB | DOWN | 0.67 | 0.74 | 0.40 |
| 01-02 11:31 | +10 stop | ETH | DOWN | 0.68 | 0.79 | 0.82 |
| 01-02 11:31 | +20 | ETH | DOWN | 0.67 | 0.92 | 2.32 |
| 01-02 11:31 | +15 | ETH | DOWN | 0.67 | 0.82 | 1.23 |
| 01-02 11:31 | +10 | ETH | DOWN | 0.67 | 0.79 | 0.92 |
| 01-02 11:31 | +5 | ETH | DOWN | 0.67 | 0.74 | 0.40 |
| 01-02 11:31 | +10 stop | SOL | DOWN | 0.64 | 0.78 | 1.10 |
| 01-02 11:31 | +20 | SOL | DOWN | 0.64 | 0.84 | 1.73 |
