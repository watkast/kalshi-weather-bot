# Range-Scalp Bot

*Updated Mon Dec 14 01:36 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 85982 | 74972 | 11010 (215) | 0 | $-23390.77 | -4.3% |
| **+10¢** | 63855 | 50976 | 12879 (269) | 2 | $-22058.47 | -5.5% |
| **+15¢** | 53438 | 39567 | 13871 (338) | 3 | $-20029.19 | -6.0% |
| **+20¢** | 47551 | 32959 | 14592 (415) | 4 | $-18160.17 | -6.1% |
| **+10¢ (15¢ stop)** | 104302 | 104015 | 287 (174) | 1 | $-38302.69 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-14 01:35 | +10 stop | NEAR | DOWN | 0.57 | 0.70 | 0.98 |
| 12-14 01:35 | +10 | NEAR | DOWN | 0.56 | 0.70 | 1.04 |
| 12-14 01:35 | +5 | NEAR | DOWN | 0.57 | 0.64 | 0.36 |
| 12-14 01:33 | +10 stop | BNB | DOWN | 0.70 | 0.84 | 1.15 |
| 12-14 01:33 | +10 | BNB | DOWN | 0.70 | 0.84 | 1.15 |
| 12-14 01:33 | +10 stop | BTC | DOWN | 0.71 | 0.83 | 0.95 |
| 12-14 01:33 | +10 stop | DOGE | DOWN | 0.59 | 0.72 | 0.97 |
| 12-14 01:33 | +10 stop | NEAR | DOWN | 0.53 | 0.63 | 0.65 |
| 12-14 01:33 | +15 | NEAR | DOWN | 0.53 | 0.70 | 1.37 |
| 12-14 01:33 | +10 | NEAR | DOWN | 0.53 | 0.63 | 0.65 |
| 12-14 01:33 | +5 | NEAR | DOWN | 0.53 | 0.63 | 0.65 |
| 12-14 01:33 | +5 | ETH | DOWN | 0.69 | 0.81 | 0.94 |
| 12-14 01:33 | +5 | SOL | DOWN | 0.65 | 0.76 | 0.81 |
| 12-14 01:33 | +5 | BNB | DOWN | 0.65 | 0.84 | 1.64 |
| 12-14 01:32 | +10 stop | BNB | DOWN | 0.55 | 0.65 | 0.66 |
| 12-14 01:32 | +20 | BNB | DOWN | 0.55 | 0.84 | 2.62 |
| 12-14 01:32 | +15 | BNB | DOWN | 0.55 | 0.84 | 2.62 |
| 12-14 01:32 | +10 | BNB | DOWN | 0.55 | 0.65 | 0.66 |
| 12-14 01:32 | +5 | BNB | DOWN | 0.55 | 0.60 | 0.15 |
| 12-14 01:32 | +10 stop | SOL | DOWN | 0.56 | 0.66 | 0.66 |
| 12-14 01:32 | +10 | SOL | DOWN | 0.56 | 0.66 | 0.66 |
| 12-14 01:32 | +5 | SOL | DOWN | 0.56 | 0.61 | 0.15 |
| 12-14 01:32 | +10 stop | ETH | DOWN | 0.60 | 0.73 | 0.99 |
| 12-14 01:32 | +20 | ETH | DOWN | 0.59 | 0.81 | 1.87 |
| 12-14 01:32 | +15 | ETH | DOWN | 0.59 | 0.81 | 1.87 |
| 12-14 01:32 | +10 | ETH | DOWN | 0.59 | 0.73 | 1.09 |
| 12-14 01:32 | +5 | ETH | DOWN | 0.59 | 0.64 | 0.16 |
| 12-14 01:32 | +10 stop | BTC | DOWN | 0.56 | 0.66 | 0.66 |
| 12-14 01:32 | +15 | BTC | DOWN | 0.57 | 0.74 | 1.38 |
| 12-14 01:32 | +10 | BTC | DOWN | 0.57 | 0.70 | 0.97 |
| 12-14 01:32 | +10 stop | NEAR | DOWN | 0.52 | 0.69 | 1.37 |
| 12-14 01:32 | +20 | NEAR | DOWN | 0.52 | open |  |
| 12-14 01:32 | +15 | NEAR | DOWN | 0.53 | 0.69 | 1.27 |
| 12-14 01:32 | +10 | NEAR | DOWN | 0.53 | 0.69 | 1.27 |
| 12-14 01:32 | +5 | NEAR | DOWN | 0.53 | 0.69 | 1.27 |
| 12-14 01:31 | +5 | BTC | DOWN | 0.70 | 0.77 | 0.42 |
| 12-14 01:31 | +10 stop | DOGE | DOWN | 0.69 | 0.49 | -2.33 |
| 12-14 01:31 | +20 | DOGE | DOWN | 0.69 | open |  |
| 12-14 01:31 | +15 | DOGE | DOWN | 0.69 | open |  |
| 12-14 01:31 | +10 | DOGE | DOWN | 0.69 | open |  |
