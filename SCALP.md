# Range-Scalp Bot

*Updated Sat Jan 02 01:40 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 110103 | 96073 | 14030 (292) | 5 | $-29435.76 | -4.3% |
| **+10¢** | 81402 | 64956 | 16446 (363) | 7 | $-28010.31 | -5.5% |
| **+15¢** | 68054 | 50367 | 17687 (458) | 8 | $-25162.47 | -5.9% |
| **+20¢** | 60561 | 41968 | 18593 (562) | 8 | $-22499.73 | -5.9% |
| **+10¢ (15¢ stop)** | 132260 | 131863 | 397 (240) | 0 | $-46454.27 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-02 01:38 | +10 stop | ZEC | UP | 0.63 | 0.46 | -2.05 |
| 01-02 01:37 | +10 stop | DOGE | UP | 0.68 | 0.82 | 1.10 |
| 01-02 01:37 | +10 stop | BTC | UP | 0.69 | 0.83 | 1.15 |
| 01-02 01:37 | +10 stop | ZEC | DOWN | 0.71 | 0.40 | -3.42 |
| 01-02 01:37 | +10 | ZEC | DOWN | 0.71 | 0.81 | 0.74 |
| 01-02 01:37 | +5 | ZEC | DOWN | 0.71 | 0.81 | 0.74 |
| 01-02 01:36 | +10 stop | HYPE | UP | 0.62 | 0.72 | 0.68 |
| 01-02 01:36 | +10 stop | ETH | UP | 0.64 | 0.79 | 1.21 |
| 01-02 01:35 | +5 | DOGE | DOWN | 0.62 | open |  |
| 01-02 01:35 | +10 stop | HYPE | DOWN | 0.62 | 0.41 | -2.44 |
| 01-02 01:35 | +10 | HYPE | DOWN | 0.62 | open |  |
| 01-02 01:35 | +5 | HYPE | DOWN | 0.62 | open |  |
| 01-02 01:35 | +10 stop | SOL | UP | 0.52 | 0.70 | 1.47 |
| 01-02 01:34 | +10 stop | ETH | UP | 0.61 | 0.45 | -1.95 |
| 01-02 01:34 | +5 | BNB | UP | 0.62 | 0.72 | 0.71 |
| 01-02 01:34 | +5 | DOGE | DOWN | 0.53 | 0.59 | 0.25 |
| 01-02 01:33 | +10 stop | HYPE | DOWN | 0.49 | 0.62 | 0.95 |
| 01-02 01:33 | +20 | HYPE | DOWN | 0.49 | open |  |
| 01-02 01:33 | +15 | HYPE | DOWN | 0.49 | open |  |
| 01-02 01:33 | +10 | HYPE | DOWN | 0.49 | 0.62 | 0.95 |
| 01-02 01:33 | +5 | HYPE | DOWN | 0.49 | 0.62 | 0.95 |
| 01-02 01:32 | +5 | BNB | DOWN | 0.52 | 0.57 | 0.14 |
| 01-02 01:32 | +5 | BTC | DOWN | 0.56 | open |  |
| 01-02 01:32 | +10 stop | DOGE | DOWN | 0.53 | 0.38 | -1.85 |
| 01-02 01:32 | +10 | DOGE | DOWN | 0.53 | open |  |
| 01-02 01:32 | +5 | DOGE | DOWN | 0.53 | 0.58 | 0.14 |
| 01-02 01:32 | +5 | XRP | UP | 0.56 | 0.72 | 1.27 |
| 01-02 01:32 | +5 | BTC | DOWN | 0.56 | 0.62 | 0.25 |
| 01-02 01:32 | +5 | ETH | DOWN | 0.56 | open |  |
| 01-02 01:31 | +10 | SOL | DOWN | 0.68 | open |  |
| 01-02 01:31 | +5 | SOL | DOWN | 0.68 | open |  |
| 01-02 01:31 | +10 stop | BNB | DOWN | 0.53 | 0.27 | -2.88 |
| 01-02 01:31 | +20 | BNB | DOWN | 0.51 | open |  |
| 01-02 01:31 | +15 | BNB | DOWN | 0.50 | open |  |
| 01-02 01:31 | +10 | BNB | DOWN | 0.50 | open |  |
| 01-02 01:31 | +5 | BNB | DOWN | 0.50 | 0.58 | 0.44 |
| 01-02 01:31 | +10 stop | BTC | DOWN | 0.54 | 0.34 | -2.34 |
| 01-02 01:31 | +20 | BTC | DOWN | 0.54 | open |  |
| 01-02 01:31 | +15 | BTC | DOWN | 0.54 | open |  |
| 01-02 01:31 | +10 | BTC | DOWN | 0.54 | open |  |
