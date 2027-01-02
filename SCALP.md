# Range-Scalp Bot

*Updated Sat Jan 02 11:11 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 110701 | 96597 | 14104 (292) | 2 | $-29598.35 | -4.3% |
| **+10¢** | 81833 | 65299 | 16534 (364) | 2 | $-28153.16 | -5.5% |
| **+15¢** | 68405 | 50625 | 17780 (460) | 3 | $-25300.52 | -5.9% |
| **+20¢** | 60886 | 42192 | 18694 (565) | 3 | $-22618.87 | -5.9% |
| **+10¢ (15¢ stop)** | 132930 | 132533 | 397 (240) | 0 | $-46598.79 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-02 11:09 | +10 stop | XRP | UP | 0.70 | 0.52 | -2.13 |
| 01-02 11:07 | +5 | XRP | DOWN | 0.70 | open |  |
| 01-02 11:06 | +10 stop | BTC | UP | 0.61 | 0.71 | 0.68 |
| 01-02 11:05 | +10 stop | XRP | DOWN | 0.60 | 0.44 | -1.95 |
| 01-02 11:05 | +10 | XRP | DOWN | 0.60 | open |  |
| 01-02 11:05 | +5 | XRP | DOWN | 0.60 | 0.65 | 0.17 |
| 01-02 11:04 | +5 | XRP | DOWN | 0.51 | 0.66 | 1.16 |
| 01-02 11:04 | +5 | SOL | UP | 0.63 | 0.69 | 0.28 |
| 01-02 11:03 | +5 | BTC | DOWN | 0.52 | open |  |
| 01-02 11:03 | +10 stop | XRP | DOWN | 0.53 | 0.66 | 0.96 |
| 01-02 11:03 | +20 | XRP | DOWN | 0.53 | open |  |
| 01-02 11:03 | +15 | XRP | DOWN | 0.53 | open |  |
| 01-02 11:03 | +10 | XRP | DOWN | 0.53 | 0.66 | 0.96 |
| 01-02 11:03 | +5 | XRP | DOWN | 0.53 | 0.58 | 0.14 |
| 01-02 11:02 | +10 stop | SOL | UP | 0.56 | 0.69 | 0.97 |
| 01-02 11:02 | +10 | SOL | UP | 0.56 | 0.69 | 0.97 |
| 01-02 11:02 | +5 | SOL | UP | 0.56 | 0.61 | 0.15 |
| 01-02 11:01 | +10 stop | BNB | UP | 0.68 | 0.83 | 1.24 |
| 01-02 11:01 | +20 | BNB | UP | 0.68 | 0.88 | 1.76 |
| 01-02 11:01 | +15 | BNB | UP | 0.68 | 0.83 | 1.24 |
| 01-02 11:01 | +10 | BNB | UP | 0.68 | 0.83 | 1.24 |
| 01-02 11:01 | +5 | BNB | UP | 0.68 | 0.77 | 0.61 |
| 01-02 11:01 | +10 stop | BTC | DOWN | 0.50 | 0.34 | -1.94 |
| 01-02 11:01 | +20 | BTC | DOWN | 0.50 | open |  |
| 01-02 11:01 | +15 | BTC | DOWN | 0.50 | open |  |
| 01-02 11:01 | +10 | BTC | DOWN | 0.50 | open |  |
| 01-02 11:01 | +5 | BTC | DOWN | 0.50 | 0.57 | 0.34 |
| 01-02 11:01 | +10 stop | HYPE | UP | 0.69 | 0.80 | 0.85 |
| 01-02 11:01 | +20 | HYPE | UP | 0.69 | 0.89 | 1.80 |
| 01-02 11:01 | +15 | HYPE | UP | 0.67 | 0.84 | 1.44 |
| 01-02 11:01 | +10 | HYPE | UP | 0.67 | 0.77 | 0.71 |
| 01-02 11:01 | +5 | HYPE | UP | 0.67 | 0.74 | 0.40 |
| 01-02 11:01 | +10 stop | SOL | DOWN | 0.50 | 0.61 | 0.75 |
| 01-02 11:01 | +20 | SOL | DOWN | 0.50 | open |  |
| 01-02 11:01 | +15 | SOL | DOWN | 0.50 | open |  |
| 01-02 11:01 | +10 | SOL | DOWN | 0.50 | 0.61 | 0.75 |
| 01-02 11:01 | +5 | SOL | DOWN | 0.50 | 0.61 | 0.75 |
| 01-02 11:01 | +10 stop | DOGE | UP | 0.57 | 0.67 | 0.66 |
| 01-02 11:01 | +20 | DOGE | UP | 0.57 | 0.77 | 1.69 |
| 01-02 11:01 | +15 | DOGE | UP | 0.57 | 0.72 | 1.17 |
