# Range-Scalp Bot

*Updated Sat Jan 02 12:22 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 110783 | 96669 | 14114 (292) | 9 | $-29623.82 | -4.3% |
| **+10¢** | 81893 | 65346 | 16547 (364) | 7 | $-28190.46 | -5.5% |
| **+15¢** | 68455 | 50661 | 17794 (460) | 7 | $-25334.90 | -5.9% |
| **+20¢** | 60929 | 42222 | 18707 (565) | 7 | $-22636.74 | -5.9% |
| **+10¢ (15¢ stop)** | 133032 | 132635 | 397 (240) | 5 | $-46643.69 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-02 12:22 | +10 stop | BNB | DOWN | 0.54 | open |  |
| 01-02 12:22 | +10 stop | SOL | DOWN | 0.46 | 0.57 | 0.74 |
| 01-02 12:21 | +10 stop | SOL | DOWN | 0.57 | 0.68 | 0.76 |
| 01-02 12:21 | +5 | NEAR | DOWN | 0.64 | open |  |
| 01-02 12:20 | +10 stop | NEAR | DOWN | 0.63 | open |  |
| 01-02 12:20 | +10 stop | DOGE | DOWN | 0.62 | open |  |
| 01-02 12:20 | +10 stop | SOL | DOWN | 0.53 | 0.64 | 0.75 |
| 01-02 12:20 | +10 stop | ZEC | DOWN | 0.61 | open |  |
| 01-02 12:19 | +10 stop | HYPE | DOWN | 0.60 | 0.44 | -1.95 |
| 01-02 12:19 | +10 stop | XRP | DOWN | 0.61 | open |  |
| 01-02 12:19 | +10 | XRP | DOWN | 0.61 | open |  |
| 01-02 12:18 | +10 stop | NEAR | UP | 0.56 | 0.40 | -1.95 |
| 01-02 12:18 | +10 stop | XRP | UP | 0.47 | 0.59 | 0.85 |
| 01-02 12:18 | +15 | XRP | UP | 0.47 | open |  |
| 01-02 12:18 | +10 | XRP | UP | 0.47 | 0.59 | 0.85 |
| 01-02 12:18 | +10 stop | ZEC | UP | 0.65 | 0.50 | -1.84 |
| 01-02 12:18 | +10 | ZEC | UP | 0.57 | open |  |
| 01-02 12:18 | +5 | ZEC | UP | 0.57 | open |  |
| 01-02 12:17 | +5 | XRP | UP | 0.70 | open |  |
| 01-02 12:17 | +5 | BTC | UP | 0.61 | open |  |
| 01-02 12:17 | +5 | ETH | UP | 0.61 | open |  |
| 01-02 12:17 | +5 | BNB | UP | 0.59 | open |  |
| 01-02 12:16 | +10 stop | BTC | DOWN | 0.49 | 0.65 | 1.26 |
| 01-02 12:16 | +20 | BTC | DOWN | 0.49 | 0.74 | 2.18 |
| 01-02 12:16 | +15 | BTC | DOWN | 0.49 | 0.65 | 1.26 |
| 01-02 12:16 | +10 | BTC | DOWN | 0.49 | 0.65 | 1.26 |
| 01-02 12:16 | +5 | BTC | DOWN | 0.49 | 0.54 | 0.14 |
| 01-02 12:16 | +10 stop | ETH | DOWN | 0.50 | 0.35 | -1.84 |
| 01-02 12:16 | +20 | ETH | DOWN | 0.51 | 0.74 | 1.98 |
| 01-02 12:16 | +15 | ETH | DOWN | 0.51 | 0.74 | 1.98 |
| 01-02 12:16 | +10 | ETH | DOWN | 0.51 | 0.62 | 0.75 |
| 01-02 12:16 | +5 | ETH | DOWN | 0.51 | 0.56 | 0.14 |
| 01-02 12:16 | +10 stop | SOL | UP | 0.66 | 0.50 | -1.94 |
| 01-02 12:16 | +20 | SOL | UP | 0.66 | open |  |
| 01-02 12:16 | +15 | SOL | UP | 0.66 | open |  |
| 01-02 12:16 | +10 | SOL | UP | 0.66 | open |  |
| 01-02 12:16 | +5 | SOL | UP | 0.66 | open |  |
| 01-02 12:16 | +5 | XRP | UP | 0.58 | 0.66 | 0.46 |
| 01-02 12:16 | +5 | ZEC | UP | 0.61 | 0.66 | 0.18 |
| 01-02 12:16 | +10 stop | BNB | UP | 0.53 | 0.36 | -2.05 |
