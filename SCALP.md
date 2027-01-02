# Range-Scalp Bot

*Updated Sat Jan 02 12:43 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 110812 | 96695 | 14117 (292) | 1 | $-29625.26 | -4.3% |
| **+10¢** | 81915 | 65362 | 16553 (364) | 0 | $-28209.19 | -5.5% |
| **+15¢** | 68474 | 50676 | 17798 (460) | 0 | $-25334.25 | -5.9% |
| **+20¢** | 60945 | 42233 | 18712 (565) | 0 | $-22640.47 | -5.9% |
| **+10¢ (15¢ stop)** | 133061 | 132664 | 397 (240) | 0 | $-46676.90 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-02 12:38 | +10 stop | DOGE | DOWN | 0.61 | 0.83 | 1.93 |
| 01-02 12:38 | +15 | DOGE | DOWN | 0.61 | 0.83 | 1.93 |
| 01-02 12:38 | +10 | DOGE | DOWN | 0.61 | 0.83 | 1.93 |
| 01-02 12:38 | +5 | DOGE | DOWN | 0.61 | 0.83 | 1.93 |
| 01-02 12:36 | +10 stop | DOGE | UP | 0.53 | 0.38 | -1.85 |
| 01-02 12:36 | +5 | HYPE | UP | 0.50 | open |  |
| 01-02 12:35 | +5 | BTC | DOWN | 0.70 | 0.86 | 1.36 |
| 01-02 12:35 | +5 | HYPE | UP | 0.60 | 0.65 | 0.18 |
| 01-02 12:34 | +5 | XRP | DOWN | 0.66 | 0.71 | 0.19 |
| 01-02 12:34 | +10 stop | DOGE | DOWN | 0.51 | 0.34 | -2.03 |
| 01-02 12:33 | +10 stop | DOGE | UP | 0.53 | 0.38 | -1.85 |
| 01-02 12:33 | +5 | XRP | DOWN | 0.65 | 0.72 | 0.39 |
| 01-02 12:32 | +5 | HYPE | UP | 0.60 | 0.66 | 0.27 |
| 01-02 12:32 | +10 stop | XRP | DOWN | 0.63 | 0.78 | 1.20 |
| 01-02 12:32 | +20 | XRP | DOWN | 0.64 | 0.90 | 2.38 |
| 01-02 12:32 | +15 | XRP | DOWN | 0.64 | 0.80 | 1.31 |
| 01-02 12:32 | +10 | XRP | DOWN | 0.64 | 0.78 | 1.10 |
| 01-02 12:32 | +5 | XRP | DOWN | 0.63 | 0.68 | 0.17 |
| 01-02 12:32 | +10 stop | ZEC | DOWN | 0.68 | 0.79 | 0.82 |
| 01-02 12:32 | +10 | ZEC | DOWN | 0.68 | 0.79 | 0.82 |
| 01-02 12:32 | +5 | ZEC | DOWN | 0.68 | 0.79 | 0.82 |
| 01-02 12:32 | +10 stop | DOGE | DOWN | 0.62 | 0.45 | -2.05 |
| 01-02 12:32 | +20 | DOGE | DOWN | 0.62 | 0.83 | 1.83 |
| 01-02 12:32 | +15 | DOGE | DOWN | 0.62 | 0.77 | 1.20 |
| 01-02 12:32 | +10 | DOGE | DOWN | 0.62 | 0.77 | 1.20 |
| 01-02 12:32 | +5 | DOGE | DOWN | 0.62 | 0.77 | 1.20 |
| 01-02 12:32 | +10 stop | NEAR | DOWN | 0.70 | 0.82 | 0.94 |
| 01-02 12:32 | +5 | NEAR | DOWN | 0.70 | 0.79 | 0.63 |
| 01-02 12:31 | +5 | ZEC | DOWN | 0.64 | 0.72 | 0.50 |
| 01-02 12:31 | +10 stop | BTC | DOWN | 0.63 | 0.74 | 0.79 |
| 01-02 12:31 | +20 | BTC | DOWN | 0.63 | 0.86 | 2.04 |
| 01-02 12:31 | +15 | BTC | DOWN | 0.63 | 0.86 | 2.04 |
| 01-02 12:31 | +10 | BTC | DOWN | 0.63 | 0.74 | 0.79 |
| 01-02 12:31 | +5 | BTC | DOWN | 0.63 | 0.72 | 0.58 |
| 01-02 12:31 | +10 stop | HYPE | DOWN | 0.47 | 0.57 | 0.64 |
| 01-02 12:31 | +20 | HYPE | DOWN | 0.47 | 0.81 | 3.11 |
| 01-02 12:31 | +15 | HYPE | DOWN | 0.47 | 0.64 | 1.35 |
| 01-02 12:31 | +10 | HYPE | DOWN | 0.47 | 0.57 | 0.64 |
| 01-02 12:31 | +5 | HYPE | DOWN | 0.47 | 0.54 | 0.34 |
| 01-02 12:31 | +10 stop | NEAR | DOWN | 0.60 | 0.27 | -3.61 |
