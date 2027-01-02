# Range-Scalp Bot

*Updated Sat Jan 02 00:39 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 110026 | 96000 | 14026 (292) | 1 | $-29453.76 | -4.3% |
| **+10¢** | 81346 | 64907 | 16439 (363) | 4 | $-28015.85 | -5.5% |
| **+15¢** | 68014 | 50335 | 17679 (458) | 5 | $-25159.65 | -5.9% |
| **+20¢** | 60524 | 41939 | 18585 (562) | 5 | $-22510.42 | -5.9% |
| **+10¢ (15¢ stop)** | 132191 | 131794 | 397 (240) | 2 | $-46445.57 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-02 00:39 | +5 | DOGE | UP | 0.50 | 0.67 | 1.36 |
| 01-02 00:38 | +10 stop | NEAR | DOWN | 0.68 | open |  |
| 01-02 00:38 | +20 | NEAR | DOWN | 0.67 | open |  |
| 01-02 00:38 | +15 | NEAR | DOWN | 0.67 | open |  |
| 01-02 00:38 | +10 | NEAR | DOWN | 0.67 | open |  |
| 01-02 00:38 | +5 | NEAR | DOWN | 0.68 | 0.73 | 0.20 |
| 01-02 00:38 | +10 stop | BTC | UP | 0.66 | 0.46 | -2.34 |
| 01-02 00:38 | +10 stop | DOGE | UP | 0.66 | open |  |
| 01-02 00:37 | +10 stop | ETH | DOWN | 0.66 | 0.47 | -2.24 |
| 01-02 00:37 | +15 | ETH | DOWN | 0.66 | open |  |
| 01-02 00:37 | +10 | ETH | DOWN | 0.66 | 0.76 | 0.71 |
| 01-02 00:37 | +5 | ETH | DOWN | 0.66 | 0.72 | 0.29 |
| 01-02 00:37 | +10 stop | BNB | DOWN | 0.46 | 0.28 | -2.13 |
| 01-02 00:37 | +10 | BNB | DOWN | 0.46 | open |  |
| 01-02 00:37 | +5 | BNB | DOWN | 0.46 | open |  |
| 01-02 00:37 | +5 | BTC | DOWN | 0.48 | 0.53 | 0.14 |
| 01-02 00:36 | +10 stop | BTC | DOWN | 0.68 | 0.47 | -2.44 |
| 01-02 00:36 | +10 stop | DOGE | DOWN | 0.67 | 0.47 | -2.34 |
| 01-02 00:35 | +10 stop | ETH | DOWN | 0.62 | 0.74 | 0.89 |
| 01-02 00:33 | +10 stop | BNB | UP | 0.57 | 0.34 | -2.64 |
| 01-02 00:33 | +10 stop | ETH | UP | 0.61 | 0.46 | -1.85 |
| 01-02 00:33 | +10 stop | BTC | UP | 0.69 | 0.48 | -2.43 |
| 01-02 00:33 | +10 stop | DOGE | UP | 0.62 | 0.40 | -2.54 |
| 01-02 00:33 | +20 | DOGE | UP | 0.62 | open |  |
| 01-02 00:33 | +15 | DOGE | UP | 0.62 | open |  |
| 01-02 00:33 | +10 | DOGE | UP | 0.62 | open |  |
| 01-02 00:33 | +5 | DOGE | UP | 0.62 | 0.70 | 0.48 |
| 01-02 00:33 | +5 | NEAR | DOWN | 0.56 | 0.65 | 0.56 |
| 01-02 00:33 | +5 | ZEC | DOWN | 0.65 | 0.73 | 0.50 |
| 01-02 00:32 | +5 | XRP | DOWN | 0.70 | 0.77 | 0.42 |
| 01-02 00:32 | +10 stop | ETH | DOWN | 0.63 | 0.46 | -2.05 |
| 01-02 00:32 | +20 | ETH | DOWN | 0.63 | open |  |
| 01-02 00:32 | +15 | ETH | DOWN | 0.63 | 0.81 | 1.52 |
| 01-02 00:32 | +10 | ETH | DOWN | 0.63 | 0.74 | 0.79 |
| 01-02 00:32 | +5 | ETH | DOWN | 0.63 | 0.74 | 0.79 |
| 01-02 00:32 | +10 stop | BNB | DOWN | 0.55 | 0.39 | -1.95 |
| 01-02 00:32 | +20 | BNB | DOWN | 0.55 | open |  |
| 01-02 00:32 | +15 | BNB | DOWN | 0.55 | open |  |
| 01-02 00:32 | +10 | BNB | DOWN | 0.55 | 0.65 | 0.66 |
| 01-02 00:32 | +5 | BNB | DOWN | 0.55 | 0.65 | 0.66 |
