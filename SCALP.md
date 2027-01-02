# Range-Scalp Bot

*Updated Sat Jan 02 01:10 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 110058 | 96032 | 14026 (292) | 2 | $-29432.43 | -4.3% |
| **+10¢** | 81375 | 64935 | 16440 (363) | 2 | $-27992.34 | -5.5% |
| **+15¢** | 68037 | 50357 | 17680 (458) | 2 | $-25131.78 | -5.9% |
| **+20¢** | 60545 | 41959 | 18586 (562) | 2 | $-22475.93 | -5.9% |
| **+10¢ (15¢ stop)** | 132220 | 131823 | 397 (240) | 0 | $-46435.10 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-02 01:05 | +10 stop | ZEC | UP | 0.71 | 0.84 | 1.05 |
| 01-02 01:04 | +10 | BNB | UP | 0.66 | 0.80 | 1.12 |
| 01-02 01:03 | +5 | BNB | UP | 0.67 | 0.80 | 1.02 |
| 01-02 01:03 | +10 stop | ZEC | DOWN | 0.59 | 0.42 | -2.05 |
| 01-02 01:03 | +10 | ZEC | DOWN | 0.59 | open |  |
| 01-02 01:03 | +5 | ZEC | DOWN | 0.58 | open |  |
| 01-02 01:03 | +10 stop | BTC | UP | 0.58 | 0.70 | 0.87 |
| 01-02 01:03 | +10 | BTC | UP | 0.58 | 0.70 | 0.87 |
| 01-02 01:03 | +5 | BTC | UP | 0.58 | 0.70 | 0.87 |
| 01-02 01:03 | +15 | SOL | UP | 0.71 | 0.87 | 1.37 |
| 01-02 01:03 | +5 | XRP | UP | 0.59 | 0.64 | 0.16 |
| 01-02 01:02 | +5 | BNB | UP | 0.54 | 0.61 | 0.32 |
| 01-02 01:02 | +10 stop | ETH | UP | 0.63 | 0.76 | 1.02 |
| 01-02 01:02 | +10 | ETH | UP | 0.62 | 0.76 | 1.10 |
| 01-02 01:02 | +5 | ETH | UP | 0.62 | 0.71 | 0.58 |
| 01-02 01:02 | +5 | NEAR | UP | 0.67 | 0.74 | 0.40 |
| 01-02 01:02 | +10 stop | SOL | UP | 0.69 | 0.79 | 0.73 |
| 01-02 01:02 | +10 | SOL | UP | 0.69 | 0.79 | 0.73 |
| 01-02 01:02 | +5 | SOL | UP | 0.71 | 0.78 | 0.42 |
| 01-02 01:02 | +10 stop | BNB | UP | 0.56 | 0.67 | 0.80 |
| 01-02 01:02 | +20 | BNB | UP | 0.54 | 0.80 | 2.30 |
| 01-02 01:02 | +15 | BNB | UP | 0.56 | 0.71 | 1.21 |
| 01-02 01:02 | +10 | BNB | UP | 0.54 | 0.64 | 0.65 |
| 01-02 01:02 | +5 | BNB | UP | 0.54 | 0.62 | 0.45 |
| 01-02 01:02 | +10 stop | BTC | UP | 0.50 | 0.60 | 0.65 |
| 01-02 01:02 | +20 | BTC | UP | 0.50 | 0.70 | 1.67 |
| 01-02 01:02 | +15 | BTC | UP | 0.50 | 0.70 | 1.67 |
| 01-02 01:02 | +10 | BTC | UP | 0.50 | 0.60 | 0.65 |
| 01-02 01:02 | +5 | BTC | UP | 0.50 | 0.60 | 0.65 |
| 01-02 01:01 | +10 stop | DOGE | DOWN | 0.55 | 0.38 | -2.05 |
| 01-02 01:01 | +20 | DOGE | DOWN | 0.55 | open |  |
| 01-02 01:01 | +15 | DOGE | DOWN | 0.55 | open |  |
| 01-02 01:01 | +10 | DOGE | DOWN | 0.55 | open |  |
| 01-02 01:01 | +5 | DOGE | DOWN | 0.55 | open |  |
| 01-02 01:01 | +10 stop | ZEC | DOWN | 0.60 | 0.73 | 0.99 |
| 01-02 01:01 | +20 | ZEC | DOWN | 0.60 | open |  |
| 01-02 01:01 | +15 | ZEC | DOWN | 0.60 | open |  |
| 01-02 01:01 | +10 | ZEC | DOWN | 0.60 | 0.73 | 0.99 |
| 01-02 01:01 | +5 | ZEC | DOWN | 0.60 | 0.65 | 0.17 |
| 01-02 01:01 | +10 stop | ETH | UP | 0.61 | 0.71 | 0.68 |
