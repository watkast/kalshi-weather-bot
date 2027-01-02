# Range-Scalp Bot

*Updated Sat Jan 02 05:35 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 110422 | 96352 | 14070 (292) | 5 | $-29536.84 | -4.3% |
| **+10¢** | 81632 | 65139 | 16493 (364) | 7 | $-28092.28 | -5.5% |
| **+15¢** | 68235 | 50495 | 17740 (460) | 8 | $-25271.76 | -5.9% |
| **+20¢** | 60731 | 42082 | 18649 (564) | 7 | $-22592.67 | -5.9% |
| **+10¢ (15¢ stop)** | 132605 | 132208 | 397 (240) | 6 | $-46547.96 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-02 05:35 | +10 stop | BTC | UP | 0.51 | open |  |
| 01-02 05:34 | +5 | BTC | UP | 0.51 | 0.56 | 0.14 |
| 01-02 05:34 | +10 stop | ZEC | DOWN | 0.50 | open |  |
| 01-02 05:34 | +10 stop | NEAR | UP | 0.57 | open |  |
| 01-02 05:33 | +10 stop | BNB | UP | 0.68 | 0.80 | 0.92 |
| 01-02 05:33 | +20 | BNB | UP | 0.68 | open |  |
| 01-02 05:33 | +15 | BNB | UP | 0.68 | open |  |
| 01-02 05:33 | +10 | BNB | UP | 0.68 | 0.80 | 0.92 |
| 01-02 05:33 | +5 | BNB | UP | 0.69 | 0.77 | 0.52 |
| 01-02 05:33 | +10 stop | DOGE | UP | 0.67 | open |  |
| 01-02 05:33 | +15 | DOGE | UP | 0.68 | open |  |
| 01-02 05:33 | +10 | DOGE | UP | 0.68 | open |  |
| 01-02 05:33 | +5 | DOGE | UP | 0.68 | 0.76 | 0.51 |
| 01-02 05:33 | +5 | HYPE | UP | 0.61 | open |  |
| 01-02 05:33 | +10 stop | XRP | UP | 0.64 | 0.49 | -1.85 |
| 01-02 05:33 | +10 stop | SOL | UP | 0.67 | open |  |
| 01-02 05:32 | +5 | ZEC | DOWN | 0.60 | open |  |
| 01-02 05:32 | +5 | ETH | UP | 0.62 | 0.70 | 0.48 |
| 01-02 05:32 | +10 stop | XRP | DOWN | 0.56 | 0.40 | -1.95 |
| 01-02 05:32 | +20 | XRP | DOWN | 0.56 | open |  |
| 01-02 05:32 | +15 | XRP | DOWN | 0.56 | open |  |
| 01-02 05:32 | +10 | XRP | DOWN | 0.56 | open |  |
| 01-02 05:32 | +5 | XRP | DOWN | 0.57 | open |  |
| 01-02 05:31 | +10 stop | NEAR | DOWN | 0.58 | 0.42 | -1.96 |
| 01-02 05:31 | +10 | NEAR | DOWN | 0.59 | open |  |
| 01-02 05:31 | +5 | NEAR | DOWN | 0.58 | open |  |
| 01-02 05:31 | +10 stop | SOL | DOWN | 0.58 | 0.43 | -1.86 |
| 01-02 05:31 | +20 | SOL | DOWN | 0.58 | open |  |
| 01-02 05:31 | +15 | SOL | DOWN | 0.58 | open |  |
| 01-02 05:31 | +10 | SOL | DOWN | 0.58 | open |  |
| 01-02 05:31 | +5 | SOL | DOWN | 0.59 | open |  |
| 01-02 05:31 | +10 stop | BNB | UP | 0.52 | 0.64 | 0.85 |
| 01-02 05:31 | +20 | BNB | UP | 0.52 | 0.72 | 1.67 |
| 01-02 05:31 | +15 | BNB | UP | 0.52 | 0.70 | 1.47 |
| 01-02 05:31 | +10 | BNB | UP | 0.52 | 0.64 | 0.85 |
| 01-02 05:31 | +5 | BNB | UP | 0.52 | 0.64 | 0.85 |
| 01-02 05:31 | +10 stop | ETH | UP | 0.61 | 0.72 | 0.78 |
| 01-02 05:31 | +20 | ETH | UP | 0.61 | 0.82 | 1.82 |
| 01-02 05:31 | +15 | ETH | UP | 0.60 | 0.76 | 1.30 |
| 01-02 05:31 | +10 | ETH | UP | 0.60 | 0.70 | 0.68 |
