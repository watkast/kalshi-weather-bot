# Range-Scalp Bot

*Updated Sat Jan 02 05:49 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 110433 | 96360 | 14073 (292) | 0 | $-29550.50 | -4.3% |
| **+10¢** | 81641 | 65146 | 16495 (364) | 0 | $-28097.70 | -5.5% |
| **+15¢** | 68246 | 50505 | 17741 (460) | 0 | $-25260.17 | -5.9% |
| **+20¢** | 60739 | 42089 | 18650 (564) | 1 | $-22583.89 | -5.9% |
| **+10¢ (15¢ stop)** | 132620 | 132223 | 397 (240) | 0 | $-46543.20 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-02 05:45 | +10 stop | ZEC | DOWN | 0.69 | 0.80 | 0.83 |
| 01-02 05:45 | +20 | ZEC | DOWN | 0.69 | open |  |
| 01-02 05:45 | +15 | ZEC | DOWN | 0.69 | 0.87 | 1.57 |
| 01-02 05:45 | +10 | ZEC | DOWN | 0.69 | 0.80 | 0.83 |
| 01-02 05:45 | +5 | ZEC | DOWN | 0.69 | 0.80 | 0.83 |
| 01-02 05:41 | +10 stop | NEAR | UP | 0.70 | 0.80 | 0.73 |
| 01-02 05:40 | +10 stop | BTC | DOWN | 0.52 | 0.37 | -1.85 |
| 01-02 05:40 | +10 stop | NEAR | DOWN | 0.38 | 0.49 | 0.75 |
| 01-02 05:39 | +10 stop | HYPE | UP | 0.64 | 0.77 | 1.00 |
| 01-02 05:39 | +15 | HYPE | UP | 0.64 | 0.85 | 1.84 |
| 01-02 05:39 | +10 | HYPE | UP | 0.65 | 0.77 | 0.91 |
| 01-02 05:39 | +5 | HYPE | UP | 0.65 | 0.71 | 0.29 |
| 01-02 05:38 | +10 stop | BTC | DOWN | 0.67 | 0.52 | -1.84 |
| 01-02 05:38 | +5 | BTC | DOWN | 0.67 | yes | -6.86 |
| 01-02 05:38 | +10 stop | NEAR | UP | 0.58 | 0.42 | -1.96 |
| 01-02 05:38 | +20 | NEAR | UP | 0.58 | 0.80 | 1.90 |
| 01-02 05:38 | +15 | NEAR | UP | 0.60 | 0.77 | 1.40 |
| 01-02 05:37 | +5 | BTC | DOWN | 0.58 | 0.63 | 0.15 |
| 01-02 05:37 | +10 stop | ZEC | DOWN | 0.58 | 0.74 | 1.28 |
| 01-02 05:37 | +5 | ZEC | DOWN | 0.60 | 0.74 | 1.09 |
| 01-02 05:35 | +5 | BTC | DOWN | 0.53 | 0.59 | 0.25 |
| 01-02 05:35 | +10 stop | XRP | DOWN | 0.52 | 0.70 | 1.47 |
| 01-02 05:35 | +10 stop | BTC | UP | 0.51 | 0.36 | -1.85 |
| 01-02 05:34 | +5 | BTC | UP | 0.51 | 0.56 | 0.14 |
| 01-02 05:34 | +10 stop | ZEC | DOWN | 0.50 | 0.63 | 0.99 |
| 01-02 05:34 | +10 stop | NEAR | UP | 0.57 | 0.80 | 2.00 |
| 01-02 05:33 | +10 stop | BNB | UP | 0.68 | 0.80 | 0.92 |
| 01-02 05:33 | +20 | BNB | UP | 0.68 | 0.88 | 1.76 |
| 01-02 05:33 | +15 | BNB | UP | 0.68 | 0.85 | 1.45 |
| 01-02 05:33 | +10 | BNB | UP | 0.68 | 0.80 | 0.92 |
| 01-02 05:33 | +5 | BNB | UP | 0.69 | 0.77 | 0.52 |
| 01-02 05:33 | +10 stop | DOGE | UP | 0.67 | 0.79 | 0.92 |
| 01-02 05:33 | +15 | DOGE | UP | 0.68 | 0.83 | 1.24 |
| 01-02 05:33 | +10 | DOGE | UP | 0.68 | 0.79 | 0.82 |
| 01-02 05:33 | +5 | DOGE | UP | 0.68 | 0.76 | 0.51 |
| 01-02 05:33 | +5 | HYPE | UP | 0.61 | 0.74 | 0.99 |
| 01-02 05:33 | +10 stop | XRP | UP | 0.64 | 0.49 | -1.85 |
| 01-02 05:33 | +10 stop | SOL | UP | 0.67 | 0.77 | 0.71 |
| 01-02 05:32 | +5 | ZEC | DOWN | 0.60 | 0.70 | 0.68 |
| 01-02 05:32 | +5 | ETH | UP | 0.62 | 0.70 | 0.48 |
