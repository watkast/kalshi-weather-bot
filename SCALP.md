# Range-Scalp Bot

*Updated Sat Jan 02 12:12 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 110771 | 96660 | 14111 (292) | 3 | $-29606.38 | -4.2% |
| **+10¢** | 81884 | 65341 | 16543 (364) | 3 | $-28168.23 | -5.5% |
| **+15¢** | 68448 | 50658 | 17790 (460) | 3 | $-25311.80 | -5.9% |
| **+20¢** | 60923 | 42220 | 18703 (565) | 3 | $-22613.31 | -5.9% |
| **+10¢ (15¢ stop)** | 133015 | 132618 | 397 (240) | 0 | $-46628.96 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-02 12:08 | +10 stop | NEAR | UP | 0.41 | 0.66 | 2.17 |
| 01-02 12:07 | +10 stop | NEAR | DOWN | 0.55 | 0.36 | -2.25 |
| 01-02 12:07 | +10 stop | SOL | DOWN | 0.67 | 0.46 | -2.43 |
| 01-02 12:07 | +20 | SOL | DOWN | 0.67 | open |  |
| 01-02 12:07 | +15 | SOL | DOWN | 0.67 | open |  |
| 01-02 12:07 | +10 | SOL | DOWN | 0.67 | open |  |
| 01-02 12:07 | +5 | SOL | DOWN | 0.66 | open |  |
| 01-02 12:07 | +10 stop | XRP | UP | 0.52 | 0.72 | 1.67 |
| 01-02 12:06 | +5 | BTC | DOWN | 0.61 | open |  |
| 01-02 12:06 | +10 stop | ETH | UP | 0.68 | 0.79 | 0.82 |
| 01-02 12:06 | +5 | DOGE | UP | 0.65 | 0.74 | 0.60 |
| 01-02 12:06 | +10 stop | BTC | DOWN | 0.60 | 0.42 | -2.15 |
| 01-02 12:06 | +10 | BTC | DOWN | 0.60 | open |  |
| 01-02 12:06 | +5 | BTC | DOWN | 0.60 | 0.65 | 0.17 |
| 01-02 12:05 | +10 stop | ETH | UP | 0.56 | 0.72 | 1.27 |
| 01-02 12:04 | +10 stop | ZEC | DOWN | 0.70 | 0.84 | 1.15 |
| 01-02 12:04 | +10 | ZEC | DOWN | 0.70 | 0.84 | 1.15 |
| 01-02 12:04 | +5 | ZEC | DOWN | 0.70 | 0.84 | 1.15 |
| 01-02 12:03 | +10 stop | SOL | DOWN | 0.70 | 0.80 | 0.73 |
| 01-02 12:03 | +15 | SOL | DOWN | 0.70 | 0.86 | 1.36 |
| 01-02 12:03 | +10 | SOL | DOWN | 0.70 | 0.80 | 0.73 |
| 01-02 12:03 | +5 | SOL | DOWN | 0.70 | 0.78 | 0.52 |
| 01-02 12:02 | +10 stop | ZEC | DOWN | 0.67 | 0.77 | 0.71 |
| 01-02 12:02 | +20 | ZEC | DOWN | 0.67 | 0.88 | 1.86 |
| 01-02 12:02 | +15 | ZEC | DOWN | 0.67 | 0.84 | 1.44 |
| 01-02 12:02 | +10 | ZEC | DOWN | 0.67 | 0.77 | 0.71 |
| 01-02 12:02 | +5 | ZEC | DOWN | 0.67 | 0.77 | 0.71 |
| 01-02 12:02 | +5 | NEAR | UP | 0.62 | 0.72 | 0.68 |
| 01-02 12:01 | +10 stop | BNB | DOWN | 0.49 | 0.65 | 1.26 |
| 01-02 12:01 | +20 | BNB | DOWN | 0.49 | 0.72 | 1.97 |
| 01-02 12:01 | +15 | BNB | DOWN | 0.49 | 0.65 | 1.26 |
| 01-02 12:01 | +10 | BNB | DOWN | 0.49 | 0.65 | 1.26 |
| 01-02 12:01 | +5 | BNB | DOWN | 0.49 | 0.56 | 0.34 |
| 01-02 12:01 | +10 stop | HYPE | DOWN | 0.55 | 0.65 | 0.66 |
| 01-02 12:01 | +20 | HYPE | DOWN | 0.54 | 0.78 | 2.09 |
| 01-02 12:01 | +15 | HYPE | DOWN | 0.54 | 0.72 | 1.47 |
| 01-02 12:01 | +10 | HYPE | DOWN | 0.54 | 0.65 | 0.76 |
| 01-02 12:01 | +5 | HYPE | DOWN | 0.54 | 0.61 | 0.35 |
| 01-02 12:01 | +10 stop | SOL | DOWN | 0.55 | 0.71 | 1.27 |
| 01-02 12:01 | +20 | SOL | DOWN | 0.54 | 0.78 | 2.09 |
