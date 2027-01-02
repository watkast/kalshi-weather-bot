# Range-Scalp Bot

*Updated Sat Jan 02 04:13 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 110314 | 96256 | 14058 (292) | 1 | $-29510.29 | -4.3% |
| **+10¢** | 81555 | 65075 | 16480 (364) | 1 | $-28075.31 | -5.5% |
| **+15¢** | 68180 | 50454 | 17726 (460) | 1 | $-25241.30 | -5.9% |
| **+20¢** | 60680 | 42045 | 18635 (564) | 1 | $-22577.49 | -5.9% |
| **+10¢ (15¢ stop)** | 132484 | 132087 | 397 (240) | 0 | $-46488.98 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-02 04:11 | +10 stop | NEAR | DOWN | 0.59 | 0.28 | -3.42 |
| 01-02 04:10 | +10 stop | NEAR | UP | 0.53 | 0.37 | -1.95 |
| 01-02 04:10 | +10 | NEAR | UP | 0.51 | 0.71 | 1.67 |
| 01-02 04:10 | +5 | NEAR | UP | 0.52 | 0.71 | 1.57 |
| 01-02 04:09 | +10 stop | NEAR | UP | 0.54 | 0.68 | 1.06 |
| 01-02 04:09 | +20 | NEAR | UP | 0.54 | 0.76 | 1.89 |
| 01-02 04:09 | +15 | NEAR | UP | 0.55 | 0.71 | 1.27 |
| 01-02 04:09 | +10 | NEAR | UP | 0.55 | 0.68 | 0.96 |
| 01-02 04:09 | +5 | NEAR | UP | 0.56 | 0.68 | 0.86 |
| 01-02 04:09 | +10 stop | HYPE | DOWN | 0.64 | 0.78 | 1.10 |
| 01-02 04:09 | +10 | XRP | DOWN | 0.71 | 0.81 | 0.75 |
| 01-02 04:09 | +5 | XRP | DOWN | 0.71 | 0.78 | 0.43 |
| 01-02 04:05 | +5 | NEAR | DOWN | 0.67 | 0.72 | 0.19 |
| 01-02 04:04 | +10 stop | HYPE | DOWN | 0.68 | 0.78 | 0.71 |
| 01-02 04:03 | +10 | SOL | DOWN | 0.71 | 0.84 | 1.05 |
| 01-02 04:03 | +5 | SOL | DOWN | 0.71 | 0.77 | 0.32 |
| 01-02 04:02 | +10 stop | XRP | DOWN | 0.65 | 0.75 | 0.70 |
| 01-02 04:02 | +10 | XRP | DOWN | 0.65 | 0.75 | 0.70 |
| 01-02 04:02 | +5 | XRP | DOWN | 0.65 | 0.70 | 0.19 |
| 01-02 04:02 | +10 stop | HYPE | DOWN | 0.49 | 0.61 | 0.85 |
| 01-02 04:02 | +10 stop | NEAR | DOWN | 0.57 | 0.68 | 0.76 |
| 01-02 04:02 | +20 | NEAR | DOWN | 0.57 | 0.79 | 1.90 |
| 01-02 04:02 | +15 | NEAR | DOWN | 0.57 | 0.72 | 1.17 |
| 01-02 04:02 | +10 | NEAR | DOWN | 0.57 | 0.68 | 0.76 |
| 01-02 04:02 | +5 | NEAR | DOWN | 0.57 | 0.63 | 0.25 |
| 01-02 04:02 | +10 stop | ZEC | DOWN | 0.68 | 0.82 | 1.13 |
| 01-02 04:02 | +20 | ZEC | DOWN | 0.69 | 0.89 | 1.78 |
| 01-02 04:02 | +15 | ZEC | DOWN | 0.69 | 0.86 | 1.46 |
| 01-02 04:02 | +10 | ZEC | DOWN | 0.69 | 0.82 | 1.04 |
| 01-02 04:02 | +5 | ZEC | DOWN | 0.69 | 0.75 | 0.31 |
| 01-02 04:01 | +20 | DOGE | DOWN | 0.71 | 0.91 | 1.80 |
| 01-02 04:01 | +15 | DOGE | DOWN | 0.71 | 0.87 | 1.37 |
| 01-02 04:01 | +10 | DOGE | DOWN | 0.71 | 0.82 | 0.84 |
| 01-02 04:01 | +5 | DOGE | DOWN | 0.71 | 0.77 | 0.32 |
| 01-02 04:01 | +10 stop | BNB | DOWN | 0.69 | 0.79 | 0.73 |
| 01-02 04:01 | +20 | BNB | DOWN | 0.69 | 0.91 | 1.97 |
| 01-02 04:01 | +15 | BNB | DOWN | 0.69 | 0.87 | 1.57 |
| 01-02 04:01 | +10 | BNB | DOWN | 0.68 | 0.79 | 0.82 |
| 01-02 04:01 | +5 | BNB | DOWN | 0.68 | 0.79 | 0.82 |
| 01-02 04:01 | +10 stop | BTC | DOWN | 0.69 | 0.80 | 0.83 |
