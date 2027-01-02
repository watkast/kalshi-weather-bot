# Range-Scalp Bot

*Updated Sat Jan 02 08:27 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 110501 | 96421 | 14080 (292) | 3 | $-29559.33 | -4.3% |
| **+10¢** | 81692 | 65190 | 16502 (364) | 4 | $-28094.48 | -5.5% |
| **+15¢** | 68289 | 50541 | 17748 (460) | 5 | $-25248.24 | -5.9% |
| **+20¢** | 60781 | 42122 | 18659 (565) | 6 | $-22563.43 | -5.9% |
| **+10¢ (15¢ stop)** | 132709 | 132312 | 397 (240) | 0 | $-46572.88 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-02 08:27 | +10 stop | ETH | DOWN | 0.52 | 0.65 | 0.96 |
| 01-02 08:26 | +10 stop | XRP | UP | 0.45 | 0.57 | 0.84 |
| 01-02 08:26 | +10 stop | ETH | DOWN | 0.53 | 0.68 | 1.16 |
| 01-02 08:26 | +10 stop | HYPE | DOWN | 0.62 | 0.77 | 1.20 |
| 01-02 08:26 | +5 | HYPE | DOWN | 0.62 | 0.77 | 1.20 |
| 01-02 08:26 | +10 stop | XRP | UP | 0.71 | 0.56 | -1.83 |
| 01-02 08:25 | +10 stop | XRP | UP | 0.57 | 0.69 | 0.87 |
| 01-02 08:24 | +10 stop | HYPE | UP | 0.66 | 0.34 | -3.52 |
| 01-02 08:24 | +10 stop | BTC | UP | 0.63 | 0.43 | -2.35 |
| 01-02 08:24 | +10 stop | NEAR | DOWN | 0.68 | 0.82 | 1.13 |
| 01-02 08:24 | +20 | NEAR | DOWN | 0.68 | 0.89 | 1.87 |
| 01-02 08:24 | +15 | NEAR | DOWN | 0.68 | 0.83 | 1.24 |
| 01-02 08:24 | +10 | NEAR | DOWN | 0.68 | 0.82 | 1.13 |
| 01-02 08:24 | +5 | NEAR | DOWN | 0.68 | 0.82 | 1.13 |
| 01-02 08:23 | +5 | HYPE | DOWN | 0.54 | 0.65 | 0.76 |
| 01-02 08:23 | +10 stop | XRP | UP | 0.65 | 0.79 | 1.12 |
| 01-02 08:22 | +10 stop | BNB | UP | 0.64 | 0.45 | -2.25 |
| 01-02 08:22 | +10 stop | DOGE | UP | 0.68 | 0.44 | -2.74 |
| 01-02 08:22 | +10 stop | BTC | UP | 0.71 | 0.38 | -3.62 |
| 01-02 08:21 | +10 stop | ETH | UP | 0.65 | 0.77 | 0.91 |
| 01-02 08:21 | +10 stop | XRP | UP | 0.66 | 0.77 | 0.81 |
| 01-02 08:21 | +10 stop | BNB | DOWN | 0.63 | 0.43 | -2.35 |
| 01-02 08:21 | +10 | BNB | DOWN | 0.63 | 0.79 | 1.31 |
| 01-02 08:21 | +5 | BNB | DOWN | 0.64 | 0.71 | 0.38 |
| 01-02 08:21 | +5 | HYPE | DOWN | 0.65 | 0.72 | 0.39 |
| 01-02 08:20 | +10 stop | ETH | DOWN | 0.51 | 0.35 | -1.94 |
| 01-02 08:20 | +10 stop | DOGE | DOWN | 0.69 | 0.50 | -2.23 |
| 01-02 08:20 | +20 | DOGE | DOWN | 0.65 | 0.88 | 2.06 |
| 01-02 08:20 | +15 | DOGE | DOWN | 0.65 | 0.82 | 1.43 |
| 01-02 08:20 | +10 | DOGE | DOWN | 0.65 | 0.76 | 0.81 |
| 01-02 08:20 | +5 | DOGE | DOWN | 0.65 | 0.76 | 0.81 |
| 01-02 08:18 | +5 | SOL | DOWN | 0.67 | open |  |
| 01-02 08:18 | +10 stop | ZEC | UP | 0.57 | 0.68 | 0.76 |
| 01-02 08:18 | +10 stop | BTC | DOWN | 0.61 | 0.43 | -2.15 |
| 01-02 08:18 | +5 | ZEC | UP | 0.68 | 0.74 | 0.30 |
| 01-02 08:17 | +5 | BNB | DOWN | 0.68 | 0.73 | 0.20 |
| 01-02 08:17 | +5 | HYPE | DOWN | 0.67 | 0.72 | 0.19 |
| 01-02 08:17 | +10 stop | SOL | DOWN | 0.59 | 0.25 | -3.71 |
| 01-02 08:17 | +20 | SOL | DOWN | 0.59 | open |  |
| 01-02 08:17 | +15 | SOL | DOWN | 0.59 | open |  |
