# Range-Scalp Bot

*Updated Mon Dec 28 22:38 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 105031 | 91648 | 13383 (273) | 6 | $-28120.01 | -4.3% |
| **+10¢** | 77637 | 61955 | 15682 (334) | 8 | $-26829.39 | -5.5% |
| **+15¢** | 64931 | 48078 | 16853 (418) | 8 | $-24006.18 | -5.9% |
| **+20¢** | 57794 | 40063 | 17731 (519) | 8 | $-21580.70 | -6.0% |
| **+10¢ (15¢ stop)** | 126371 | 126002 | 369 (221) | 4 | $-44677.48 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-28 22:37 | +10 stop | DOGE | UP | 0.56 | open |  |
| 12-28 22:37 | +10 stop | ZEC | UP | 0.47 | 0.58 | 0.74 |
| 12-28 22:36 | +10 stop | SOL | UP | 0.64 | open |  |
| 12-28 22:36 | +10 stop | BNB | DOWN | 0.66 | open |  |
| 12-28 22:36 | +20 | BNB | DOWN | 0.66 | open |  |
| 12-28 22:36 | +15 | BNB | DOWN | 0.66 | open |  |
| 12-28 22:36 | +10 | BNB | DOWN | 0.66 | open |  |
| 12-28 22:36 | +5 | BNB | DOWN | 0.66 | 0.73 | 0.40 |
| 12-28 22:36 | +10 stop | ETH | DOWN | 0.65 | open |  |
| 12-28 22:36 | +20 | ETH | DOWN | 0.65 | open |  |
| 12-28 22:36 | +15 | ETH | DOWN | 0.65 | open |  |
| 12-28 22:36 | +10 | ETH | DOWN | 0.65 | open |  |
| 12-28 22:36 | +5 | ETH | DOWN | 0.65 | 0.70 | 0.19 |
| 12-28 22:36 | +10 stop | XRP | UP | 0.53 | 0.68 | 1.16 |
| 12-28 22:36 | +10 stop | NEAR | DOWN | 0.64 | 0.45 | -2.25 |
| 12-28 22:36 | +20 | NEAR | DOWN | 0.64 | open |  |
| 12-28 22:36 | +15 | NEAR | DOWN | 0.64 | open |  |
| 12-28 22:36 | +10 | NEAR | DOWN | 0.64 | open |  |
| 12-28 22:36 | +5 | NEAR | DOWN | 0.64 | open |  |
| 12-28 22:35 | +10 stop | ZEC | DOWN | 0.66 | 0.49 | -2.04 |
| 12-28 22:35 | +20 | ZEC | DOWN | 0.66 | open |  |
| 12-28 22:35 | +10 | ZEC | DOWN | 0.66 | open |  |
| 12-28 22:35 | +5 | ZEC | DOWN | 0.66 | open |  |
| 12-28 22:35 | +10 stop | SOL | DOWN | 0.57 | 0.41 | -1.95 |
| 12-28 22:35 | +20 | SOL | DOWN | 0.57 | open |  |
| 12-28 22:35 | +15 | SOL | DOWN | 0.57 | open |  |
| 12-28 22:35 | +10 | SOL | DOWN | 0.57 | open |  |
| 12-28 22:35 | +5 | SOL | DOWN | 0.57 | open |  |
| 12-28 22:34 | +10 stop | DOGE | DOWN | 0.56 | 0.31 | -2.83 |
| 12-28 22:34 | +15 | DOGE | DOWN | 0.56 | open |  |
| 12-28 22:34 | +10 | DOGE | DOWN | 0.56 | open |  |
| 12-28 22:34 | +5 | DOGE | DOWN | 0.56 | open |  |
| 12-28 22:34 | +5 | XRP | DOWN | 0.62 | open |  |
| 12-28 22:33 | +5 | HYPE | DOWN | 0.67 | open |  |
| 12-28 22:32 | +10 stop | ZEC | DOWN | 0.70 | 0.80 | 0.73 |
| 12-28 22:32 | +15 | ZEC | DOWN | 0.70 | open |  |
| 12-28 22:32 | +10 | ZEC | DOWN | 0.70 | 0.80 | 0.73 |
| 12-28 22:32 | +5 | ZEC | DOWN | 0.70 | 0.80 | 0.73 |
| 12-28 22:32 | +5 | HYPE | DOWN | 0.56 | 0.61 | 0.15 |
| 12-28 22:31 | +10 stop | HYPE | DOWN | 0.62 | 0.46 | -1.95 |
