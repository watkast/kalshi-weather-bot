# Range-Scalp Bot

*Updated Fri Dec 04 22:28 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 78976 | 68897 | 10079 (177) | 1 | $-21363.14 | -4.3% |
| **+10¢** | 58733 | 46937 | 11796 (223) | 1 | $-20175.69 | -5.5% |
| **+15¢** | 49199 | 36501 | 12698 (284) | 1 | $-18118.50 | -5.9% |
| **+20¢** | 43783 | 30417 | 13366 (357) | 1 | $-16425.85 | -6.0% |
| **+10¢ (15¢ stop)** | 96058 | 95822 | 236 (139) | 0 | $-35659.53 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-04 22:24 | +5 | NEAR | UP | 0.51 | open |  |
| 12-04 22:23 | +15 | HYPE | DOWN | 0.63 | 0.79 | 1.32 |
| 12-04 22:23 | +10 | HYPE | DOWN | 0.62 | 0.74 | 0.89 |
| 12-04 22:23 | +5 | HYPE | DOWN | 0.61 | 0.71 | 0.68 |
| 12-04 22:23 | +10 stop | NEAR | UP | 0.57 | 0.37 | -2.35 |
| 12-04 22:23 | +15 | NEAR | UP | 0.57 | open |  |
| 12-04 22:23 | +10 | NEAR | UP | 0.57 | open |  |
| 12-04 22:23 | +5 | NEAR | UP | 0.57 | 0.63 | 0.25 |
| 12-04 22:22 | +15 | ZEC | DOWN | 0.69 | 0.93 | 2.17 |
| 12-04 22:22 | +5 | ZEC | DOWN | 0.69 | 0.82 | 1.04 |
| 12-04 22:22 | +5 | NEAR | UP | 0.71 | 0.76 | 0.22 |
| 12-04 22:22 | +5 | SOL | DOWN | 0.64 | 0.79 | 1.20 |
| 12-04 22:21 | +10 stop | BNB | DOWN | 0.65 | 0.84 | 1.64 |
| 12-04 22:21 | +20 | BNB | DOWN | 0.66 | 0.91 | 2.27 |
| 12-04 22:21 | +15 | BNB | DOWN | 0.66 | 0.84 | 1.54 |
| 12-04 22:21 | +10 | BNB | DOWN | 0.66 | 0.84 | 1.54 |
| 12-04 22:21 | +5 | BNB | DOWN | 0.67 | 0.84 | 1.44 |
| 12-04 22:21 | +10 stop | NEAR | UP | 0.56 | 0.69 | 0.97 |
| 12-04 22:21 | +5 | NEAR | UP | 0.56 | 0.65 | 0.56 |
| 12-04 22:19 | +10 stop | HYPE | DOWN | 0.64 | 0.74 | 0.69 |
| 12-04 22:19 | +5 | HYPE | DOWN | 0.64 | 0.73 | 0.59 |
| 12-04 22:19 | +10 stop | ZEC | DOWN | 0.65 | 0.82 | 1.43 |
| 12-04 22:19 | +10 | ZEC | DOWN | 0.66 | 0.82 | 1.33 |
| 12-04 22:19 | +5 | ZEC | DOWN | 0.63 | 0.68 | 0.17 |
| 12-04 22:18 | +10 stop | NEAR | UP | 0.55 | 0.65 | 0.66 |
| 12-04 22:18 | +10 stop | SOL | DOWN | 0.67 | 0.79 | 0.92 |
| 12-04 22:18 | +20 | SOL | DOWN | 0.67 | 0.89 | 1.97 |
| 12-04 22:18 | +15 | SOL | DOWN | 0.67 | 0.84 | 1.44 |
| 12-04 22:18 | +10 | SOL | DOWN | 0.67 | 0.79 | 0.92 |
| 12-04 22:18 | +5 | SOL | DOWN | 0.67 | 0.72 | 0.19 |
| 12-04 22:18 | +5 | HYPE | DOWN | 0.61 | 0.67 | 0.27 |
| 12-04 22:18 | +5 | ETH | DOWN | 0.69 | 0.77 | 0.52 |
| 12-04 22:17 | +10 stop | ZEC | DOWN | 0.50 | 0.64 | 1.05 |
| 12-04 22:17 | +20 | ZEC | DOWN | 0.50 | 0.82 | 2.91 |
| 12-04 22:17 | +15 | ZEC | DOWN | 0.51 | 0.68 | 1.36 |
| 12-04 22:17 | +10 | ZEC | DOWN | 0.51 | 0.64 | 0.95 |
| 12-04 22:17 | +5 | ZEC | DOWN | 0.51 | 0.57 | 0.24 |
| 12-04 22:17 | +10 stop | ETH | DOWN | 0.59 | 0.69 | 0.68 |
| 12-04 22:17 | +20 | ETH | DOWN | 0.58 | 0.81 | 2.01 |
| 12-04 22:17 | +15 | ETH | DOWN | 0.58 | 0.77 | 1.59 |
