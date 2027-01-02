# Range-Scalp Bot

*Updated Sat Jan 02 04:54 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 110360 | 96299 | 14061 (292) | 1 | $-29504.95 | -4.3% |
| **+10¢** | 81594 | 65111 | 16483 (364) | 1 | $-28057.84 | -5.5% |
| **+15¢** | 68204 | 50475 | 17729 (460) | 3 | $-25229.31 | -5.9% |
| **+20¢** | 60703 | 42065 | 18638 (564) | 4 | $-22557.53 | -5.9% |
| **+10¢ (15¢ stop)** | 132540 | 132143 | 397 (240) | 1 | $-46489.89 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-02 04:53 | +10 stop | BTC | DOWN | 0.65 | 0.77 | 0.91 |
| 01-02 04:53 | +20 | BTC | DOWN | 0.64 | open |  |
| 01-02 04:53 | +10 | BTC | DOWN | 0.64 | 0.77 | 1.00 |
| 01-02 04:53 | +5 | BTC | DOWN | 0.65 | 0.77 | 0.91 |
| 01-02 04:53 | +10 stop | XRP | DOWN | 0.66 | 0.78 | 0.91 |
| 01-02 04:53 | +10 | XRP | DOWN | 0.66 | 0.78 | 0.91 |
| 01-02 04:53 | +5 | XRP | DOWN | 0.66 | 0.78 | 0.91 |
| 01-02 04:53 | +10 stop | SOL | DOWN | 0.56 | open |  |
| 01-02 04:52 | +10 stop | SOL | UP | 0.54 | 0.37 | -2.05 |
| 01-02 04:52 | +5 | BTC | DOWN | 0.62 | 0.70 | 0.48 |
| 01-02 04:51 | +15 | BTC | DOWN | 0.68 | open |  |
| 01-02 04:51 | +10 | BTC | DOWN | 0.62 | 0.79 | 1.41 |
| 01-02 04:51 | +5 | BTC | DOWN | 0.59 | 0.65 | 0.27 |
| 01-02 04:51 | +10 stop | HYPE | DOWN | 0.70 | 0.82 | 0.94 |
| 01-02 04:50 | +10 stop | XRP | DOWN | 0.65 | 0.76 | 0.81 |
| 01-02 04:50 | +10 | XRP | DOWN | 0.65 | 0.76 | 0.81 |
| 01-02 04:50 | +5 | XRP | DOWN | 0.65 | 0.70 | 0.19 |
| 01-02 04:50 | +10 stop | DOGE | DOWN | 0.71 | 0.84 | 1.05 |
| 01-02 04:50 | +10 | DOGE | DOWN | 0.71 | 0.84 | 1.05 |
| 01-02 04:50 | +5 | DOGE | DOWN | 0.71 | 0.78 | 0.42 |
| 01-02 04:49 | +10 stop | BTC | DOWN | 0.60 | 0.70 | 0.68 |
| 01-02 04:49 | +5 | BTC | DOWN | 0.60 | 0.66 | 0.27 |
| 01-02 04:49 | +10 stop | SOL | DOWN | 0.59 | 0.44 | -1.85 |
| 01-02 04:48 | +10 stop | DOGE | DOWN | 0.57 | 0.78 | 1.79 |
| 01-02 04:48 | +5 | BNB | DOWN | 0.64 | 0.73 | 0.60 |
| 01-02 04:48 | +10 stop | ZEC | DOWN | 0.68 | 0.83 | 1.24 |
| 01-02 04:48 | +20 | ZEC | DOWN | 0.69 | 0.89 | 1.78 |
| 01-02 04:48 | +15 | ZEC | DOWN | 0.69 | 0.84 | 1.25 |
| 01-02 04:48 | +10 | ZEC | DOWN | 0.69 | 0.83 | 1.15 |
| 01-02 04:48 | +5 | ZEC | DOWN | 0.69 | 0.77 | 0.52 |
| 01-02 04:48 | +5 | ETH | UP | 0.54 | 0.59 | 0.15 |
| 01-02 04:48 | +20 | BNB | DOWN | 0.62 | 0.85 | 2.04 |
| 01-02 04:48 | +15 | BNB | DOWN | 0.62 | 0.79 | 1.41 |
| 01-02 04:48 | +10 | BNB | DOWN | 0.62 | 0.73 | 0.79 |
| 01-02 04:48 | +5 | BNB | DOWN | 0.62 | 0.67 | 0.17 |
| 01-02 04:48 | +10 stop | NEAR | DOWN | 0.61 | 0.72 | 0.78 |
| 01-02 04:48 | +20 | NEAR | DOWN | 0.61 | 0.82 | 1.82 |
| 01-02 04:48 | +15 | NEAR | DOWN | 0.61 | 0.78 | 1.40 |
| 01-02 04:48 | +10 | NEAR | DOWN | 0.61 | 0.72 | 0.78 |
| 01-02 04:48 | +5 | NEAR | DOWN | 0.61 | 0.72 | 0.78 |
