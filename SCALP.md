# Range-Scalp Bot

*Updated Sat Jan 02 09:28 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 110577 | 96481 | 14096 (292) | 3 | $-29628.12 | -4.3% |
| **+10¢** | 81744 | 65224 | 16520 (364) | 3 | $-28166.42 | -5.5% |
| **+15¢** | 68335 | 50569 | 17766 (460) | 3 | $-25316.51 | -5.9% |
| **+20¢** | 60822 | 42142 | 18680 (565) | 3 | $-22647.03 | -5.9% |
| **+10¢ (15¢ stop)** | 132790 | 132393 | 397 (240) | 0 | $-46596.49 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-02 09:28 | +10 stop | BNB | DOWN | 0.21 | 0.61 | 3.70 |
| 01-02 09:28 | +20 | BNB | DOWN | 0.21 | 0.61 | 3.70 |
| 01-02 09:28 | +15 | BNB | DOWN | 0.20 | 0.61 | 3.81 |
| 01-02 09:28 | +10 | BNB | DOWN | 0.21 | 0.61 | 3.71 |
| 01-02 09:28 | +5 | BNB | DOWN | 0.20 | 0.61 | 3.81 |
| 01-02 09:28 | +10 stop | SOL | DOWN | 0.17 | 0.57 | 3.72 |
| 01-02 09:28 | +10 stop | SOL | DOWN | 0.39 | 0.69 | 2.68 |
| 01-02 09:25 | +10 stop | SOL | DOWN | 0.59 | 0.69 | 0.68 |
| 01-02 09:24 | +10 stop | ZEC | UP | 0.69 | 0.54 | -1.83 |
| 01-02 09:24 | +20 | ZEC | UP | 0.67 | open |  |
| 01-02 09:24 | +15 | ZEC | UP | 0.64 | open |  |
| 01-02 09:24 | +10 | ZEC | UP | 0.64 | open |  |
| 01-02 09:24 | +5 | ZEC | UP | 0.64 | open |  |
| 01-02 09:23 | +10 stop | BNB | DOWN | 0.63 | 0.75 | 0.89 |
| 01-02 09:23 | +10 stop | SOL | UP | 0.67 | 0.48 | -2.24 |
| 01-02 09:23 | +20 | SOL | UP | 0.67 | open |  |
| 01-02 09:23 | +15 | SOL | UP | 0.67 | open |  |
| 01-02 09:23 | +10 | SOL | UP | 0.67 | open |  |
| 01-02 09:23 | +5 | SOL | UP | 0.67 | open |  |
| 01-02 09:22 | +5 | BTC | UP | 0.57 | open |  |
| 01-02 09:22 | +10 stop | ETH | UP | 0.63 | 0.46 | -2.05 |
| 01-02 09:22 | +5 | BTC | UP | 0.56 | 0.61 | 0.15 |
| 01-02 09:21 | +10 stop | BTC | UP | 0.60 | 0.31 | -3.22 |
| 01-02 09:21 | +10 | BTC | UP | 0.60 | open |  |
| 01-02 09:21 | +5 | BTC | UP | 0.61 | 0.68 | 0.37 |
| 01-02 09:21 | +5 | BTC | UP | 0.59 | 0.64 | 0.16 |
| 01-02 09:20 | +10 stop | BNB | DOWN | 0.53 | 0.33 | -2.33 |
| 01-02 09:19 | +10 stop | ETH | UP | 0.58 | 0.71 | 0.97 |
| 01-02 09:19 | +10 stop | BTC | UP | 0.54 | 0.64 | 0.65 |
| 01-02 09:19 | +20 | BTC | UP | 0.54 | open |  |
| 01-02 09:19 | +15 | BTC | UP | 0.54 | open |  |
| 01-02 09:19 | +10 | BTC | UP | 0.54 | 0.64 | 0.65 |
| 01-02 09:19 | +5 | BTC | UP | 0.54 | 0.62 | 0.45 |
| 01-02 09:18 | +5 | XRP | UP | 0.66 | 0.71 | 0.19 |
| 01-02 09:18 | +10 stop | SOL | UP | 0.59 | 0.75 | 1.29 |
| 01-02 09:18 | +20 | SOL | UP | 0.59 | 0.80 | 1.81 |
| 01-02 09:18 | +15 | SOL | UP | 0.59 | 0.75 | 1.29 |
| 01-02 09:18 | +10 | SOL | UP | 0.61 | 0.75 | 1.09 |
| 01-02 09:18 | +5 | SOL | UP | 0.61 | 0.68 | 0.37 |
| 01-02 09:17 | +10 stop | BNB | DOWN | 0.60 | 0.42 | -2.15 |
