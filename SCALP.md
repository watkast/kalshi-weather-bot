# Range-Scalp Bot

*Updated Sat Jan 02 05:15 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 110395 | 96333 | 14062 (292) | 0 | $-29489.96 | -4.2% |
| **+10¢** | 81618 | 65134 | 16484 (364) | 0 | $-28035.42 | -5.5% |
| **+15¢** | 68223 | 50492 | 17731 (460) | 0 | $-25214.87 | -5.9% |
| **+20¢** | 60719 | 42079 | 18640 (564) | 0 | $-22537.12 | -5.9% |
| **+10¢ (15¢ stop)** | 132574 | 132177 | 397 (240) | 0 | $-46518.14 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-02 05:14 | +10 stop | BTC | UP | 0.60 | 0.33 | -3.03 |
| 01-02 05:13 | +10 stop | DOGE | UP | 0.37 | 0.63 | 2.26 |
| 01-02 05:13 | +20 | DOGE | UP | 0.37 | 0.63 | 2.26 |
| 01-02 05:13 | +15 | DOGE | UP | 0.37 | 0.63 | 2.26 |
| 01-02 05:13 | +10 | DOGE | UP | 0.38 | 0.63 | 2.16 |
| 01-02 05:13 | +5 | DOGE | UP | 0.37 | 0.63 | 2.26 |
| 01-02 05:11 | +20 | NEAR | DOWN | 0.71 | 0.94 | 2.08 |
| 01-02 05:11 | +15 | NEAR | DOWN | 0.70 | 0.87 | 1.47 |
| 01-02 05:11 | +10 | NEAR | DOWN | 0.69 | 0.87 | 1.57 |
| 01-02 05:11 | +5 | NEAR | DOWN | 0.64 | 0.73 | 0.59 |
| 01-02 05:11 | +10 stop | ZEC | DOWN | 0.65 | 0.37 | -3.13 |
| 01-02 05:11 | +15 | ZEC | DOWN | 0.65 | 0.84 | 1.64 |
| 01-02 05:11 | +10 | ZEC | DOWN | 0.65 | 0.84 | 1.64 |
| 01-02 05:11 | +5 | ZEC | DOWN | 0.65 | 0.70 | 0.19 |
| 01-02 05:11 | +10 stop | XRP | DOWN | 0.55 | 0.35 | -2.34 |
| 01-02 05:11 | +10 | XRP | DOWN | 0.55 | 0.83 | 2.52 |
| 01-02 05:11 | +5 | XRP | DOWN | 0.55 | 0.60 | 0.15 |
| 01-02 05:10 | +5 | BTC | DOWN | 0.62 | yes | -6.37 |
| 01-02 05:09 | +10 stop | BTC | DOWN | 0.61 | 0.43 | -2.15 |
| 01-02 05:09 | +10 | XRP | DOWN | 0.63 | 0.73 | 0.69 |
| 01-02 05:09 | +5 | XRP | DOWN | 0.63 | 0.70 | 0.39 |
| 01-02 05:09 | +5 | BTC | DOWN | 0.56 | 0.65 | 0.56 |
| 01-02 05:09 | +5 | XRP | DOWN | 0.63 | 0.69 | 0.28 |
| 01-02 05:08 | +10 stop | XRP | DOWN | 0.70 | 0.55 | -1.83 |
| 01-02 05:08 | +10 stop | BTC | DOWN | 0.70 | 0.54 | -1.93 |
| 01-02 05:07 | +5 | HYPE | DOWN | 0.68 | 0.84 | 1.34 |
| 01-02 05:07 | +10 stop | HYPE | DOWN | 0.67 | 0.84 | 1.44 |
| 01-02 05:07 | +10 stop | BTC | UP | 0.56 | 0.39 | -2.05 |
| 01-02 05:07 | +10 stop | DOGE | DOWN | 0.67 | 0.77 | 0.71 |
| 01-02 05:06 | +15 | NEAR | DOWN | 0.60 | 0.76 | 1.30 |
| 01-02 05:06 | +10 stop | XRP | UP | 0.66 | 0.49 | -2.04 |
| 01-02 05:06 | +10 stop | BNB | DOWN | 0.56 | 0.73 | 1.38 |
| 01-02 05:06 | +10 | BNB | DOWN | 0.56 | 0.73 | 1.43 |
| 01-02 05:06 | +5 | BNB | DOWN | 0.56 | 0.65 | 0.61 |
| 01-02 05:06 | +5 | SOL | DOWN | 0.54 | 0.59 | 0.15 |
| 01-02 05:05 | +10 | NEAR | DOWN | 0.65 | 0.76 | 0.81 |
| 01-02 05:05 | +5 | NEAR | DOWN | 0.65 | 0.74 | 0.60 |
| 01-02 05:05 | +5 | ZEC | UP | 0.57 | 0.62 | 0.15 |
| 01-02 05:05 | +10 stop | NEAR | DOWN | 0.59 | 0.69 | 0.68 |
| 01-02 05:05 | +10 stop | ZEC | UP | 0.50 | 0.62 | 0.85 |
