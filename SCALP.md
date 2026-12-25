# Range-Scalp Bot

*Updated Fri Dec 25 04:37 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 99672 | 86942 | 12730 (258) | 4 | $-26861.99 | -4.3% |
| **+10¢** | 73753 | 58850 | 14903 (315) | 4 | $-25543.41 | -5.5% |
| **+15¢** | 61717 | 45703 | 16014 (399) | 4 | $-22816.66 | -5.9% |
| **+20¢** | 54888 | 38038 | 16850 (495) | 4 | $-20604.57 | -6.0% |
| **+10¢ (15¢ stop)** | 120100 | 119748 | 352 (209) | 4 | $-43068.14 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-25 04:36 | +5 | BNB | UP | 0.71 | open |  |
| 12-25 04:36 | +10 stop | HYPE | DOWN | 0.55 | open |  |
| 12-25 04:35 | +5 | NEAR | UP | 0.60 | open |  |
| 12-25 04:35 | +10 stop | BNB | UP | 0.66 | open |  |
| 12-25 04:35 | +20 | BNB | UP | 0.66 | open |  |
| 12-25 04:35 | +15 | BNB | UP | 0.66 | open |  |
| 12-25 04:35 | +10 | BNB | UP | 0.66 | open |  |
| 12-25 04:35 | +5 | BNB | UP | 0.66 | 0.72 | 0.29 |
| 12-25 04:34 | +10 stop | ZEC | UP | 0.52 | open |  |
| 12-25 04:32 | +10 stop | ZEC | UP | 0.69 | 0.53 | -1.93 |
| 12-25 04:32 | +20 | ZEC | UP | 0.69 | open |  |
| 12-25 04:32 | +15 | ZEC | UP | 0.68 | open |  |
| 12-25 04:32 | +10 | ZEC | UP | 0.69 | open |  |
| 12-25 04:32 | +5 | ZEC | UP | 0.70 | open |  |
| 12-25 04:31 | +10 stop | HYPE | UP | 0.63 | 0.48 | -1.85 |
| 12-25 04:31 | +20 | HYPE | UP | 0.63 | open |  |
| 12-25 04:31 | +15 | HYPE | UP | 0.63 | open |  |
| 12-25 04:31 | +10 | HYPE | UP | 0.63 | open |  |
| 12-25 04:31 | +5 | HYPE | UP | 0.63 | open |  |
| 12-25 04:31 | +10 stop | NEAR | UP | 0.60 | open |  |
| 12-25 04:31 | +20 | NEAR | UP | 0.60 | open |  |
| 12-25 04:31 | +15 | NEAR | UP | 0.60 | open |  |
| 12-25 04:31 | +10 | NEAR | UP | 0.60 | open |  |
| 12-25 04:31 | +5 | NEAR | UP | 0.60 | 0.65 | 0.18 |
| 12-25 04:28 | +5 | DOGE | DOWN | 0.51 | 0.64 | 0.95 |
| 12-25 04:28 | +10 stop | DOGE | DOWN | 0.71 | 0.97 | 2.47 |
| 12-25 04:26 | +5 | SOL | UP | 0.70 | 0.81 | 0.84 |
| 12-25 04:25 | +10 stop | DOGE | UP | 0.68 | 0.81 | 1.03 |
| 12-25 04:25 | +15 | DOGE | UP | 0.71 | no | -7.25 |
| 12-25 04:25 | +10 | DOGE | UP | 0.71 | 0.81 | 0.74 |
| 12-25 04:25 | +5 | DOGE | UP | 0.71 | 0.77 | 0.32 |
| 12-25 04:24 | +5 | SOL | UP | 0.49 | 0.59 | 0.65 |
| 12-25 04:24 | +10 stop | BNB | DOWN | 0.62 | 0.72 | 0.68 |
| 12-25 04:24 | +5 | BNB | DOWN | 0.60 | 0.72 | 0.88 |
| 12-25 04:24 | +10 stop | ETH | DOWN | 0.65 | 0.77 | 0.91 |
| 12-25 04:24 | +15 | ETH | DOWN | 0.65 | 0.84 | 1.64 |
| 12-25 04:24 | +10 | ETH | DOWN | 0.65 | 0.77 | 0.91 |
| 12-25 04:24 | +5 | ETH | DOWN | 0.65 | 0.70 | 0.19 |
| 12-25 04:23 | +10 stop | BTC | UP | 0.51 | 0.32 | -2.24 |
| 12-25 04:23 | +20 | BTC | UP | 0.51 | no | -5.28 |
